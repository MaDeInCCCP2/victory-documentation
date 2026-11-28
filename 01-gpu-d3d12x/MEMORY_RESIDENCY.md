# Memory, Residency, and GPU Virtual Memory on Xbox Series X|S

For emulator/compatibility-layer implementation. Sources: `features/graphics/graphics-memory-overview.md`, `features/console/memory/*`, `xg-memory-overview.md`, xmem reference (`reference/system/xmem/functions/*`), `CopyPageMappingsX` reference pages, DevDays 2024 T05 deck. Exact citations in `EVIDENCE_MAP.md`.

## 1. The unified memory model

- **Single physical memory pool** shared by CPU and GPU (UMA) — there is no separate VRAM. Series X: 16 GiB GDDR6 (320-bit); Series S: 10 GiB GDDR6 (128-bit). The GPU-optimal/standard bandwidth split is a *physical address range* property, not a device distinction.
- **Unified virtual addressing**: CPU and GPU share one virtual address space for graphics memory in the **low 1024 GB** (GPU has 40-bit addressing). CPU pointers and `D3D12_GPU_VIRTUAL_ADDRESS` are interchangeable for graphics memory — you can cast `UINT64` ↔ `void*`. This is a foundational emulation constraint: titles embed GPUVAs in descriptors, indirect argument buffers, and shader-visible data structures.
- **Low 4 GB zone**: allocations made with `XMEM_GRAPHICS_32BIT_ADDRESS` are auto-placed in the **2–4 GB range**; without the flag, auto-assigned addresses go above 4 GB up to the graphics-page-table limit (~159 GB by default). The D3D12 driver requires 32-bit addresses for **descriptor heaps and PSO memory** (shader-visible descriptor encoding embeds 32-bit addresses). Additional restriction flags exist: `XMEM_40BIT..46BIT_ADDRESS`.
- GPU page table memory is sized at init: default ~20 MB of page tables → ~159 GB of GPU VA. Titles can retune with `D3D12ConfigureVirtualMemoryX` **before the first graphics allocation** (device creation = default config). No runtime page-table growth.

## 2. Physical memory classes and title budgets

Physical bandwidth classes (DevDays T05 slides 5–10):

| Console | GPU-optimal | Standard BW | Notes |
|---|---|---|---|
| Series X (Anaconda) | 10 GiB @ 560 GB/s | 6 GiB @ 336 GB/s | 20 channels, 256 B interleave |
| Series S (Lockhart) | 8 GiB @ 224 GB/s | 2 GiB @ 56 GB/s | 8 channels |

Title-available memory (MiB) history: Series X — Standard mode 10,208 / Advanced 13,312 (of which 10,208 GPU-optimal + 3,104 standard). Series S — launch 7,776 → June 2022 GDK 7,998 (7,904 optimal + 94 standard) → **March 2024 Lockhart Advanced model: 8,572 total (8,032 GPU-optimal + 540 standard)**. Advanced mode is opt-in via MicrosoftGameConfig (`<XboxLockhartTitleMemory>Advanced</...>` etc.). On Series X, Advanced mode is mutually exclusive with Xbox Game Cache; on Series S the extra memory comes from system/dash reserves and the system browser can't run concurrently.
- CPU-visible bandwidth ratios: Anaconda GPU-optimal : standard : CPU ≈ 10:6:1; Lockhart ≈ 4:1:1 (T05 slide 16).
- Allocation class selection flags on `XMemVirtualAlloc`/`XMemAllocatePhysicalPages`: `XMEM_GPU_OPTIMAL_BANDWIDTH_REQUIRED/PREFERRED`, `XMEM_STANDARD_BANDWIDTH_REQUIRED/PREFERRED`. Defaults: graphics allocations prefer GPU-optimal, others prefer standard. "Preferred" may spill into the other class — a single allocation can be split across bandwidth classes at 64 KB page granularity, and **no contiguous physical run ever spans the two classes**.
- Three memory partitions: system / title / tools (devkit-only). Title memory is *not zero-filled* on allocation (performance choice — titles see stale data). Allocation costs charged to title include page tables, thread stacks, copy-on-write module sections.

## 3. Page sizes and the virtual memory allocator

- Page granularities: **4 KB, 64 KB (base graphics page), 2 MB large pages** (2 MB = 32 contiguous 64 KB pages). ERA's `MEM_LARGE_PAGES`/4 MB pages are gone: use `MEM_64K_PAGES` / `MEM_2MB_PAGES`.
- `XMemVirtualAlloc` is the title API (plain `VirtualAlloc` is stock-Windows only, no graphics). `XMemVirtualQuery` returns extended info (page size, pool ownership, CPU+GPU protection, tag).
- **Commit semantics differ by page size** (virtual-memory-allocator.md): 4 KB commits are lazy (counted at commit time, physically backed on first touch — guaranteed because the count was reserved). 64 KB/2 MB commits are eager: contiguous physical pages must exist *at commit time*, because large pages need contiguous physical 4 KB runs. Fragmentation can therefore fail large-page allocations even when total free memory suffices.
- The memory manager keeps separate free lists per page size — and per bandwidth class in Advanced mode (six lists total). Defragmentation coalesces 4 KB pages by copying; pages from `XMemAllocatePhysicalPages` are never movable, nor are pages in use by hardware (e.g. file-I/O destinations).
- Cache-attribute conversion (`PAGE_READWRITE` ↔ `PAGE_WRITECOMBINE`) is expensive: TLB flush + L1/L2/L3 invalidation on all CPU cores.
- Page trimming heuristic: rapid land-grab allocations trigger aggressive background working-set trimming (reconstructable pages first — read-only file mappings, file cache).
- Cache manager: files opened without `FILE_FLAG_NO_BUFFERING` cost a 256 MB VA reservation each (committed sparsely, lowest eviction priority, extra kernel page-table memory).

## 4. Graphics memory types and protection flags

`XMEM_GRAPHICS` memory is CPU+GPU accessible and **mapped into GPU page tables at commit**. Graphics allocations must carry exactly one `PAGE_GRAPHICS_*` protection (`NOACCESS/READONLY/READWRITE/EXECUTE/EXECUTE_READ/EXECUTE_READWRITE`) plus optional modifiers — there is no default inferred from CPU protection (graphics-memory-overview.md):

| Modifier | Meaning |
|---|---|
| `PAGE_GRAPHICS_COHERENT` | GPU-coherent ("onion") memory — coherent with CPU cache |
| `PAGE_GRAPHICS_NOCACHE` | **Series X|S only** — GPU does not cache these pages at all |

Key memory flavors (the garlic/onion table in graphics-memory-overview.md):
- **"Garlic"** = CPU write-combined, GPU noncoherent — the default graphics memory; CPU writes should be full cache lines.
- **"Onion"** = CPU cached + GPU coherent — for CPU-dirty-read data.
- **"Cached garlic"** = CPU cached, GPU noncoherent — supported on Series in all 3 RW combinations (Xbox One GDK disallows CPU-RO+GPU-RW). Requires explicit cache management discipline at 64-byte-line granularity; note cached garlic is *encrypted memory* and partial writes incur encryption penalties, possibly reducing peak noncoherent bandwidth.
- **Command buffers**: write-combined + `PAGE_GRAPHICS_EXECUTE_READWRITE` + on Series `PAGE_GRAPHICS_NOCACHE` — *critical*: the CP prefetcher must never cache command memory not yet written by the CPU.
- **Fence writeback memory**: coherent + `PAGE_GRAPHICS_NOCACHE` on Series — end-of-pipe writebacks must be immediately CPU-visible instead of lingering in GPU cache lines.
- GPU NOCACHE pages are *uncached* in the GPU sense; the CPU side keeps its own cacheability (write-combined or cached).

## 5. Physical page allocation and mapping APIs

Title-accessible physical memory management (xmem reference):
- `XMemAllocatePhysicalPages(flags, &count, pageArray)` — allocates contiguous physical 64 KB pages *without* placing them in VA space; returns page frame numbers (opaque — do not modify the buffer). `XMEM_2MB_CLUSTERS` forces groups of 32 contiguous pages on 2 MB alignment. Partial allocation possible — check returned count. `XMemFreePhysicalPages` releases.
- `XMemVirtualAlloc(..., MEM_RESERVE | MEM_64K_PAGES or MEM_2MB_PAGES, XMEM_CPU/XMEM_GRAPHICS | XMEM_MAPPABLE, ...)` — reserve a *mappable* VA region.
- `XMemMapPhysicalPages(addr, count, pageArrayOrNULL)` / `XMemMapPhysicalPagesScatter` — map/unmap physical pages into reservations. Unmapping (NULL array) keeps the VA reservation. For `MEM_2MB_PAGES` reservations only the first page of each 2 MB cluster is referenced.
- The same physical page can be mapped at multiple VAs (within documented constraints) — this is how intentional aliasing (e.g. stencil fast-fill overlay) is expressed.
- `XMemTransferMemory` — move memory budget between title/kernel accounting (kernel memory is a separately constrained budget; see `kernel_memory_usage.md`; March 2024 GDK reduced DirectStorage/network kernel costs).
- `XMEM_SET_ALLOCATION_HOOKS`, `XMemSetAllocationHooks`, `XMemGetAllocationStatistics`, `XMemGetWorkingSetStatistics`, 4-character tags (`XMemMakeTag`) — instrumentation hooks; D3D12 allocations are tagged `eXALLOCAllocatorId_D3D`(128) with object-type IDs (command buffer=1, writeback=2, resource=4, shader=15, page table entry=17, presentable=19, cached garlic=20, tiled resource=22, low-4GB types 23/24; CPU objects 64+ — full table in `d3d12x-xmemalloc-objecttypes.md`).
- October 2023 GDK: writeable file mappings (`eXMEMOPT_ALLOW_WRITEABLE_FILEMAPPINGS` via `XMemSetOption`), enabling NVMe-backed heap-like pools, subject to a **1 GB per 5 min writeback limit**; see `writeable-file-mappings.md`.

## 6. GPU page mappings on the GPU timeline

The distinctive console feature with no PC analog — `ID3D12CommandQueue::CopyPageMappingsX` (reference page):

- Copies 64 KB page mappings **from a source page pool to destination GPU VA ranges**, executing **on the GPU timeline** as part of command queue processing. CPU page tables are untouched. Legal on graphics and DMA queues, **not compute queues**.
- Per call: **the GPU pipeline is flushed before the page-table update, and GPU TLBs are flushed after** — unless `D3D12XBOX_PAGE_MAPPING_FLAG_NO_HAZARD` is given (title guarantees no hazard). `D3D12XBOX_PAGE_MAPPING_FLAG_2MB_PAGES` uses 2 MB pages in GPU page tables (2 MB support for these APIs was added after the ATG-2021 timeframe; ATG slide 90 says it was planned — treat exact per-GDK availability as a gap to verify).
- Setup pattern: (1) reserve `XMEM_GRAPHICS|XMEM_MAPPABLE` VA for the *source page pool*, allocate physical pages, map them in; (2) reserve VA per resource and create the resource object with `CreatePlacedResourceX` at that VA; (3) at runtime remap by copying mappings from pool → resource VA. The pool must stay mapped as long as copies are in use — **no refcounting: the title owns this invariant**.
- `RegisterPagePoolX`/`UnregisterPagePoolX` — registers the pool (locks its physical pages); unregistered use errors out.
- Range types per `D3D12XBOX_PAGE_MAPPING_RANGE`: `INCREMENTING_PAGE_INDICES` (run of pool pages), `CONSTANT_PAGE_INDEX` (same page repeated — e.g. zero-page fill), `NULL_PAGES` (invalidate destination), `SKIP_RANGE` (leave untouched, don't advance destination). `ClearPageMappingsX` = single NULL_PAGES range shorthand. `CopyPageMappingsBatchX` = multi-batch form.
- Uses: texture streaming with partially resident textures, dynamic resolution render targets, memory defrag/compaction, aliasing workspaces — all without CPU-page-table cost and without stalling the CPU.

## 7. XG Memory library (legacy but shipped)

`xgmemory.h/.inl` (inline source) — a helper library designed around Xbox One ESRAM but generalized to pages: engine (owns physical pages) → layouts (VA reservation + free lists) → mappings (page commitments at VA). Key concepts: pages-not-ranges bookkeeping; **relinquish** returns a mapping's pages to the layout free list for reuse by later mappings (transient resources sharing memory within a frame); intentional data aliasing is instead expressed by two placed resources on the *same* VA. On Series X|S there is no ESRAM, but the same page-shuffle patterns map onto system memory, and titles/engines may still use XG Memory or derivative logic. Emulator implication: expect rapid remapping of placed-resource VAs; never assume a placed resource's backing is stable.

## 8. Memory priorities and quality-of-service

- `XMEM_*_REQUIRED/PREFERRED` bandwidth-class selection (above) is the primary Series mechanism.
- `ID3D12Device::SetGpuMemoryPriorityX` — QoS priority of noncoherent GPU memory traffic vs CPU/audio/IO (default 5, max 10) — **Xbox One family**; verify before assuming Series support (likely irrelevant/unsupported there — gap).
- GPU memory priority resets on suspend/constrain.

## 9. What titles do with all this (reconstructions an emulator must survive)

1. Land-grab memory at startup into title-owned allocators, then suballocate — the OS-level allocator sees few calls at runtime.
2. Allocate descriptor/PSO memory in the low-4GB zone; everything else above 4 GB.
3. Allocate depth targets + HTile (and sometimes other large resources) with `MEM_2MB_PAGES` + `CreatePlacedResourceX` for TLB efficiency (recommended in ATG slides 90/DevDays GR08).
4. Stream textures by remapping pages on the GPU timeline while rendering continues.
5. Write directly from CPU into graphics memory instead of PC-style upload heaps — "the easiest copy is the one you don't do" (DevDays GR08). Upload-heap emulation assumptions do not hold: **any CPU write to coherent graphics memory is immediately GPU-visible modulo cache rules**.
6. Alias memory between transient render targets within a frame (XG-memory-style), relying on barriers — not page protection — for correctness.
7. Use write-combined command-buffer memory with the expectation that the GPU prefetcher sees exactly what was written at kickoff time.

## 10. Host translation implications (summary; depth in HOST_TRANSLATION_NOTES.md)

- Model: one unified address space with GPUVA==CPU VA for graphics memory; 64 KB graphics page granularity; 32-bit-addressable low region; page-protection flavors as allocation metadata; GPU-timeline page remapping as first-class operations.
- Cannot reproduce: bandwidth classes (host memory is uniform), zero-fill skipping (host must zero for security anyway), physical contiguity, encryption.
- Danger points: noncoherent CPU/GPU sharing rules (host GPUs have different coherence), NOCACHE command-buffer semantics (host must not read ahead/speculate command memory either — usually free, but write-combined flushing order matters), fence writeback visibility timing, and the fact that titles can legally remap pages *while the GPU is mid-frame* with only `NO_HAZARD` discipline preventing corruption.
