# Host Translation Notes for GPU, Memory, and D3D12.X

This document converts the GPU, memory, synchronization, texture, and presentation behavior described in the preceding chapters into concrete host-translation design rules. It separates behavior that must remain semantically faithful from hardware detail that can be approximated or discarded.

## 1. Semantic — must model faithfully

| # | Console behavior | Why it's correctness-critical | Host translation approach |
|---|---|---|---|
| 1 | **Unified VA**: `D3D12_GPU_VIRTUAL_ADDRESS` ≡ CPU pointer in low 1TB; low-4GB zone for descriptors/PSOs | Titles embed raw GPUVAs in descriptors, indirect buffers, shader data structures, page mappings. Cannot renumber freely. | Reserve a large host VA region mirroring the console layout (incl. a low-4GB zone for 32-bit encodings). Keep console GPUVA ↔ host allocation translation table keyed on *console* addresses, not host pointers. |
| 2 | **CPU writes to graphics memory are directly GPU-visible** (no upload heaps required) | Titles write constants/vertices/command-adjacent data from CPU at any time. | Map console graphics memory as host-visible device memory (or host memory + copy-on-use with full invalidation tracking). Hidden re-upload batching breaks coherence assumptions. |
| 3 | **GPU-timeline page remapping** (`CopyPageMappingsX` et al.) | Texture streaming changes what a fixed GPUVA points at *mid-frame*; resources are placed at VAs, not objects. | First-class remap op in the translated command stream: rebind host backing at the queue position, respecting the flush/TLB-flush semantics (before/after ordering). Never cache VA→backing resolution across frames. |
| 4 | **Fence = ordered memory write + poll**; `SignalX/Signal2X` flush control | Fence completion implies memory visibility of everything the flush covers; titles depend on this for resource lifetime (fence-protected destruction). | Host timeline semaphores/fences keyed to actual queue completion of the translated work. Signal values must become visible only after the covered writes are visible. |
| 5 | **Enhanced barrier axes: sync/access/layout independent**; no promotion/decay; no ECL-boundary implicit sync | Xbox titles under-declare synchronization vs PC expectations *because the driver model differs* — copying host-style assumptions in either direction causes races or deadlocks. | Translate sync→host pipeline barriers stage-mapped; access→memory dependency scope; layout→host image layout transition *plus* logical compression-state machine. |
| 6 | **Compression metadata lifecycle**: fast clear → eliminate on write→read; discard invalidates; DCC/CMask/HTile planes exist in memory | Even if host compression is dropped, titles observe cleared-content semantics: reading never-touched fast-cleared regions must yield the clear color; reads after discard are undefined. Layout transitions carry hidden GPU work. | Track per-resource "clear color validity" logical state; implement clear-eliminate as an actual fill pass (or host-native fast clear if semantics match). Skip physical metadata planes but parse them out of memory footprints. |
| 7 | **Reverse mip order / mip-tail-at-0 / array-of-mip-chains / block-padded swizzles** | Texture upload is garbage otherwise. | Detile per XG layout model during upload (see TEXTURE_LAYOUT_COMPRESSION §8); parameterize per-console SKU for X/T modes. |
| 8 | **Frame pacing machinery**: interval clock, frame events, pipeline tokens, statistics | Titles gate CPU simulation on `WaitFrameEventX`, steer dynamic resolution via `GetFrameStatisticsX`, validate tokens on present. Broken pacing = broken game logic timing, not just vsync issues. | Implement a virtual frame clock honoring interval/period runahead semantics; propagate tokens; fabricate *plausible* statistics — but be aware DRS feedback loops react to reported GPU time. |
| 9 | **Plane compositing** (2 title planes, premultiplied alpha, linear-space compositing, per-plane rects/colorspace) | HUD/background split rendering is user-visible composition. | Composite planes in-order with correct alpha/colorspace handling before host presentation. |
| 10 | **Queue topology**: 1 graphics queue; compute pipes 0–3 with priority pairing; queues not thread-safe; DMA engine queue | Work distribution across pipes affects overlap timing titles rely on for async compute correctness *and* performance assumptions. | Map pipes→host queues by capability; preserve per-queue in-order execution; replicate priority hints where host API allows. |
| 12 | **Resource destruction is fence-gated by the title** | Use-after-free bugs in the title were *their* problem on console; an emulator redefining lifetime can resurrect them. | Defer host backing destruction until fence completion, exactly as titles intend. |

## 2. Performance-only — safe to drop or fake

- PM4 packetization, CE/PFP/CPDMA microarchitecture, context rolls, RB+, DPBB, cache policy bits (GLC/SLC/DLC), parameter/position cache limits, occupancy limits, wave32-vs-wave64 issue behavior — pure hardware micro-detail. *Except* where baked into compiled shader binaries (VGPR budgets etc.) — the host shader compiler simply deals with worst case.
- `PrefetchPipelineStateX`/`PrefetchMemoryX` — no-op candidates (ATG doubts their modern value even on hardware).
- Bandwidth classes (GPU-optimal vs standard): host memory is uniform; ignore beyond allocation bookkeeping.
- `SetGpuMemoryPriorityX`: Xbox One legacy, ignore.
- Physical contiguity of 2MB pages, TLB pressure effects: invisible on host.
- Encryption behavior of cached garlic memory.
- Counter sets / PIX capture APIs: stub with plausible zero data.
- XDXR intersection hardware specifics: translate DXR semantics; ignore BVH-memory-layout micro-optimizations.

## 3. No-op vs must-implement quick table (API surface)

**Implement semantically:** ExecuteCommandLists2X (flags + tokens), SignalX/Signal2X/WaitX/SyncTopOfPipeX/SyncBottomOfPipeX, ResourceBarrier(X) + EB Barrier, CopyPageMappings* family + RegisterPagePoolX, CreatePlacedResourceX family + placed SRV/UAV creation, PresentX + frame pacing trio, DMA list copy ops (LZ/JPEG need real implementations eventually — compressed asset paths depend on them), SetFrameIntervalX/ScheduleFrameEventX/WaitFrameEventX/GetFrameStatisticsX, SuspendX/ResumeX (save/restore lifecycle), Write*BottomOfPipe2X, OMSetSampleMaskX/RSSetShadingRateX (VRS is content-visible), ExecuteIndirect + indirect state rules, descriptor heap copy semantics (shader-visible as source), optimized-clear handling.

**Stub-acceptable initially:** prefetch hints, driver hints (except DONT_SYNC_ON_CLEAR_OR_COPY — treat as barrier-relevant), counter sets, live debugging, hang reporting, custom fence locations (can honor as plain memory writes), manual TLB invalidation, HDR tone mapper hooks, XG Memory library internals (it's title-side anyway), memory QoS.

**Dangerous when silently wrong:** anything touching ordering/visibility, page mappings, placed resources, indirect execution, frame tokens. These must at minimum log loudly when hit unimplemented.

## 4. Known interaction hazards for emulation

1. **Timing-sensitive latent synchronization bugs**: titles that accidentally under-synchronize may appear to work on console because hardware timing is deterministic. A host implementation should begin with conservative ordering and relax it only when correctness tests prove the dependency graph.
2. **Missing-first-run pipeline hitching masquerading as corruption**: Xbox titles assume deserialized PSOs never compile at runtime. If host translation compiles shaders lazily, first-use hitches reorder timing-sensitive effects; validate before blaming barrier logic.
3. **Wave width**: the hardware SIMD substrate is 32 lanes, but shader semantics may be wave32 or wave64. Treating every shader as wave32 breaks `Wave*`-intrinsic-dependent content such as reductions and compaction. Classify each shader before translation; never assume uniformity.
4. **MSAA sample-position intrinsics**: when titles use `SetSamplePositions`/`RSSetMSAAParametersX`, HLSL intrinsics lie even on hardware — translated shaders must source positions the same (incorrect) way the title expects, or better: replicate title intent, not hardware truth, when they conflict.
5. **`SV_Position.zw`-via-attribute and VRS interplay**: shader binaries may be compiled with `__XBOX_SV_POS_ZW_VIA_ATTRIBUTE` — the recompiled host shader must preserve the extra attribute plumbing or VRS-dependent content (transcoded HTile shading rates) misbehaves.
6. **Memory pressure behavior**: Series S titles run within ~8 GiB budgets using streaming/page remapping. A host with 16+ GB VRAM+RAM has slack, but titles *depend* on remap-driven streaming being cheap; if translation makes remaps expensive, streaming hitches appear even with abundant memory. Do not hide memory exhaustion by silently overcommitting: budget queries and allocation failure behavior must remain consistent. At the same time, do not inject artificial failures outside the documented budget model.
7. **Noncoherent/cached-garlic rules**: console titles sometimes read GPU-written memory without CPU cache maintenance because hardware coherence covered specific flavors. Host correctness depends on getting the allocation-flavor → host-memory-type mapping right, particularly NOCACHE command/fence memory.
8. **Present cadence coupling**: frames display at the frame interval regardless of render completion on hardware (late frames tear/drop per immediate-threshold rules). Games measure and adapt. An emulator that presents "whenever rendering finishes" changes adaptation behavior — implement the interval clock even before implementing tearing accurately.

## 5. Suggested implementation order (risk-ranked)

1. Unified memory + placed resources + GPUVA identity (everything else depends on it).
2. Fence/queue/token ordering skeleton + conservative barrier translation.
3. Texture layout/detile upload path (linear + 4KB_S first, then X-modes per SKU).
4. PresentX minimal (single plane, correct pacing clock) then dual-plane compositing.
5. Page mapping APIs + streaming workloads.
6. Compression-metadata logical state (fast clear correctness).
7. ExecuteIndirect + indirect state correctness.
8. EB barrier path replacing legacy translation; relaxed copy serialization behind hint.
9. Performance passes: async compute distribution, DMA engine ops, PSO deserialization semantics.

## 6. What would invalidate these notes

- Discovery that target titles use execute-before-close heavily (then incremental submission becomes semantic, not optimization).
- Titles shipping EB-only paths with aggressive aliasing/self-copy — needs full layout state machine earlier.
- ARM or tiled-host-GPU targets — coherence and detile cost assumptions change substantially.
