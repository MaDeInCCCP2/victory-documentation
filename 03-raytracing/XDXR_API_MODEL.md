# XDXR API model for emulator development

**Scope.** Xbox Series X|S raytracing as exposed through XDXR, with emphasis on the API/scheduler contract an emulator must reproduce. This is a technical summary, not a reproduction of the GDK documentation.

Confidence tags used here:

- **[D]** documented fact in the local Xbox corpus.
- **[S]** evidence from a local ATG sample.
- **[I]** inference or emulator-design conclusion.
- **[G]** unresolved gap or version-sensitive unknown.

---

## 1. High-level identity of XDXR

[D] XDXR is the Xbox Series X|S implementation of DXR. The foundational documentation describes it as a DXR 1.0 superset with callable shaders omitted, relative to the Windows 10 November 2019 DXR baseline. Later XFest material still describes callable shaders as the significant DXR 1.0 omission.

The important emulator consequence is that XDXR is **not merely a thin rename of PC DXR**. It is a fixed-platform implementation with:

- Xbox-specific root-signature ABI requirements;
- a driver-owned traversal-core/scheduler pair;
- Xbox-only ray flags and shader query intrinsics;
- a replacement for DXR 1.1 `RayQuery` shipped as source-level traversal headers;
- Xbox-specific BVH build options, offline RTPSO serialization, scratch sizing, compression, and rehydration APIs;
- a hardware BVH node model tied to RDNA2 texture-data-block intersection instructions.

---

## 2. Documented API differences from PC DXR

### 2.1 Callable shaders

[D] Callable shaders are unsupported. A callable table exists syntactically in the standard `D3D12_DISPATCH_RAYS_DESC` because the structure is shared with DXR, but an emulator should not expect valid Xbox content to depend on callable shader execution.

[I] For host translation, callable-table records should be treated as invalid use rather than silently ignored. Log and fail validation if a nonzero callable range is actually consumed.

### 2.2 DXR 1.1 `RayQuery`

[D] XDXR does not implement normal DXR 1.1 `RayQuery.TraceRayInline()`. Instead, titles include one of the `XDXRStandaloneTraverse*.hlsli` headers and use an `XboxRayQuery` object whose API is intentionally close to `RayQuery`.

[D] The standalone implementation can be used in shader stages that can allocate LDS/groupshared memory, principally compute and pixel. Compute is strongly preferred by the tooling documentation; PIX ray-path display is not available for inline traversal in draw events.

[G] The local corpus contains references to the headers and sample code that includes them, but **not the headers themselves**. See `INLINE_TRAVERSAL.md`.

### 2.3 Unsupported ray/pipeline flags

[D] `RAY_FLAG_SKIP_TRIANGLES`, `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES`, and the `D3D12_RAYTRACING_PIPELINE_FLAGS` mechanism are not supported in the general XDXR implementation. The recommended architectural workaround is multiple selective TLAS builds, which are cheap when batched.

[D] There is one narrow later exception for inline traversal: in HLSL 2021 / March 2024 GDK or later, template-form `XboxRayQuery<RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES>` is supported and is equivalent to disabling intersection-shader handling. It is not broad support for arbitrary use of the PC flag.

[D] Xbox adds `D3D12XBOX_RAY_FLAG_COHERENT_RAYS_HINT` (`0x1000`). It selects a coherent/hybrid traversal path when the ray flags and TLAS pointer are uniform.

### 2.4 Root signatures

[D] A global root signature used by raytracing must carry `D3D12XBOX_ROOT_SIGNATURE_FLAG_RAYTRACING`. In the Xbox enum this is an alias of `D3D12XBOX_ROOT_SIGNATURE_FLAG_FORCE_MEMORY_BASED_ABI` (`0x01000000`). The documentation says it cannot be expressed directly in HLSL root-signature syntax and must be set in code before serialization.

[D] The same enum has `D3D12XBOX_ROOT_SIGNATURE_FLAG_FORCE_COMPUTE_2_SPILL_AREA` and an internal XDXR combination. The memory-based ABI means root parameters enter shaders through memory rather than the normal user-data-register arrangement.

[I] This is a major incompatibility for binary-level shader reuse. Even if two root signatures look equivalent at the D3D12 API level, Xbox raytracing shaders are compiled against a different low-level calling convention. A host emulator cannot simply reuse host root-signature binaries or assume user-data register layouts match.

### 2.5 Xbox shader query extensions

[D] XDXR exposes extra shader-side query functions, including:

- `XDXR_RayTCurrent()` and `XDXR_RayTMin()`;
- retrieval of hit triangle vertex positions for hit/pending/committed states;
- retrieval of pending/committed BLAS leaf-node and instance-node pointers;
- `XDXR_SetShortCircuitIntersectNodes()` to force traversal toward a specified leaf/instance pair in combination with particular ray flags.

The documented motivation is avoiding payload growth and extra memory reads. Simple shadow/AO rays can test hit/miss after `TraceRay` without requiring a closest-hit or miss shader whose sole job is to write a boolean payload.

[I] These extensions expose XDXR implementation details that have no portable host equivalent. In particular, node pointers are meaningful only within Xbox's BVH representation. Do not attempt to preserve their numeric values when rebuilding acceleration structures through a host API; preserve semantic identity through side tables instead.

---

## 3. RTPSO creation, compilation, and linking

### 3.1 Runtime RTPSO creation

[D] Xbox raytracing shaders use DXR library shaders in the usual DXR sense; XFest documentation names `lib_6_3` for the original flow, while the March 2024 OfflineRT sample uses `lib_6_6` in its modern configuration. DXIL alone is not the final executable form for the fixed console.

[D] At `CreateStateObject`, XDXR compiles and links machine code. Compilation is per collection: fully resolvable functions are compiled to machine code and then used by pointer by the scheduler. Traversal-core functions are compiled on demand based on maximum attribute size and whether intersection shaders exist. This reduces memory, compilation time, and instruction-cache footprint.

[D] Large RTPSOs with hundreds or thousands of shaders can take seconds to create. Xbox cannot use the DXR 1.1 `AddToStateObject` model as a general solution because XDXR is not a full DXR 1.1 implementation.

[I] Treat an Xbox RTPSO as a linked, fixed-platform executable object plus metadata, not as a portable collection of independent DXIL libraries. The final scheduler/traversal calling convention is version-sensitive and not a documented stable ABI.

### 3.2 Offline RTPSOs and collections

[D] Xbox supports serializing RTPSOs with `ID3D12Device8::SerializeStateObjectX` and restoring them with `DeserializeStateObjectX`.

[D] Serialization does **not** preserve source DXIL, the full RTPSO description, local root signatures, or associations in a form suitable for validation/relinking. It stores compiled shader/machine code and enough export information to regenerate shader identifiers. A deserialized RTPSO cannot participate in normal collection linking or runtime subobject association.

[S] The OfflineRT sample demonstrates three creation modes:

1. runtime creation from embedded DXIL: maximum flexibility, maximum runtime compile/link cost;
2. runtime composition from serialized offline collections: fast linking while retaining some composition flexibility;
3. fully serialized RTPSO deserialization: fastest and least flexible.

[S] The same sample says serialized offline collections can be composed in roughly millisecond-scale linking operations, in contrast to potentially multisecond full RTPSO compilation.

[I] An emulator should separate two artifacts conceptually even if the title treats both as opaque blobs:

- **semantic pipeline description** — exports, hit groups, root signatures, shader config, pipeline config, associations; and
- **compiled fixed-platform payload** — scheduler-compatible RDNA code and identifiers.

The second cannot be executed on a host GPU. The first is what must be reconstructed or recovered for host pipeline generation.

### 3.3 Xbox raytracing options subobject

[D] The corpus documents `D3D12XBOX_RAYTRACING_OPTIONS` and a `CD3D12XBOX_RAYTRACING_OPTIONS_SUBOBJECT` helper. The exposed fields include a traversal override type and a deprecated short-stack boolean. Values include default, always-hit, and force-any-hit debug overrides.

[I] These are internal/debug-oriented controls. An emulator should record them for diagnostics but should not treat them as part of normal title semantics unless observed in real captures.

---

## 4. Shader identifiers and the Shader Binding Table

### 4.1 Conceptual model

[D] XDXR follows the DXR shader-binding-table model at the API level:

- a ray-generation shader record range;
- miss shader table range/stride;
- hit-group table range/stride;
- callable table range/stride;
- width/height/depth dispatch dimensions.

[D] Table base addresses must be 64-byte aligned. Record strides must be 32-byte aligned. Xbox-local copies of the public DXR structure documentation constrain table range/stride values to small DXR-compatible limits. Table memory must be in `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`.

[D] `DispatchRays` grid dimensions must multiply to no more than 2^30; any zero dimension launches no threads.

### 4.2 Shader identifiers are not portable

[D] Shader identifiers come from the linked Xbox state object and are required at the start of each shader record. OfflineRT documentation says identifiers remain obtainable even for serialized offline RTPSOs because exports are not subobjects.

[I] Numeric shader identifiers are host-implementation data. They must be regenerated from the host pipeline. Never copy the first 32 bytes of a guest shader record into a host shader record and expect it to identify a host shader. Instead, build a guest-record → semantic-export mapping and construct a fresh host SBT.

### 4.3 SBT lifetime and failure behavior

[D] The August 2023 performance/debugging deck lists missing or incomplete SBTs as a common hang cause. Copies into the SBT must be fenced before traversal. Sharing an SBT between graphics and async compute requires the memory and shader references to stay valid for both lifetimes.

[D] Invalid shader IDs are especially dangerous because traversal jumps to the shader address without validating whether it is valid memory. The deck describes the resulting debug signature as compute threads with strange instruction pointers.

[I] On a host API, the closest visible analogue is usually device removal, a GPU fault, or an unexplained hang. When debugging translation, treat wild SBT contents as a memory-corruption class of bug, not merely a shading bug.

---

## 5. Traversal Core and Scheduler

### 5.1 Division of responsibility

[D] XDXR is conceptually split into:

- **Traversal Core**: BVH walking and high-level decisions about which DXR shader must run;
- **Scheduler**: the indirect-call machinery that saves/restores execution state and transfers control among ray-generation, intersection, any-hit, closest-hit, and miss shaders.

[D] XDXR uses BVH4 because that maps directly to the hardware's four-wide ray/AABB test format.

### 5.2 No ray repacking

[D] XDXR does not repack, sort, or reorder rays. A ray is born on one thread and all subsequent shader invocations or recursive rays associated with it remain on that thread. If one lane traces multiple rays while other lanes trace none, the other lanes remain inactive while lane zero serially finishes.

[I] This is unusually friendly to lane-accurate emulation: host wave32 RayQuery/ray-tracing pipelines also keep per-lane ray state conceptually local. However, it also means divergence directly wastes SIMD width; emulator performance analysis should not assume PC-driver-style ray reordering.

### 5.3 Divergent and hybrid/coherent traversal

[D] The default traversal algorithm is called divergent traversal and is suitable for incoherent/glossy workloads. It corresponds to `XDXRStandaloneTraverseShortStack.hlsli` for inline traversal.

[D] Hybrid/coherent traversal was introduced for coherent shadows and mirror-like reflection rays. It traverses the TLAS with scalar branching and only diverges when entering a BLAS. It is selected in DXR 1.0 by `XBOX_RAY_FLAG_COHERENT_RAYS_HINT` and in inline traversal by `XDXRStandaloneTraverseHT.hlsli`.

[D] Hybrid traversal requires uniform ray flags and a uniform TLAS pointer. It is wave32-only.

[I] The uniformity requirement is not a hint in the weak sense; violating it can produce wrong control flow. An emulator performing semantic lifting must preserve whether the title guaranteed uniformity or must conservatively use a divergent/host-general path.

### 5.4 Indirect-call state cost

[D] DXR shader transitions require saving and restoring per-thread register state. The documentation warns that this memory traffic can dominate total raytracing bandwidth, exceeding BVH, index, vertex, texture, and UAV traffic. It specifically recommends avoiding recursion and any-hit shaders where possible.

[D] Scheduler scratch can approach roughly a kilobyte per ray in adverse cases. The XFest 2022 discussion distinguishes:

- LDS traversal stack state used while walking the BVH; and
- global-memory stack/scratch used to save and restore registers across indirect shader calls.

[I] Do not model XDXR traversal cost as merely the cost of hardware ray tests. In DXR 1.0 mode, memory traffic for shader transitions is a first-order cost. This also means translating XDXR DXR 1.0 directly to host DXR may have very different performance even when visual output is correct.

---

## 6. `DispatchRays`, scratch, batching, and async compute

### 6.1 Driver-managed scratch in ordinary `DispatchRays`

[D] Ordinary `DispatchRays` does not necessarily execute the requested ray grid as one monolithic GPU dispatch. XDXR internally splits work into multiple smaller dispatches so a finite scratch buffer can be reused. Fences prevent later batches from overwriting scratch still used by earlier waves.

[D] Available scratch size controls the number of concurrent batches/lanes and therefore performance.

### 6.2 `DispatchRaysX`

[D] `DispatchRaysX` accepts `D3D12XBOX_DISPATCH_RAYS_DESC`, containing:

- the standard `D3D12_DISPATCH_RAYS_DESC` as `DispatchArgs`;
- an optional scratch GPU virtual address range;
- an `ExtraOptions` stream field documented as unused in the August GDK reference.

[D] Supplying scratch through `DispatchRaysX` is required for DXR-style raytracing on async compute. The title then owns synchronization and lifetime of that memory.

[D] Inline standalone traversal does not use scheduler scratch and can run on async compute like normal compute work.

### 6.3 Scratch sizing query

[D] `ID3D12StateObjectProperties::GetInformationX` can return `D3D12XBOX_RAYTRACING_INFORMATION`. Relevant base fields are:

- `SftStackSize` — state/function/transform stack bytes;
- `ScratchSize` — compiler-added scratch bytes per lane;
- `LastRaysPerDispatch` and `LastNumDispatches` — facts about the most recent internal dispatch batching.

[D] The reference says XDXR internally runs wave32 for DXR scheduling. To size one wave, multiply `ScratchSize` by 32 and round up to a 1 KiB block. Scratch allocation is in 1 KiB blocks.

[I] A safe total estimate is therefore conceptually `ceil(ScratchSize * 32 / 1024) * 1024 * concurrentWaves`, but the exact concurrency policy and whether `SftStackSize` must be added in all configurations are not fully documented. Use `GetInformationX` values observed from the real title/GDK rather than inventing constants.

### 6.4 Device-level backing memory

[D] The XDXR driver allocates backing memory for DXR 1.0-style traversal at device creation. As of June 2022 documentation this is 12 MiB on Series S and 32 MiB on Series X. Titles using only inline raytracing can disable it by setting the device-creation DXR stack pointer to `D3D12_GPU_VIRTUAL_ADDRESS_UNKNOWN` and size override to zero.

[D] XFest 2022 states the original default was 32 MiB on both consoles and that Series S later received a smaller allocation. Use the newer per-console figures for Series-era analysis.

[I] For emulation this allocation is semantic evidence about whether a title expects DXR 1.0 scheduling. If disabled, DXR-style `TraceRay` should not silently work; flag later use as a correctness error.

---

## 7. Sample evidence relevant to the API model

[S] `DXRTriangle` is a minimal DXR 1.0-style pipeline sample: global root signature, raytracing library, state object, SBT, acceleration structures, and `DispatchRays`.

[S] `DXRSimpleLighting` contains both conventional DXR and inline variants, useful for comparing structure and shader organization.

[S] `DXRProceduralGeo` demonstrates inline traversal and procedural primitive handling; it includes `XDXRStandaloneTraverseHT.hlsli` for coherent traversal.

[S] `DXRContent` uses inline traversal in compute for content/performance experiments, including iteration-count heatmaps and shadows.

[S] `OfflineRT` demonstrates runtime DXIL RTPSOs, offline collections, fully serialized RTPSOs, offline BVH builds, canonical BVH input, and BVH serialization/deserialization.

These samples prove API shape and intended usage. They are not evidence that their exact binary layout or shaders can be reused outside the matching GDK/runtime.

---

## 8. Emulator architectural implications

[I] A robust emulator should model these as distinct objects:

1. **Guest RTPSO semantic object**: export names, hit groups, shader config, pipeline config, global/local root signatures, associations, Xbox options, serialized/provenance state.
2. **Guest shader identifier map**: guest identifier bytes or identifier object → semantic export/hit group.
3. **Guest SBT image**: guest memory ranges, record strides, record payloads, lifetime/fencing dependencies.
4. **Host RT pipeline**: regenerated from semantic information using host DXR/Vulkan constructs.
5. **Host SBT**: freshly generated host handles plus translated guest record payloads.
6. **Scheduler scratch model**: guest-visible allocation/lifetime/fencing even if the host does not need the same implementation.

[I] If the original DXIL or metadata is unavailable in the title image, full host RTPSO reconstruction may be impossible from final RDNA microcode alone. In that case the choices are imperfect: pattern-match/lift known generated code, reconstruct semantics from runtime API calls and data flow, or fall back to software traversal plus conventionally translated compute logic.

[I] Do not reproduce XDXR's scheduler literally on the host. Reproduce its observable semantics: shader invocation order where observable, hit/miss results, payload behavior, recursion limits, memory lifetime rules, and wave/uniformity constraints.

---

## 9. Unresolved gaps

- **[G]** Exact stable binary layout and calling convention of scheduler-linked RTPSOs; intentionally version-sensitive.
- **[G]** Exact meaning and serialization format of all shader identifiers.
- **[G]** Exact relationship among `SftStackSize`, backend `ScratchSize`, payload/attribute size, recursion, and final allocation in every GDK version.
- **[G]** Whether all 2026 GDK scheduler details still match the 2020-2024 documentation.
- **[G]** Precise semantics of `D3D12XBOX_RAYTRACING_OPTIONS` traversal overrides; documented as internal/debug use.
- **[G]** How titles in the wild most often encode provenance needed to reconstruct offline serialized RTPSOs.

---

## 10. Primary evidence anchors

- `...\features\graphics\newfeatures\raytracing\rt-standalone.md` — inline replacement for `RayQuery`, backing-memory note.
- `...\features\graphics\newfeatures\raytracing\rt-xdxrbestpractices.md` — occupancy, RTPSO and traversal advice.
- `...\gc\reference\graphics\d3d12_xs\enums\d3d12_root_signature_flags_xs.md` — raytracing/memory-ABI root-signature flags.
- `...\gc\reference\graphics\d3d12_xs\enums\d3d12_ray_flags.md` — coherent-ray flag value.
- `...\gc\reference\graphics\d3d12\structs\d3d12_dispatch_rays_desc_public.md` and `...\d3d12_xs\structs\d3d12xbox_dispatch_rays_desc.md` — dispatch and SBT fields.
- `...\d3d12_xs\interfaces\ID3D12GraphicsCommandList6\methods\id3d12graphicscommandlist6_dispatchraysx.md` — scratch override and sizing notes.
- `...\d3d12_xs\interfaces\ID3D12StateObjectProperties\methods\id3d12stateobjectproperties_getinformationx.md` plus `d3d12xbox_raytracing_information*.md` — post-link RTPSO information.
- `...\d3d12_xs\interfaces\ID3D12Device8\methods\id3d12device8_serializestateobjectx.md` and `deserializestateobjectx.md` — offline RTPSO serialization model.
- DevDays 2024 `G07.EN_Xbox_Raytracing_Performance.XboxDevDays2024.pptx`, slides 36-41 and 47-50 — RTPSO/PIX/occupancy evidence.
- Aug 2023 `2023.08 - XboxRaytracing_UpdatesAndPerformanceAdvice.pptx`, slides 27-33 — hang and performance pitfalls.
- `2026.10-GDKX-SamplesOnly\GDKSamples\Graphics\OfflineRT\readme.md` — RTPSO and BVH offline pipeline modes.
