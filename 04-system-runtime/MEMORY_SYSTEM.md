# Memory system

## 1. Architectural model

The Xbox Series X|S memory system is not a desktop-style demand-paged heap with a large page file. It is a partitioned, explicitly budgeted physical-memory system. Memory is divided into three broad partitions:

1. **System partition** — operating system, shell, drivers, and shared platform components.
2. **Title partition** — memory available to the running game.
3. **Tools partition** — memory used by development and diagnostic components when present.

The operating system isolates title allocations from platform allocations. A title can exhaust its own partition and fail, while the platform remains functional enough to suspend, terminate, or debug that title. This separation is central to the runtime and must be preserved in an emulator even if the host has abundant RAM.

Retail title budgets commonly exposed to games are:

| Console and mode | Approximate title memory |
|---|---:|
| Xbox Series S, standard memory mode | 7,998 MiB |
| Xbox Series S, advanced memory mode | 8,572 MiB |
| Xbox Series X, standard memory mode | 10,208 MiB |
| Xbox Series X, advanced memory mode | 13,312 MiB |

Development and tooling configurations can expose different values because tools reserve additional memory. Treat these numbers as configuration inputs rather than universal constants. The correct emulation behavior is to expose a configured budget consistently through memory-query APIs and then enforce that budget in allocation, mapping, object creation, and accounting.

## 2. Two memory bandwidth classes

Series X|S memory is not a single uniform bandwidth pool. There are two bandwidth classes:

| Console | Standard bandwidth | GPU-optimal bandwidth |
|---|---:|---:|
| Xbox Series X | approximately 336 GB/s | approximately 560 GB/s |
| Xbox Series S | approximately 56 GB/s | approximately 224 GB/s |

The classes describe physical memory characteristics relevant to GPU access. Both are usable for title allocations, but allocation APIs can request a **preferred** or **required** bandwidth class.

Important semantics:

- preferred bandwidth is a performance request and may fall back;
- required bandwidth is contractual and failure is preferable to silent fallback;
- contiguous physical memory cannot span the two bandwidth classes;
- defragmentation and coalescing occur within one bandwidth class, not across classes;
- enabling advanced memory modes can alter the composition and size of free-page pools.

An emulator does not need to reproduce bandwidth electrically, but it must preserve allocation class, failure, fallback, and query semantics. If every allocation silently succeeds in an ideal host heap, titles will never exercise memory-pressure paths that occur on hardware.

## 3. Virtual allocation layers

There are two overlapping allocation families.

### 3.1 Console-specific allocation

The console-specific virtual allocation API, represented by `XMemVirtualAlloc` and related functions, gives explicit control over:

- 4 KB, 64 KB, or 2 MB page granularity;
- title memory type or bandwidth preference;
- graphics accessibility and cache attributes;
- physical-page allocation, mapping, and placeholder-style reservation;
- writeable or non-writeable mappings;
- tags used in memory diagnostics.

Memory allocated through the console-specific path is generally **not zero-initialized by the allocator contract**. This is intentionally different from classic `VirtualAlloc` behavior. If a title requires zeroed memory, it must clear the memory or use an API whose contract promises zero-fill.

For 64 KB and 2 MB allocations, physical pages are committed at allocation time. Large pages therefore create immediate memory pressure. Four-kilobyte allocations can retain more conventional reservation/first-touch behavior depending on flags and memory type.

### 3.2 Win32-compatible allocation

The familiar Win32 allocation interfaces remain present. `VirtualAlloc`-style behavior retains zero-initialized/first-touch expectations associated with the Win32 contract. Compatibility does not mean identical implementation: memory is still charged to the title partition, still follows console memory-type rules, and still interacts with platform-specific accounting.

An HLE implementation should not implement one API family by blindly forwarding to host `VirtualAlloc` and the other as a special case. Both should be layered over a common guest memory manager that tracks partition, page size, bandwidth class, cache attributes, protection, backing state, tag, owner, and GPU accessibility.

### 3.3 Detailed virtual-allocation contract

The console-specific virtual allocation operation accepts a base address, size, allocation type, memory flags, and page protection. Address and size rounding follow page granularity: a range straddling a page boundary includes both pages. Committing an already committed page is not an error, but committing a non-reserved arbitrary address range fails with an invalid-address style error.

Important allocation-type semantics include:

- `MEM_RESERVE` reserves virtual address space without physical storage;
- `MEM_COMMIT` commits reserved pages, or can be combined with reservation;
- `MEM_RESERVE_PLACEHOLDER` reserves address space without locking it to a final page size or protection;
- `MEM_REPLACE_PLACEHOLDER` converts an exactly matching placeholder range into a real private allocation;
- placeholders are created with 2 MB-compatible alignment so they can later back large-page allocations, but they can be split at supported granularities when preserved as placeholders.

A significant difference from older Xbox operating environments is that page protection and cache-coherency intent must be established at reservation time in the modern memory manager. An emulator should therefore reject or diagnose attempts to treat reservation as a permissionless blank interval followed by arbitrary incompatible protection changes.

The memory flags distinguish at least:

- CPU-only memory;
- CPU/GPU-visible graphics memory, which must be entered in GPU page tables;
- graphics memory constrained to the low 4 GB of virtual address space;
- allocations constrained to a limited physical/virtual address width, with variants corresponding to 40 through 46 address bits.

GPU-visible memory has initialization dependencies. It cannot be allocated before the graphics device or virtual-memory configuration exists, and explicit graphics page-protection/cache flags are required rather than inferred solely from CPU protection. Preserve that dependency even in a reduced implementation; otherwise titles can succeed in an ordering that fails on hardware.

### 3.4 Allocation attributes, cache behavior, and allocator identity

Lower-level allocation attributes encode:

- object type, a title-defined classification useful for diagnostics;
- page size;
- allocator ID, distinguishing title, platform, and middleware allocation behavior;
- alignment;
- memory type;
- whether the allocation must be below 4 GB.

Memory types are more nuanced than a single CPU/GPU bit. The exposed categories include cacheable CPU heap memory, write-combined graphics memory, cacheable GPU-coherent graphics memory, noncoherent read-only graphics memory, command-buffer memory in write-combined or cacheable coherent forms, physical cacheable/write-combined/uncached memory, GPU-uncached memory, shader read-only noncoherent memory, and write-combined memory intended for indirect or executable GPU use.

The compatibility-relevant distinction is coherence. Noncoherent memory can expose stale cache lines if CPU and GPU access order is wrong. An emulator that uses one host memory space will not naturally reproduce stale data, but it should still record coherence type, validate flush/invalidate ordering where APIs exist, and optionally insert diagnostics when noncoherent memory is accessed without synchronization.

Non-graphics suballocation is page-size and alignment dependent. Small tightly packed allocation behavior differs for ordinary 4 KB/16-byte-aligned memory versus large-page or high-alignment memory, with progressive rounding through small-block, 2 KB, 128 KB, and ultimately 2 MB quantization in the documented allocator policy. Do not assume every small allocation consumes only its requested byte count in memory statistics.

The allocation system also exposes diagnostics and policy controls for allocation hooks, heap statistics, preallocating free space, and allocation hysteresis. Hysteresis controls how much free memory a heap retains before returning memory to the operating system, and the implementation can round the requested amount to an internal boundary. These controls matter because a title may intentionally trade memory footprint for allocation latency.

## 4. Page sizes, physical pages, and page tables

Supported page granularities are 4 KB, 64 KB, and 2 MB. A 64 KB allocation is represented internally by sixteen 4 KB CPU page-table entries when CPU access is required. Page-table memory itself is charged to the title partition; large mappings therefore cost more than their data bytes alone.

The platform maintains free lists for common physical-page sizes. Large contiguous regions are valuable because graphics resources and large mappings benefit from them. Fragmentation is not an abstract performance detail: it can make an allocation fail even when the total number of free bytes appears adequate.

Physical-page APIs allow a title to allocate pages, map them into virtual addresses, unmap them, and release them. Placeholder-like reservations allow virtual space to be reserved before backing is attached. These operations require the memory manager to separate at least four states:

1. virtual address reservation;
2. physical-page ownership;
3. active virtual-to-physical mapping;
4. protection/cache-attribute state.

A single host pointer is not a sufficient representation.

Physical pages are exposed through opaque page-frame numbers. Allocation can partially succeed: the caller supplies a desired count and must inspect the returned count rather than assuming all-or-none behavior. The page-frame array is operating-system data, not a portable or title-modifiable structure. A single physical page set can be mapped at more than one virtual address with different protection, permitting controlled aliasing such as one writable view and one read-only view. Mapping new pages over an already mapped range replaces the old mapping; passing no page array unmaps the range.

A scatter variant maps or unmaps individual 64 KB pages at independently supplied virtual addresses. Entries can be selectively unmapped by clearing the corresponding page-frame entry. Such operations require reservations created with compatible 64 KB page granularity and mappable intent.

A physical-memory-layout query exposes the current console memory organization and page-number bounds. Treat this as platform configuration data. It is useful for validation and diagnostics, but titles should not encode a single fixed layout because console model, memory mode, and tools configuration can alter it.

### Emulator implementation structure

A robust guest memory manager should contain:

- a virtual address space tree or interval map;
- a physical-page pool partitioned by bandwidth class and page size;
- mapping entries keyed by virtual range;
- protection and cache-attribute metadata;
- partition/accounting ledgers;
- a fragmentation model for large contiguous allocations;
- reverse ownership information for debugging and leak detection.

Initially the backing store may be host memory allocated in large chunks. The guest model can still enforce Xbox-style rules above that backing store.

## 5. Cache attributes and memory-type transitions

Memory can be CPU-oriented, GPU-oriented, or shared with specific cache behavior. Changing cache attributes is expensive because correctness requires more than editing a software flag. On hardware, conversion can require:

- translation lookaside buffer invalidation;
- invalidation or cleaning of relevant cache levels across affected cores;
- synchronization with GPU access;
- strict ordering before subsequent CPU or GPU references.

Therefore cache-attribute conversion is a heavyweight operation and should not be treated as a metadata-only update in timing-sensitive emulation. Correctness-first emulation may implement it atomically with a global memory-manager lock, but should expose a diagnostic cost marker so titles that churn attributes can be identified.

Writeable mappings of certain graphics memory are an explicit opt-in. Some memory arrangements are valid only for CPU access or only for GPU access depending on cache attributes. The runtime must validate protection and access-class transitions rather than treating all memory as ordinary host RAM.

## 6. Heap implementation behavior

There are several heap-like layers, and they should not be conflated. The Win32-compatible heap uses a segment-heap-like design tuned for large pages. Important behaviors include:

- large allocations use 2 MB-backed segments where possible;
- small allocations below roughly 16 KB use a low-fragmentation heap with many fixed block-size classes;
- the small-block fast path is designed to avoid a global lock for common operations;
- allocations in the midrange, approximately 16 KB through 512 KB, use variable-size free-list allocation with coalescing under synchronization;
- allocations above roughly 512 KB pass through to a lower allocation layer.

The console allocation attribute system also distinguishes small and large graphics heaps for statistics, preallocation, and hysteresis. In that context, the small/large boundary is much lower: small allocations are below 4 KB with less than 4 KB alignment, while large-heap allocations cover roughly 4 KB through 128 KB or allocations with 4 KB-or-higher alignment. These graphics-heap categories are policy/accounting categories and are not identical to the Win32 heap size classes described above.

This means fragmentation and allocation cost are nonlinear. A title can have substantial total free memory yet fail a midrange allocation because its heap segments cannot provide a suitably contiguous range. Large pages reduce page-table and TLB pressure but increase quantization and fragmentation risk.

An emulator should reproduce the externally visible failure behavior, not necessarily the exact implementation. At minimum:

- do not shrink every allocation into an unbounded host heap;
- account allocations against the title budget at realistic granularity;
- retain large-page quantization;
- implement query APIs from guest accounting rather than host process statistics;
- support diagnostic tags and ownership.

The platform ships a default implementation of the console allocation layer, but titles may replace or wrap allocation behavior. Therefore HLE services must not assume that all memory a title uses came through one high-level heap function. They should operate on the lower-level virtual/physical allocation state.

## 7. Kernel-memory accounting

Kernel memory used by the platform itself is allocated from the system partition and is mostly not charged to the title. However, kernel memory caused directly by title behavior is tracked and constrained. Typical title-caused consumers include:

- virtual-memory reservation tracking structures;
- file handles;
- event objects;
- semaphore objects;
- thread-related objects;
- networking objects;
- physical-page and file-mapping control structures.

At title launch the operating system measures current kernel memory use and establishes a title threshold approximately 16 MB above that baseline. A warning is emitted near 14 MB of title-attributed growth, and APIs known to allocate kernel memory can fail with an out-of-memory error once the quota is exhausted.

Representative accounting values are:

| Title action | Approximate kernel cost |
|---|---:|
| Open file handle | 2 KB per handle |
| Event or semaphore object | 128 bytes per object |
| Virtual-address reservation | 80 bytes per reservation |
| Physical-page allocation bookkeeping | 128 bytes per 64 KB physical page |

The exact implementation uses pool tags and kernel diagnostics. Important tag categories include event objects, file objects, semaphores, memory-manager control structures, networking-driver allocations, physical-page tracking, and write-watch bitmaps used for capture support.

`XMemTransferMemory` can move memory between budget categories, in practical units of 2 MB, allowing large titles to supply additional memory for kernel-object usage. A compatibility implementation must therefore treat kernel-object memory as a resource budget, not merely as metadata in the host process.

### Emulator implication

Track at least:

- open file-like handles;
- events, semaphores, mutexes, waitable timers, and other synchronization objects;
- virtual reservations;
- physical-page allocations;
- file mappings and loaded modules;
- network sockets and networking-driver equivalent accounting.

Expose a configurable kernel-object quota. Emit the equivalent of warning and failure behavior when it is approached or exceeded. Handle closure should release the object, but accounting need not be instantaneous if deletion is deferred while references remain open.

## 8. File cache and buffered I/O interaction

The cache manager reserves a substantial virtual address window per buffered file, commonly described as a 256 MB reserved window. This is primarily address-space and cache-management behavior, but it can interact with fragmentation and address-space pressure. File mappings and executable images also create memory-manager control structures.

Consequently, file I/O is not memory-neutral. Opening many files, mapping many executables, or creating many views can fail due to kernel-object or address-space bookkeeping even when ordinary heap memory remains available.

## 9. Memory queries and statistics

Memory query APIs expose partition totals, available memory, page-level state, and working-set statistics. These values must be internally consistent. For example:

- an allocation should reduce available memory in the correct partition;
- freeing it should restore availability according to object lifetime and deferred destruction rules;
- large-page allocation should consume the corresponding page pool, not just subtract bytes;
- a failed required-bandwidth allocation should not alter free-memory totals;
- kernel-object quotas should be reflected in relevant diagnostics.

For an emulator, queries should be generated from the guest ledger. Host tools can provide additional information, but host memory pressure must not silently rewrite guest-visible values unless a deliberate host-compatibility mode is enabled.

## 10. Fragmentation and failure policy

Memory failure is expected behavior, not an exceptional edge case. Titles test low-memory behavior, streaming eviction, large-page fallback, and kernel-object exhaustion. A faithful implementation should provide failure modes for:

- total title-partition exhaustion;
- bandwidth-class exhaustion;
- lack of contiguous large pages;
- virtual-address-space exhaustion;
- invalid cache-attribute or protection combinations;
- kernel-object quota exhaustion;
- object leaks caused by open handles or mappings.

Deterministic emulation is useful for debugging, but real behavior is inherently timing-sensitive because asynchronous workers, graphics resources, and file caches allocate and release memory concurrently. Provide optional deterministic allocation seeding or a fixed host-memory layout for tests, while keeping the default behavior faithful to the object semantics.

## 11. Suspend and lifecycle interaction

Suspension does not free title memory. The memory image is preserved, which is precisely what makes fast resume possible. However:

- allocations belonging to system services can change underneath the title;
- handles and device objects may become invalid even though their memory contents remain;
- asynchronous operations in flight are commonly aborted;
- large memory retained by the title increases the cost of suspend snapshots and Quick Resume;
- title scratch storage has special lifecycle hazards and must not be assumed to survive in the same way as ordinary allocated memory.

The memory manager itself should not perform a pseudo-free during suspend. Instead, it must snapshot or preserve guest memory state while lifecycle-aware subsystems invalidate dependent objects.

## 12. Recommended emulator design

Implement five layers:

1. **Address-space layer** — guest virtual reservations, mappings, protection, and tags.
2. **Physical-page layer** — page size, contiguity, bandwidth class, and backing ownership.
3. **Heap layer** — small/mid/large allocation policy compatible with title-visible failure behavior.
4. **Accounting layer** — title/system/tools partition ledgers plus kernel-object quota.
5. **Policy layer** — advanced memory mode, devkit/retail configuration, deterministic mode, and diagnostics.

This structure permits a simple host-backed implementation now and a more faithful fragmented/bandwidth-aware implementation later without changing API-visible semantics.
