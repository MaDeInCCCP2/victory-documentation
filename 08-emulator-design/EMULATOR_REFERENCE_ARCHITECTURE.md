# Emulator Reference Architecture

## 1. Architectural position

**[Design]** Build a Windows-native compatibility layer, not a CPU emulator. Xbox Series X|S titles are x86-64 user programs running on a Zen 2 derivative. The host can execute their machine code directly after PE loading, import binding, memory preparation, TLS/thread bootstrap, and patch/application-specific compatibility work. The emulator owns the platform around the code: memory map, system services, D3D12.X objects, queue/fence semantics, shader translation, texture layout, storage, input/audio, lifecycle, and presentation.

## 2. End-to-end block diagram

```text
+------------------+       +-------------------+       +----------------------+
| Game package/PEs | ----> | Loader/runtime    | ----> | Native title threads |
+------------------+       | - PE parse/map    |       +----------+-----------+
                           | - IAT resolution  |                  |
                           | - TLS/threads     |                  v
                           | - hooks/patches   |       +----------------------+
                           +---------+---------+       | Imported Xbox APIs   |
                                     |                | - HLE modules        |
                                     v                | - host passthrough   |
                           +-------------------+       | - title DLLs/stubs   |
                           | Xbox system HLE    |       +----------+-----------+
                           | memory/thread/etc. |                  |
                           +---------+---------+                  v
                                     |                +----------------------+
                                     +--------------> | XMem/unified memory  |
                                                       | pages/mappings/watch |
                                                       +----------+-----------+
                                                                  |
             +----------------------------------------------------+---------------------+
             |                                                    |                     |
             v                                                    v                     v
   +---------------------+                            +---------------------+  +------------------+
   | D3D12.X front end   |                            | Texture/layout      |  | DirectStorage    |
   | devices/PSOs/lists  |                            | watch/detile/upload |  | queues/status    |
   +----------+----------+                            +----------+----------+  +--------+---------+
              |                                                 |                     |
              v                                                 v                     v
   +---------------------+                            +---------------------+  +------------------+
   | Command translator  | -------------------------> | Host shadow/copy    |  | file/memory      |
   | draw/dispatch/copy  |                            | machinery           |  | decompress/output|
   +----------+----------+                            +----------+----------+  +------------------+
              |                                                 |
              v                                                 v
   +---------------------+       shader/control data   +---------------------+
   | Submission engine   | <-------------------------- | Descriptor/shader   |
   | order/fences/waits  |                             | translation/binding |
   +----------+----------+                             +---------------------+
              |
              v
   +---------------------+       +---------------------+       +-------------+
   | Host D3D12 queue    | ----> | Present/frame pacing| ----> | DLSS/Stream.|
   +---------------------+       +---------------------+       +-------------+
```

## 3. Startup and loader architecture

### 3.1 Required pipeline

**[Design]** Implement startup as ordered, explicit phases:

1. **Process preflight** — CPU/OS/NVIDIA feature probe, memory-region availability, TDR/debug policy, cache directories, environment schema.
2. **Host graphics preflight** — D3D12 device creation, wave-lane query, descriptor-heap capacity probe, feature levels, RT/mesh/enhanced-barrier support, DXGI memory telemetry, Streamline/DLSS availability.
3. **File-system and device namespace** — map Xbox paths/drives onto controlled host directories; never expose arbitrary host paths accidentally.
4. **PE loader** — parse headers/sections/imports/exports/TLS/relocations; allocate title memory; apply only registered compatibility patches; build provenance records.
5. **Import resolver** — deterministic resolution order: HLE modules, host-passthrough policy, title-local DLLs, generated stubs; log every unresolved or stubbed import.
6. **System-runtime bootstrap** — thread structures, TLS, XMem/page tables, lifecycle initial state, core affinity/priority mapping.
7. **GPU object bootstrap** — console-device object, vtable-compatible ABI surface, command queue/list allocators, descriptor heap state.
8. **Entry execution** — start title threads and run exception/TLS machinery.
9. **Frame bring-up** — first command list, first shader translation, first texture upload, first present.
10. **Steady state** — asynchronous cache/translation/upload/decompression with deterministic correctness boundaries.

### 3.2 Import resolution

**[Design]** A clean implementation should make this a declarative policy table:

```text
module name/version + export -> action:
  emulate(module, implementation)
  host_forward(host dll, constraints)
  title_local(path resolution rules)
  patch_interception_shim(constraints)
  stub(reason, ret behavior)
  fail_fast(security/correctness reason)
```

Do not silently return success from unknown APIs. A missing API is either an explicit compatibility decision or a correctness failure.

## 4. Unified memory and XMem architecture

### 4.1 Console contract

Console memory is unified but not uniform. The emulator must preserve partition ownership, title budgets, bandwidth-class visibility, page-size behavior, cache/coherency attributes, graphics-visible mappings, aliasing/remapping rules, and allocation-failure behavior. Physical backing identity and virtual address identity are separate concepts: the same virtual address can be remapped, and the same physical pages can be aliased. GPU-visible memory must obey the graphics protection and initialization rules rather than being treated as an ordinary host heap.

### 4.2 Recommended emulator memory map

**[Design]** Build memory as four cooperating layers:

1. **Title virtual memory layer** — owns CPU mappings, page protections, write watches, low-memory constraints, aliasing, and host reserve/commit strategy.
2. **Physical-page authority** — stable physical page IDs independent of virtual mappings; all aliasing and remapping operations update this authority first.
3. **GPU residency/copy layer** — decides which pages exist in host GPU resources, in what form (direct host resource, upload shadow, arena copy, texture staging), and when writes move CPU→GPU or GPU→CPU.
4. **Debug/event journal** — records allocate/free/map/unmap/write-watch/fence/upload/download events with timestamps and submission IDs.

The physical-page authority is the canonical state. No descriptor, texture, command buffer, RT structure, or shader-memory subsystem may infer ownership solely from a virtual address range.

### 4.3 Visibility model

**[Design]** Every write should eventually be classified as one of:

- CPU write to directly coherent host memory;
- CPU write observed by write-watch/journal and needing upload;
- GPU write to a host resource needing copy-back or fencing;
- GPU write to reconstructed dynamic memory that may never be copied back unless title visibility requires it;
- metadata write (descriptors, commands, fence values) with special decode semantics.

## 5. HLE system runtime

**[Design]** Implement HLE as independent modules with explicit ABI versions, object lifetimes, thread-safety notes, and error behavior:

- XMem and memory hooks;
- thread/scheduler/lifecycle;
- XGamerRuntime object model/async/error conventions;
- file system/device namespace;
- DirectStorage;
- GameInput/input devices;
- audio/APU/XMA;
- streaming install/package metadata;
- middleware import interposition only where justified.

**[Design]** System HLE must expose a lifecycle bus. GPU submission, DirectStorage, audio, input, presentation, and title threads should all observe Running/Constrained/Suspended transitions rather than independently guessing.

## 6. D3D12.X object and command architecture

### 6.1 ABI surface

**[Xbox fact]** D3D12.X is similar to PC D3D12 but not identical: PresentX rather than a DXGI swapchain, frame-event scheduling APIs, different heap/display flags, different command-queue thread-safety assumptions, modified resource flags/alignment rules, no COPY list type, retail validation differences, and explicit title responsibility for fence-protected destruction.

**[Design]** Keep ABI emulation separate from translation policy:

- **ABI layer** — object layout, vtables, COM reference counting, return codes, thread affinity, exact argument marshalling.
- **Semantic layer** — what each call means in Xbox terms.
- **Host translation layer** — how semantic operations become host D3D12/DXGI/NVIDIA operations.

This separation prevents host implementation details from leaking into title-visible object behavior.

### 6.2 Command recording and execution

**[Design]** This COM-level translation is the correct architecture for a first emulator. Do not build a PM4 interpreter unless evidence shows a title bypassing the API surface. The compatibility target is the title-visible D3D12.X contract, not the internal Microsoft driver implementation.

### 6.3 Indirect execution

**[Design]** Treat indirect execution as a first-class invariant-bearing subsystem:

- validate command signatures at creation;
- enforce Xbox resource/indirect-buffer flags;
- preserve argument-buffer visibility and lifetime;
- rewrite unsupported stride/count/offset cases deterministically;
- log every dropped command with pass/shader/frame identity.

## 7. Shader translation architecture

### 7.1 Input format

**[Xbox fact]** Xbox shader compilation uses a DXC frontend plus closed Xbox backend. Runtime containers may include DXIL/Xbox metadata and compressed hardware-stage microcode.

### 7.2 Translation pipeline

**[Design]** Use a staged, cacheable pipeline:

```text
container parse
  -> Xbox metadata extraction
  -> GFX10 disassembly/decode
  -> SSA-ish IR
  -> control-flow structurization
  -> semantic analysis of resources/descriptors/waves/barriers
  -> host abstraction selection (wave32, paired wave, wave64, approximate policy)
  -> DXIL emission
  -> validation/cache key/write
```

Cache keys must include all translation-affecting host and environment settings: wave policy, group-sync policy, descriptor indexing model, loop limits, memory indexing model, NaN/rounding policy, host feature flags, compiler version, and debug instrumentation.

### 7.3 Wave semantics

**[Design]** Do not treat wave64 as a minor codegen option. It is a semantic domain. Classify each shader as:

1. wave-size independent;
2. exactly representable in wave32;
3. exactly representable by paired lanes or controlled emulation;
4. exact only with native wave64;
5. approximate;
6. unsupported.

Store that classification in the pipeline cache and expose it in debugging UI/logs.

## 8. Descriptor architecture

**[Xbox fact]** Console descriptor records have RDNA-sized layouts: view descriptors are compact fixed records, samplers smaller, and shader-visible heaps can be manipulated in ways PC D3D12 does not expose identically. Titles may write descriptors as raw memory.

**[Design]** Implement descriptor virtualization as a database, not a byte-copy side effect:

- canonical title heap slots;
- decoded descriptor type/resource/layout/state;
- host heap placement generation;
- write generation numbers;
- fence/submission retirements;
- dynamic table allocator;
- null/clamped slot policy;
- validation of resource lifetime and type compatibility.

Raw-copy fast paths are acceptable only when they update the same dependency graph.

## 9. Texture and compression architecture

**[Design]** Split texture handling into:

1. layout calculator — exact placement/alignment/mip tail behavior;
2. compression-metadata model — even if host cannot use hardware DCC equivalently;
3. dirty-region tracker — write watches/page hashes/subresource extents;
4. conversion worker — CPU SIMD or GPU compute detile/decompress;
5. host resource cache — keyed by layout/format/sample/mips/usage;
6. readback/copy-back path — for CPU-visible or lockable textures.

Never silently drop non-zero planes or invisible descriptor uses in a correctness-focused build. Performance modes may skip work only when labeled approximate.

## 10. Queues, fences, submission, presentation

### 10.1 Queue semantics

**[Xbox fact]** Scarlett exposes one title graphics queue and multiple compute pipes/hardware queues, but title-visible API behavior is the contract. Enhanced barriers and synchronization have console-specific deviations.

### 10.2 Fences

**[Design]** Fences are part of memory coherence, not just synchronization. A fence signal must imply all prior memory effects in the correct visibility domain are ordered before the value becomes title-visible.

### 10.3 Presentation and frame scheduling

**[Xbox fact]** PresentX and frame scheduling APIs are console-specific; presentation is not just DXGI swapchain presentation.

**[Design]** Implement presentation as a pipeline stage:

```text
title PresentX request
  -> require submission flush/ordering
  -> resolve/copy final title frame into presentable host image
  -> optional DLSS FG/Streamline interception
  -> host DXGI present
  -> frame event/latency statistics update
```

Do not allow host vertical sync or frame generation to reorder title-visible fence completion or frame events.

## 11. DirectStorage, input, audio

### 11.1 DirectStorage

Implement DirectStorage as a queue and completion-state machine, not as a thin asynchronous file wrapper. Preserve request ordering, enqueue/submit boundaries, cancellation/error semantics, status/fence/event signaling, destination-memory visibility, compression routing, and the strictly-greater-than-half-capacity auto-submit rule. Host threading and NVMe overlap are implementation details.

### 11.2 Input

Implement input as a lifecycle-aware service with focus/suspend state, device capability reporting, timestamped input events, and deterministic ordering relative to the emulated frame clock. Do not sample host input directly inside rendering code; normalize it through the runtime service so pause, resume, focus loss, and latency measurement behave consistently.

### 11.3 Audio

**[Design]** Treat audio as two layers:

- host output/mixing through WASAPI or middleware passthrough;
- emulation of console APU/XMA/SHAPE-visible objects where titles depend on them.

## 12. DLSS/Streamline integration

**[Design]** DLSS Super Resolution, Frame Generation, Reflex, and PCL are host post/performance features layered above correct rendering. They must not be required to make the base output correct.

**[Risk]** Frame generation can mask low base frame rate and introduce latency/artifact variables. Never use FG metrics as evidence of emulator performance or correctness. Measure base rendering without FG first.

## 13. Debugging, validation, and observability

**[Design]** Build instrumentation into the architecture from day one:

- stable submission/frame IDs across CPU, GPU, descriptor, texture, storage, RT, and presentation logs;
- import-resolution report;
- shader translation report with exact/approximate/wave classification;
- descriptor heap occupancy and dynamic-slot metrics;
- memory map/physical page journal;
- texture dirty/upload/readback accounting;
- fence timeline;
- TDR/device-lost capture;
- optional WARP/software-device mode for wild-access diagnosis;
- deterministic replay of command streams where possible.

## 14. Key architectural decisions

| Decision | Recommendation | Rationale |
|---|---|---|
| CPU execution | Native x86-64 in-process execution | Matches architecture; avoids dynarec complexity; security sandboxing becomes critical. |
| GPU command translation | COM-level eager translation to host D3D12 | Matches title-visible ABI; PM4 is internal implementation detail. |
| Memory source of truth | Physical-page authority plus visibility journal | Aliasing/remapping/copies are too complex for virtual-range-only tracking. |
| Descriptor model | Canonical decoded database with host mirror | Required for lifetime, validation, dynamic tables, and host heap limits. |
| Shader translation | Semantic staged pipeline with wave classification | Wave64 cannot be handled by syntax-level translation alone. |
| Texture correctness | Exact layout model, dirty extents, all planes where required | Current whole-texture/plane-0 approaches are performance shortcuts, not final correctness. |
| Fences | Treat as memory visibility boundary | Titles use fence reads to infer memory safety. |
| RT | Validate BVH/SBT/scratch domains explicitly | Invalid wild reads can hang or corrupt the host. |
| DLSS | Optional host feature above base renderer | Avoid masking base correctness/performance. |
| Validation | Invariant-first test harness | Retail console behavior lacks PC-style validation; emulator must supply its own. |
