# D3D12.X API — PC-vs-Xbox deltas, objects, queues, fences, resources

## 0. API surface organization — critical for implementation

- The console D3D12 API = PC D3D12 API (as documented on Microsoft Docs) **plus Xbox extensions**. The GDK reference only documents the extensions; anything not mentioned is assumed to match PC. Interface-version numbers in the inventory below are illustrative rather than exhaustive.
- Two header/library pairs exist:
  - `d3d12_x.h` / `d3d12_x.lib` — cross-generation API (Xbox One family *and* Xbox Series). Reference pages marked "Xbox One family" mostly still apply to Series consoles; the docset is unified. **Caveat:** some of these pages describe Xbox-One-only hardware behavior (ESRAM, `SetGpuMemoryPriorityX`). Verify against Series-specific docs before trusting hardware claims.
  - `d3d12_xs.h` / `d3d12_xs.lib` — Series-X|S-only extensions (e.g. `Signal2X`, `SyncTopOfPipeX`, `ResourceBarrierX`, enhanced-barrier resource creation, XDXR batching, live debugging). Reference pages marked "Xbox Series consoles".
- Extended interface versions on Series: `ID3D12Device6/7/8/11`, `ID3D12GraphicsCommandList4/5/6/8`, plus cross-gen `ID3D12GraphicsCommandList2` etc. Enhanced barriers need `ID3D12GraphicsCommandList7::Barrier` (March 2023 GDK+). Newer resource creation: `ID3D12Device10::CreatePlacedResource2/CreateCommittedResource3/CreateReservedResource2` and Xbox `ID3D12Device11::CreatePlacedResourceX1/CreateComponentPlacedResourceX2` — all taking `D3D12_BARRIER_LAYOUT` instead of `D3D12_RESOURCE_STATES`.
- Unsupported-or-stub methods: some PC-inherited methods return `E_NOTIMPL`; some return `S_OK` as permanent no-ops (either because they are meaningless on console, or because samples call them incidentally). Do not assume an `S_OK` return means work happened. WARP adapter does not exist.

## 1. High-confidence semantic deltas from PC D3D12

High-confidence semantic deltas from PC D3D12:

1. **Command queues are NOT thread-safe.** The title must synchronize threaded access itself; misuse corrupts command streams and hangs the GPU. (PC queues are internally synchronized.)
2. **Queue multiplicity:** only one queue of each type via the standard API. `CreateCommandQueueX` allows explicit pipe/engine and queue-index selection — but still **only one graphics queue** ever. One compute or copy/DMA queue per available pipe/engine+index.
3. **No COPY command-list type** with `ID3D12GraphicsCommandList`. Instead: **`ID3D12XboxDmaCommandList`** — standard copy functionality **plus Xbox DMA engine extensions: LZ compress/decompress and JPEG decode**. Cross-platform code typically typedefs the copy-list interface.
4. **No DXGI swap chains.** Displayable `ID3D12Resource`s are created with `D3D12_HEAP_FLAG_ALLOW_DISPLAY` and presented directly with `PresentX` (details in `BARRIERS_SYNC_SUBMISSION.md` §7). `GetFullscreenState` doesn't exist.
5. **Indirect arguments excluded from GENERIC_READ.** Xbox `D3D12_RESOURCE_STATE_GENERIC_READ` = VERTEX_AND_CONSTANT_BUFFER | INDEX_BUFFER | COPY_SOURCE | NON_PIXEL_SHADER_RESOURCE | PIXEL_SHADER_RESOURCE — no INDIRECT_ARGUMENT. Indirect resources must be created with **`D3D12XBOX_RESOURCE_FLAG_ALLOW_INDIRECT_BUFFER`** and explicitly transitioned to `D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT`.
6. **Alignment differences:** copyable-footprint row pitch is **256-byte aligned** like the public copy-footprint contract, while hardware/XG tiling and placement can impose larger layout-specific alignment; do not conflate those constraints. Constant-buffer placement alignment **16 bytes** (PC: 256). The PC 64KB/4MB buffer alignment requirement does not apply (validation may still warn).
7. **Descriptor heaps:** on Xbox, shader-visible heaps **can** be copy sources for `CopyDescriptors`/`CopyDescriptorsSimple` (PC forbids); copies use an efficient cached read-only view. Xbox extensions add descriptor heap types, direct descriptor manipulation, root signature composition/broadcast variants. GPU-visible descriptor heaps are write-combined memory — CPU reads are uncached and slow (the Xbox One ERA driver maintained a cached read alias; GDK does not). RTV/DSV heaps are always CPU-cached regardless of visibility.
8. **Resource destruction is title-managed:** titles must insert fences after final GPU use of a resource and wait for them before releasing the object to refcount 0. The driver does not fully hide lifetime requirements.
9. **Driver flavors:** retail (no validation at all — bad parameters corrupt/hang), instrumented (PIX, lightweight), debug (validation; affects timing). Selected via `D3D12XboxSetProcessDebugFlags` / `ID3D12Debug::SetProcessDebugFlags`; validation level via `ID3D12Device::SetDebugFlagsX`. **Only retail ships.**
10. **Asynchronous command list execution** ("execute before close") exists as an Xbox extension — segments of a command list can be submitted to the GPU while the list is still being recorded (see `KickoffX`, command list flags below).
11. Legacy barriers on Xbox perform "conservative synchronization, invalidation, and **decompression** on usage transitions" rather than PC-style idle/flush behavior, and the Xbox-specific `PRESERVE_*` resource states (below) control compression behavior.
12. Intra-resource copies (same subresource src+dst) are supported via combined COPY_SOURCE|COPY_DEST state.

### Xbox-extended resource states (`D3D12_RESOURCE_STATES`)

- `D3D12XBOX_RESOURCE_STATE_PRESERVE_COMPRESSED_COLOR` / `_DEPTH` / `_STENCIL` / `_DEPTH_STENCIL` / `_INDIRECT_COLOR_CLEAR` / `_SCATTERED_COLOR_FMASK` — inhibit decompression on transition; resource stays compressed.
- `D3D12XBOX_RESOURCE_STATE_PRESERVE_EXPANDED_COLOR` / `_DEPTH` / `_STENCIL` / `_DEPTH_STENCIL` — counterparts keeping resource decompressed across transitions that would re-enable compression.

### Xbox-extended resource creation flags (`D3D12_RESOURCE_FLAGS`)

- `D3D12XBOX_RESOURCE_FLAG_ALLOW_DCC` — enable delta color compression (requires ALLOW_RENDER_TARGET to do anything per ATG slide 109).
- `D3D12XBOX_RESOURCE_FLAG_FORCE_TEXTURE_COMPATIBILITY` — compressed surfaces readable without decompress (slower reads, possibly lower compression ratio; caps compressed block at 128 B).
- `D3D12XBOX_RESOURCE_FLAG_ALLOW_INDIRECT_BUFFER` — required for indirect args.
- `D3D12XBOX_RESOURCE_FLAG_ALLOW_AUTOMATIC_GAMEDVR_TONE_MAP` — extra heap storage + per-Present GPU cost.
- `D3D12XBOX_RESOURCE_FLAG_PREFER_INDEX_BUFFER` / `_PREFER_INDIRECT_BUFFER` / `_PREFER_PREDICATION_BUFFER` / `_PREFER_STREAM_OUTPUT` / `_DENY_COMPRESSION_DATA` — recommended-but-optional optimization hints.
- `D3D12XBOX_RESOURCE_FLAG_USE_2MB_PAGES`-style behavior is achieved through allocation (`MEM_2MB_PAGES` + `XMemVirtualAlloc` + `CreatePlacedResourceX`), not a resource flag.

## 2. Device creation and hardware queries

- `D3D12XboxCreateDevice` with `D3D12XBOX_CREATE_DEVICE_PARAMETERS` (incl. `CreateDeviceFlags`, e.g. `D3D12XBOX_CREATE_DEVICE_FLAG_ENABLE_AUTO_HDR`). Creating a device implicitly initializes the graphics memory system equivalent to `D3D12ConfigureVirtualMemoryX` with defaults.
- `D3D12ConfigureVirtualMemoryX` (Series) / `D3DConfigureVirtualMemory` (Xbox One) — sizes the GPU page tables *before first graphics allocation*. Default ~20 MB of page tables mapping ~159 GB of virtual address space (GPU has 40-bit/1 TB addressing cap).
- `GetGpuHardwareConfigurationX` → `D3D12XBOX_GPU_HARDWARE_CONFIGURATION { GpuFrequency; HardwareVersion; GpuCuCount; }` — the supported runtime probe for console identity (`D3D12XBOX_HARDWARE_VERSION` enum distinguishes Anaconda/Lockhart-era parts).
- `SetDriverHintX` / command-list `DriverHintX` — driver behavior hints, notably `D3D12XBOX_CMDLIST_DRIVER_HINT_DONT_SYNC_ON_CLEAR_OR_COPY` (allow copies/clears to overlap after an up-front sync; worthwhile only with enough copies to amortize).
- `ReportGpuHangX`/`ReportGpuHaltX`, `SetHangCallbacksX`, `AddBlobToGpuHangDumpX` — HIX hang-dump integration.
- `EnableLiveDebuggingX`/`IsLiveDebugServerActiveX` — live shader debugging.
- `RegisterCustomFenceLocationX`/`UnregisterCustomFenceLocationX` — custom fence writeback locations.
- `EnableManualGraphicsTLBInvalidationX` + `ID3D12CommandQueue::InvalidateGraphicsTLBX` — manual control of GPU TLB invalidation.

## 3. Pipeline state objects: offline, derived, serialized

A console-major feature with no exact PC equivalent (PC "PSO caching" is only similar):

- **`SerializeGraphicsPipelineStateX` / `DeserializeGraphicsPipelineStateX`** (+ compute variants) — full pipeline state incl. precompiled shaders baked offline (via the PC-side driver `umd12_pc.dll`/`xgs12_pc_xs.dll`) into a blob shipped with the title. Deserialization never invokes runtime shader compilation. Key structs: `D3D12XBOX_SERIALIZE_GRAPHICS_PIPELINE_STATE`, `D3D12XBOX_DESERIALIZE_*`, `D3D12XBOX_SERIALIZE_SHADER`, `D3D12XBOX_SERIALIZE_FLAGS`.
- **`CreateDerivedGraphicsPipelineStateX`** — cheap runtime permutation of a base PSO changing only depth-stencil/rasterizer/blend/sample-mask state (`D3D12XBOX_DERIVED_GRAPHICS_STATE_TYPE`); guaranteed no shader recompile/patching. If the base was deserialized, the title must keep the GPU instructions memory alive for base+derived lifetimes; if created via standard `CreateGraphicsPipelineState`, the runtime refs the source automatically.
- Raytracing: `ID3D12Device8::SerializeStateObjectX`/`DeserializeStateObjectX` — offline-built RTPSOs (microcode compilation requires the full state object, impossible to fully precompile from DXIL alone).
- Memory motivation: offline+derived PSOs with stripped DXIL/root signatures saved up to ~300 MB in some games (DevDays GR08). PIX Pipeline States view distinguishes serialized/derived/runtime PSOs.
- `D3D12XBOX_PIPELINE_STATE_FLAG_DISABLE_RB_PLUS`, `D3D12XBOX_PIPELINE_STATE_FLAG_VS_NGG` (NGG vertex shaders — VS recompiled as mesh shader; requires `__XBOX_PRECOMPILE_NGG` in shader; mismatch → runtime recompile), amplification shaders require `XBOX_FORCE_MEMORY_BASED_ABI` on all shaders + `D3D12XBOX_ROOT_SIGNATURE_FLAG_FORCE_MEMORY_BASED_ABI` on the root signature.

## 4. Command queues and command lists

### Creation

```cpp
// d3d12_x reference, structs/d3d12xbox_command_queue_desc.md
D3D12XBOX_COMMAND_QUEUE_DESC { Type; Flags; EngineOrPipeIndex; QueueIndex; }
```
- DMA engine queues: engine index must be **1** on Series X|S (1–3 on Xbox One).
- Async compute: pipe index **0–3**; pipes 0/2 lower priority, 1/3 higher priority. Queue index ranges: pipe 0 → 0–5, pipe 1 → 0–2, pipe 2 → 0–3, pipe 3 → 0–3. All other types: 0.
- `D3D12XBOX_COMMAND_QUEUE_PRIORITY` — 7 levels, MEDIUM default.

```cpp
D3D12XBOX_COMMAND_LIST_DESC { Type; Flags; NodeMask; ResourceBarrierBatchSize; }
```
- `D3D12XBOX_COMMAND_LIST_FLAG_DISABLE_AUTOMATIC_KICKOFFS` — no auto submission of segments on execute-before-close.
- `D3D12XBOX_COMMAND_LIST_FLAG_ENABLE_IB_CHAINING` — required for `CHAIN_SEGMENTS` execute behavior.
- `ResourceBarrierBatchSize` — batching control for barrier packet generation.

### Execution/submission (details in BARRIERS_SYNC_SUBMISSION.md §5)

- `ExecuteCommandLists2X(Count, ppCommandLists, Token, Flags)` — frame-pipeline-token-aware execution. Flags: `NO_SWITCH_BUFFER` (skip SWITCH_BUFFER packet; title must guarantee same list isn't executed twice in a row) and `CHAIN_SEGMENTS` (one primary-ring-buffer kick instead of one per segment; needs IB-chainable lists). Graphics queues only at doc time. ATG recommends both flags.
- `KickoffX` — force-complete and submit the in-progress segment of an asynchronously-executing (unclosed) command list.
- `SuspendX`/`ResumeX` — connected-standby GPU state save/restore; must be called on render thread; all other D3D calls between them throw. Only "exclusive" titles need this; shared titles get implicit prolog/epilog state save per kickoff.
- `PresentX`, `SetHDRToneMapperX` — see presentation section in BARRIERS doc.
- `SignalX(fence, value, D3D12XBOX_FLUSH)` — Xbox One family; full control over pipe flushes. `Signal2X(fence, value, BoP sync params, ignored)` — Series version using `D3D12XBOX_SYNC_PARAMS`; use `WaitX` + `SyncTopOfPipeX`/`SyncBottomOfPipeX` for the wait side. **Always use SignalX/Signal2X, never PC-style `Signal`** (default `Signal` doesn't give flush control).
- `WaitX` — wait on fence with top-of-pipe flush control.
- `CopyPageMappingsX`/`CopyPageMappingsBatchX`/`ClearPageMappingsX` — GPU page table manipulation on the GPU timeline; graphics and DMA queues only, not compute. See MEMORY_RESIDENCY.md.

### Command list methods of note (Series)

- `ResourceBarrierX` — legacy-barrier superset returning the *action list* the driver computed (see BARRIERS doc §3).
- `SyncTopOfPipeX`/`SyncBottomOfPipeX` — raw cache/pipe sync primitives.
- `Write32BitValueBottomOfPipe2X`/`Write64BitValueBottomOfPipe2X` — fence-like memory writes with sync control.
- `PrefetchPipelineStateX`/`PrefetchMemoryX` — ATG suspects these are no longer wins on Scarlett ("check your old settings", slide 127).
- `CopyMemoryToMemoryX` — copy with `COPY_FLAG_NONE` (compute shader path) or `COPY_FLAG_USE_CP_DMA` (CP DMA engine; best for small copies like CB/descriptor patching; synchronous within CP).
- `DispatchMesh` (with March-2024 "BYOB" improvements), `DispatchRaysX` (scratch-space-aware XDXR dispatch, required for async compute), `BuildRaytracingAccelerationStructureBatched2X` (15–25× faster than sequential small builds), `OMSetSampleMaskX`, `RSSetShadingRateX` (+`D3D12XBOX_SHADING_RATE_SETTINGS_TYPE_PIXEL_CENTER_OFFSETS`), `SetComputeShaderLaunchParametersX`, `SetShaderScratchSpaceX`, `WritePrtLodStatisticsX`.
- `RSSetMSAAParametersX`/`SetSamplePositions` — must carry *complete* MSAA state; HLSL sample-position intrinsics return incorrect positions when these are used.

## 5. Fences and synchronization objects (API level)

- Fences are memory-location-based: a fence signal = GPU writes a value at end-of-pipe or end-of-shader event; waits poll memory. CPU visibility of writebacks is why fence memory uses `PAGE_GRAPHICS_NOCACHE` on Series (see MEMORY_RESIDENCY).
- `RegisterCustomFenceLocationX` allows title-controlled fence writeback locations.
- Frame events (`ScheduleFrameEventX`/`WaitFrameEventX`) are the frame-pacing primitive, distinct from fences — see BARRIERS doc §7.

## 6. Resources, placement, views

- `CreatePlacedResourceX(GPUVA, pDesc, InitialState, pOptimizedClearValue, riid, ppv)` — creates a resource *directly at a graphics virtual address* (no heap object). Used with `XMemVirtualAlloc` reservations + page mappings; virtual addresses are unified CPU/GPU so a `D3D12_GPU_VIRTUAL_ADDRESS` is castable to `void*`.
- `CreateComponentPlacedResourceX`/`X1`/`X2` — like above but up to **4 separate virtual addresses** for the resource's component planes (color, HTile, CMask/FMask, DCC metadata etc. per `D3D12XBOX_COMPONENT_PLACED_ADDRESSES`). X2 takes `D3D12_BARRIER_LAYOUT` initial layout.
- `CreatePlacedShaderResourceViewX`/`CreatePlacedUnorderedAccessViewX` (+ draw variants) — create view descriptors *directly* from GPUVA+format+dims, skipping resource object creation.
- `CreateCommittedResourceX` — committed resource with Xbox extensions.
- `GetCopyableFootprints1`/`GetResourceAllocationInfo2` — layout query variants.
- `CreateMinMipShaderResourceViewX`, `Get/SetShaderResourceViewPrtLodIndexX` — PRT/sparse-texture LOD control.
- `CreateSamplerX`, `D3D12XBOX_SAMPLER_DESC`/flags — extended sampler creation.
- Optimized clear values matter: clear color can be stored in resource descriptors (fast clear). Full rules in TEXTURE_LAYOUT_COMPRESSION.md.

## 7. Descriptor heaps and descriptors

- Additional Xbox heap types beyond PC's CBV_SRV_UAV/SAMPLER/RTV/DSV; direct manipulation APIs; composition/broadcast of root signatures.
- GPU-visible heap memory is write-combined, 32-bit-addressable (low 4 GB, allocated with `XMEM_GRAPHICS_32BIT_ADDRESS`); same for PSO memory. The driver allocates these long-lived 64 KB-aligned and passes them straight to `XMemVirtualAlloc` — a deliberate simplification vs the ERA driver's remapping machinery.
- DCC/texture-compatibility state, compression plane addresses etc. live partly inside descriptors — titles do not parse these, but XG library can create/inspect hardware-native texture descriptors offline.

## 8. Counter sets, PIX integration, debug

- `CreateCounterSetX`/`ID3D12XboxCounterSet` — GPU performance counter access.
- `PIXGpuBeginCapture`/`EndCapture`/`CaptureNextFrame` on the queue.
- `SetDebugCallbackX`/`SetDebugErrorFilterX`/`GetDebugFlagsX`/`SetDebugFlagsX`.
- `ID3D12Device8::SetShaderRecompileCallbackX`, `SetCompileTimeShaderPdbPathX` — shader servicing/tooling.

## 9. Misc platform facts affecting API behavior

- Planar video formats supported: NV12, P010, P016, 420_opaque, NV11.
- WIC2 present with codec caveats (no JPEG-XR/HD Photo, no CMYK, limited fixed/half float conversions).
- `D3D12XBOX_NODE_MASK` — single-GPU node mask constant used in heap properties.
- Swap-resource formats: B8G8R8A8/R8G8B8A8 (UNORM/SRGB), R10G10B10A2_UNORM; Series adds **R9G9B9E5_SHAREDEXP and A8_UNORM** (A8 = alpha companion plane for RGBE when blending planes) and optional **DCC-compressed swap resources**.
- Shader-visible fence/event behavior detail: `D3D12XBOX_FRAME_PIPELINE_TOKEN` threading through WaitFrameEventX → ExecuteCommandLists2X → PresentX is required for frame statistics correlation; present may be rejected without valid tokens.

## 10. Implementation priorities for a compatibility layer

Must-have semantics (incorrect results if wrong): indirect-buffer state exclusion, resource flag effects on layout/compression, alignment rules, placed-resource GPUVA model, fence write+wait pairing, frame token flow, PresentX ordering rules, descriptor heap memory properties.
Can-start-as-stub (log + count, fix later): prefetch hints, driver hints (except sync-affecting ones), counter sets, TLB invalidation control, debug callback plumbing, HDR tone mapper hooks.
Dangerous-to-drop silently: `ExecuteCommandLists2X` flags, `DONT_SYNC_ON_CLEAR_OR_COPY` hint (synchronization-relevant), `KickoffX`/async execution, DMA list LZ/JPEG operations, page mapping APIs.
