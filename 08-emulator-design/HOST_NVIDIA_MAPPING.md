# Host NVIDIA Mapping

This document classifies Xbox Series X|S platform capabilities by how they map to Windows + D3D12 + NVIDIA-class hardware. The purpose is not to enumerate every API; it is to identify where translation is natural, where semantic emulation is required, and where exact reproduction is impossible or impractical.

## 1. Classification legend

- **Direct** — host has a close semantic equivalent; mostly marshalling/translation.
- **Adapted** — host can implement behavior, but object lifetime/ordering/layout/ABI must be translated carefully.
- **Emulated** — no close host equivalent; implement software model, reconstruction, or semantic simulation.
- **Approximate** — exact behavior not practical on NVIDIA; controlled approximation with explicit labels.
- **Impossible/unsupported** — cannot faithfully reproduce on consumer Windows/NVIDIA; do not claim exactness.

## 2. CPU, memory, and system runtime

| Xbox capability | Mapping | Recommended host implementation | Notes |
|---|---|---|---|
| x86-64 Zen 2 title code | Direct | Execute native code in-process or in sandboxed process | CPU emulation unnecessary; security isolation still important. |
| AVX2-class SIMD | Direct | Require/check AVX2 | Use CPUID preflight; fail clearly if absent. |
| 7 physical/14 logical title cores | Adapted | Host affinity masks/job objects/thread priorities | Exact core topology unavailable; preserve semantics not exact silicon scheduling. |
| Unified memory, CPU address == GPU address | Approximate/Emulated | Model unified visibility with shadows/copies/write watches or host unified-memory-like resources | NVIDIA PC D3D12 does not expose console unified-memory semantics. This is a core emulator problem. |
| 64 KiB/2 MiB page classes | Adapted | VirtualAlloc/section objects + emulator page authority | Host page granularity differs; maintain console page abstraction. |
| GPU-optimal vs standard memory bandwidth classes | Impossible exact | Allocate host resources heuristically; expose console budgets to title | NVIDIA has VRAM/system-memory split, not Series X bandwidth-class memory map. Performance cannot match exact topology. |
| Low 4 GiB GPU-visible allocations | Adapted | Reserve/allocate low virtual memory or emulate handles | Needed for 32-bit address fields; fragile on Windows ASLR/address-space use. |
| Page remapping/scatter mapping | Emulated | Canonical physical-page IDs, mapping table, invalidation events | Must integrate with fences and texture/descriptor dirty tracking. |
| Kernel object memory budgeting | Approximate | Account host object overhead separately | No exact analog; use conservative budgets. |
| Lifecycle Running/Constrained/Suspended | Emulated | Global lifecycle bus, timers/events, resource policies | Host window focus is not equivalent. |

## 3. D3D12X API and object model

| Xbox capability | Mapping | Recommended host implementation | Notes |
|---|---|---|---|
| Core D3D12 device/resources/PSOs/lists | Adapted | Host D3D12 objects behind console ABI | Closest part of mapping, but ABI/validation/flags differ. |
| Console COM/vtable layout | Emulated | Custom object layouts/vtables/refcounts | Must match title expectations exactly. |
| PresentX / no normal DXGI swapchain | Adapted/Emulated | Internal frame resolver + host DXGI present | Preserve frame events/statistics and present ordering. |
| SetFrameIntervalX / ScheduleFrameEventX / WaitFrameEventX / frame statistics | Emulated | Frame scheduler service fed by present/completion timestamps | Do not expose raw DXGI behavior as equivalent. |
| No COPY list type | Adapted | Route copies through direct/compute/copy host mechanisms while preserving console ordering | Host copy queue can optimize only if ordering model permits. |
| Queues not generally thread-safe | Adapted | Enforce console-visible serialization even if host objects allow concurrency | Hidden host parallelism must not expose reordering. |
| Enhanced barriers | Adapted/Approximate | Translate to host enhanced barriers or legacy barrier sequences | Xbox deviations exist; NVIDIA behavior may differ under divergence/split barriers. |
| Retail console validation absent | Emulated internally | Emulator validation layers, strict diagnostics | Host validation is useful but not sufficient or identical. |
| Fence-protected destruction | Adapted | Host dependency retirement graph | Hidden copies/descriptor mirrors extend lifetimes beyond title objects. |
| Creation-at-address / object placement | Emulated | Controlled memory/object layout shims | ABI-sensitive; avoid host allocations in title-visible memory unless exact. |

## 4. GPU execution, waves, and shaders

| Xbox capability | Mapping | Recommended host implementation | Notes |
|---|---|---|---|
| RDNA2 GFX10 shader ISA | Emulated | Decode GFX10, IR, structurize, emit DXIL | Core translation workload; not direct because host is NVIDIA. |
| DXBC/Xbox container metadata | Adapted | Parse container/XDAT/xbop/compressed microcode | Do not require original compiler. |
| wave32 | Mostly direct/adapted | Emit wave32-compatible DXIL where semantics independent | NVIDIA native wave size is commonly 32. |
| wave64 | Approximate/Emulated | Strategy cascade: exact transforms where possible, paired lanes, controlled emulation, refuse unsupported | Cannot assume exact NVIDIA wave64. Semantic classification required. |
| 64-bit ballots/reductions/permutex | Emulated/Approximate | Multi-wave communication via groupshared/atomics/control transformations | High correctness and hang risk. |
| Group barriers under divergence | Approximate | Avoid illegal host barriers; transform control flow; label approximation | NVIDIA barrier waits can TDR if unreachable for some threads. |
| Mesh shaders | Adapted | Host mesh shader pipeline if supported | Preserve console group numbering/output semantics. |
| Immediate samplers/static sampler behavior | Adapted | Host static samplers plus comparison-filter handling | Must match console encoding. |
| Typed-format vertex fetch | Emulated | Raw buffer loads + format conversion in shader | Host input layout cannot directly represent shader-controlled fetch. |
| IEEE rounding/NaN details | Approximate/Emulated | Explicit numeric guards/emulation where required | Exact GPU behavior may differ by compiler/driver. |
| EXEC mask semantics | Emulated | Control-flow structurization and active-lane reconstruction | This is deeper than syntax translation. |
| Shader-visible descriptor indexing | Adapted | SM6.6 `ResourceDescriptorHeap[]`/direct indexing where available | Requires careful heap size/index clamping. |

## 5. Descriptor heaps and resource binding

| Xbox capability | Mapping | Recommended host implementation | Notes |
|---|---|---|---|
| Fixed-size console descriptors | Adapted | Decode console records; create host descriptors | RDNA-sized records are not host descriptors. |
| Shader-visible heap as copy source/raw memory | Emulated | Write-watch/hook/journal + canonical descriptor database | Raw CPU copies are semantically descriptor writes. |
| Very large bindless heaps | Approximate | Null-slot clamp, multi-bank remap, sparse remapping | NVIDIA commonly caps view heap count lower than ideal; cannot ignore. |
| Dynamic per-draw descriptor tables | Adapted | Ring/bank allocator with fence retirement | Exhaustion causes dropped draws or corruption. |
| Root CBV/SRV/UAV | Direct/adapted | Host root descriptors | Address/alignment rules may differ. |
| Sampler descriptors | Adapted | Host sampler heap/static samplers | Comparison filtering and border behavior need exact mapping. |

## 6. Texture layout and compression

| Xbox capability | Mapping | Recommended host implementation | Notes |
|---|---|---|---|
| RDNA2 tiled texture layouts | Emulated | Layout calculator + CPU SIMD/GPU detile + host texture upload | Host cannot directly sample console tiled bytes in general. |
| BC formats | Mostly direct after detiling | Preserve compressed blocks or decompress depending host layout | Bitwise layout tests required. |
| Depth/stencil planes | Adapted/Emulated | Plane-aware conversion and host resource creation | Must not be omitted in correctness builds. |
| DCC color compression | Approximate/Impossible exact | Model visible behavior; decompress/expand clears and writes as needed | NVIDIA hardware compression is different and not title-transparent in same way. |
| HTile/CMask depth compression | Approximate/Impossible exact | Model depth-visible semantics, not hardware metadata | Exact compression behavior cannot be reproduced on NVIDIA. |
| Fast-clear semantics | Emulated | Track clear values and expansion ordering | User-visible correctness matters even if compression is not exact. |
| Display-plane/tiled scanout details | Approximate | Resolve to normal host presentable image | Host display stack differs fundamentally. |

## 7. Memory synchronization and copy paths

| Xbox capability | Mapping | Recommended implementation | Notes |
|---|---|---|---|
| GPU fence writeback to memory | Emulated/Adapted | Host fence + CPU-visible memory publication ordered correctly | Must preserve memory visibility, not only event signaling. |
| Copy engine/DMA list behavior | Approximate | Host copy queue/direct-list copies/compute copies depending size/ordering | Xbox has platform-specific DMA behavior; performance characteristics differ. |
| Pipeline statistics/query-like behavior | Adapted/Emulated | Host queries or shader instrumentation | Timing/semantics may differ. |
| Multiple hardware compute pipes/contexts | Approximate | Host queues/streams or serialized model | Consumer NVIDIA does not expose same queue/pipe topology. Preserve title-visible ordering first. |

## 8. Ray tracing

| Xbox capability | Mapping | Recommended implementation | Notes |
|---|---|---|---|
| DXR-like acceleration structures/API | Adapted | Host DXR where compatible | API similarity helps only if console-specific behavior is understood. |
| XDXR extensions/inline traversal shapes | Emulated/Approximate | Shader rewrite/validation/custom traversal where required | Exact node formats and wave coupling matter. |
| `image_bvh_intersect_ray` style ISA operations | Emulated | Translate to DXR/host traversal or software/approximate node tests | Not direct NVIDIA ISA. |
| BVH node memory formats | Emulated | Validate/convert/build host acceleration structures | Faulty memory reconstruction can hang/corrupt GPU. |
| Coherent traversal wave32-only assumptions | Approximate | Classify shader wave dependencies | Host wave size and occupancy differ. |
| Scratch sizing/lifetime | Emulated | Conservative allocation and validation | Wrong-GDK/offline-built structures are a major risk. |

## 9. Storage, input, audio

| Xbox capability | Mapping | Recommended implementation | Notes |
|---|---|---|---|
| DirectStorage batching/status arrays/fences | Emulated | Worker pool + ordered completion + memory invalidation | Host Windows DirectStorage may help but does not automatically provide Xbox semantics. |
| MDU compression/BCPack/zlib/deflate | Adapted/Emulated | Software decode, GPU-assisted optional | Preserve bit-exact output and error behavior. |
| Hardware queue priorities/throughput | Approximate | Weighted scheduling | Exact console hardware performance impossible; semantic ordering is required. |
| GameInput device model | Adapted | XInput/Raw Input/SDL-like host backends + Xbox API facade | Deterministic IDs/history/timestamps. |
| SHAPE/APU DSP graph | Emulated/Approximate | Software DSP graph or host audio middleware mapping | Full hardware behavior impractical; silence is not correctness. |
| WASAPI/middleware output | Direct/adapted | Host audio path | Many middleware paths can map naturally. |

## 10. DLSS/Streamline and NVIDIA-specific features

| Capability | Mapping | Recommended implementation | Notes |
|---|---|---|---|
| DLSS Super Resolution | Adapted | Streamline/NGX integration using correct color/depth/MV/exposure | Optional host enhancement. |
| DLSS Frame Generation | Adapted | Present-stage integration with correct latency markers | Never use as proof of base performance. |
| Multi Frame Generation | Hardware/runtime dependent | Feature-detect; do not promise | Unofficial unlockers are unverified and outside trusted design. |
| Reflex/PCL markers | Adapted | Integrate at input/frame boundaries | Useful for latency measurement. |
| NVIDIA driver wave/barrier behavior | Host constraint | Probe and adapt translation | Treat driver differences as cache-key inputs. |

## 11. Cannot faithfully reproduce on Windows/NVIDIA

These should never be represented as exact:

1. Series X memory bandwidth classes and unified-memory physical behavior.
2. RDNA2 hardware compression metadata behavior (DCC/HTile/CMask) at bit/hardware level.
3. Scarlett queue/pipe/context-count microarchitecture.
4. Exact GPU power/clock/cache behavior.
5. Exact audio DSP hardware behavior if relying on high-level host audio.
6. Exact display scanout/frame pacing hardware behavior.
7. Any security/provisioning/retail-console trust behavior.

The emulator can still preserve **title-visible results** for many of these, but the implementation must distinguish semantic compatibility from hardware equivalence.

## 12. Recommended NVIDIA capability probe

At startup, record and cache-key at least:

- D3D12 feature level and shader model;
- wave lane min/max;
- resource binding tier and shader-visible heap maximum by probe;
- typed UAV atomic/64-bit atomic support;
- mesh shader support;
- raytracing tier;
- enhanced barrier support;
- GPU upload heap/support flags;
- descriptor increment sizes;
- DXGI local/nonlocal memory budgets;
- driver vendor/version;
- Streamline/NGX versions and feature support;
- TDR/debug configuration;
- whether running on WARP/software fallback.

Every host-dependent translation decision must be derived from this probe, not hard-coded by GPU name.
