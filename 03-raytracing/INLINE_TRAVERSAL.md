# Inline and standalone traversal (`XboxRayQuery`)

**Scope.** Xbox standalone traversal architecture, wave/threadgroup rules, header variants/versioning, semantic differences from DXR 1.1 `RayQuery`, and emulator implications.

Confidence tags: **[D]** documented fact, **[S]** sample evidence, **[I]** inference/design interpretation, **[G]** unresolved gap.

---

## 1. Core model

[D] XDXR does not implement ordinary DXR 1.1 `RayQuery`. Instead, the GDK supplies source headers implementing an API-compatible-in-spirit object named `XboxRayQuery`. These headers share traversal logic with DXR 1.0 XDXR but are compiled directly into the title's shader.

[D] The implementation can run in shader stages that support user-allocated LDS/groupshared memory, notably compute and pixel. Compute is the practical/preferred path; PIX ray-path support is limited or unavailable for draw-based inline traversal.

[D] Inline traversal does not use the DXR scheduler and does not need scheduler scratch. It can therefore run on async compute as an ordinary compute workload, unlike DXR-style `DispatchRays`, which needs scratch management through the driver or `DispatchRaysX`.

[D] Inline traversal is often faster than DXR 1.0 when little or no indirect shader dispatch is required. The 2024 deck reports real-title gains of 20%+ in suitable workloads; XFest 2022 reports lower VGPR requirements on the order of roughly ten VGPRs in its examples, while the KB-level summary notes examples around twenty fewer VGPRs. Treat exact numbers as content/GDK dependent, not constants.

[I] Architecturally, inline traversal is the closest Xbox feature to host DXR 1.1 `RayQuery` or Vulkan `rayQueryEXT`. Semantic lifting is preferable to instruction-level emulation of the entire hand-written traversal loop.

---

## 2. Header inventory and local absence

The documented GDK install location is `GDK_Install_Path\GDK_Version\GXDK\gameKit\Include\Scarlett`.

Documented variants:

| Header | Intended traversal |
|---|---|
| `XDXRStandaloneTraverseShortStack.hlsli` | Default divergent traversal; recommended for divergent AO/glossy rays |
| `XDXRStandaloneTraverseHT.hlsli` | Hybrid/coherent traversal for shadow/mirror-like coherent rays |
| `XDXRStandaloneTraverseShortStackNoMultibox.hlsli` | Divergent traversal without support for offline multibox BVHs; potentially slightly faster for runtime-only BVHs |
| `XDXRStandaloneTraverseLongStack.hlsli` | Maximum stack of 32 nodes; can be faster on some content but can miss hits |

**Explicit local gap.** These files were searched by name in the local corpus and are absent:

- `XDXRStandaloneTraverseShortStack.hlsli`
- `XDXRStandaloneTraverseHT.hlsli`
- `XDXRStandaloneTraverseShortStackNoMultibox.hlsli`
- `XDXRStandaloneTraverseLongStack.hlsli`
- any other `*StandaloneTraverse*` or `XboxRayQuery*` header/source

[G] Consequently, all statements about their internal implementation are indirect. The exact LDS layout, stack discipline, node decoding, wave intrinsics, iterator state, and version-specific format dependencies cannot be verified locally.

---

## 3. Versioning contract

[D] Headers are source code, but the title developer must ensure that the header version is compatible with the GDK used to build the BVHs. Microsoft explicitly reserves the right to change BVH format in GDK updates. Modified headers must be merged with newer GDK header versions.

[D] Offline BVHs are likewise valid only for the GDK version for which they were built. The August 2023 deck calls offline BVHs built by a server with the wrong GDK a common hang/correctness scenario.

[I] Emulator translation must version-tag every BVH and every inline-traversal shader by GDK/header generation where possible. A host acceleration structure generated semantically from source geometry is insulated from this problem; a byte-level decoder is not.

---

## 4. Wave-size and threadgroup rules

These rules are critical and repeatedly documented.

[D] Regular standalone traversal supports wave32 or wave64, but wave64 requires:

```text
#define XDXR_TRAVERSAL_WAVE_SIZE 64
```

before including the traversal header.

[D] Traversal is wave32 by default.

[D] Coherent/hybrid traversal (`XDXRStandaloneTraverseHT.hlsli`) supports **only wave32**.

[D] Threadgroup size must equal wave size. The August 2023 deck identifies incorrect `numthreads()` as a common hang scenario and notes that the compiler could not yet issue a warning.

[S] DXRContent explicitly defines `__XBOX_ENABLE_WAVE32` as 1, includes `XDXRStandaloneTraverseShortStack.hlsli`, and uses `THREAD_GROUP_X=8`, `THREAD_GROUP_Y=4`, so one threadgroup is 32 lanes.

[S] DXRSimpleLighting also uses an 8x4 inline compute threadgroup. BVHIntrinsic similarly selects 8x4 when `__XBOX_ENABLE_WAVE32` is active, versus 8x8 otherwise.

[I] For NVIDIA host translation, target wave32 semantics. This is not merely a performance preference: hybrid traversal is architecturally wave32-only, and DXR scheduler scratch documentation says XDXR runs wave32 internally. NVIDIA subgroups are also naturally 32-wide, making this the least bad mapping.

[I] If an Xbox shader was compiled as wave64 for regular standalone traversal, do not assume each half-wave is independent. Cross-lane operations, groupshared stack indexing, ballot masks, and sync behavior must be audited. Prefer forcing/recompiling/lifting to wave32 where the shader translation pipeline permits it.

---

## 5. `XboxRayQuery` API differences from DXR 1.1

[D] Naming aside, much of the object API mirrors DXR 1.1, but there are important differences.

### 5.1 Template flags and HLSL version

[D] Template flags such as `XboxRayQuery<RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES>` require HLSL 2021 and the March 2024 GDK or later.

[D] Before that, callers either:

- place constant literal ray flags in the `TraceRayInline` call;
- use specialized entry points such as `TraceRayInlineNoAHS`, `TraceRayInlineNoIS`, or `TraceRayInlineNoAHSNoIS`;
- or set documented `disableAHS`/`disableIS` members before the first `Proceed()`.

[D] Compile-time literal flags are recommended because they enable better code generation.

### 5.2 Global state and object lifetime

[D] `XboxRayQuery` maintains global state. All use of one object — including final hit queries — must finish before creating or using a second object.

[S] DXRContent reuses the same object sequentially: complete primary-ray use, then start and complete a shadow-ray use. That is compatible; concurrently interleaving two independent query objects is not.

[I] In host lifting, model this as a mutable singleton traversal state per thread, not as independent immutable RayQuery objects. Incorrect object-lifetime analysis can reorder state writes and change behavior.

### 5.3 Skip flags

[D] General `RAY_FLAG_SKIP_TRIANGLES` and `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` are unsupported. The narrow HLSL 2021 template form for skipping procedural primitives is supported only as a compile-time/template mechanism equivalent to disabling IS handling.

[D] The suggested way to omit scene classes is separate TLAS construction, often inexpensive through batched builds.

### 5.4 Hybrid traversal candidate filtering

[D] `XDXRStandaloneTraverseHT.hlsli` requires user hit-candidate logic to validate `CandidateType()` before applying any-hit/intersection handling, even when the BVH is believed to contain only one primitive type. Otherwise lanes without valid candidates can remain active in the `Proceed()` loop and produce artifacts.

[D] Hybrid traversal also requires ray flags and TLAS pointer to be uniform.

### 5.5 Iteration instrumentation

[D] `CurrentNumIterations()` reports traversal iterations. Merely referencing it adds cost, even behind a runtime branch; Microsoft recommends compile-time `#ifdef` gating.

[D] `SetMaxNumIterations(uint)` can early-out traversal if `XDXR_ENABLE_ITERATION_LIMIT` is defined before header inclusion. The observed count can exceed the cap because some traversal stages cannot be exited cheaply. Results then contain the latest committed hit or no hit.

[D] PIX ray logging for inline traversal requires `XDXR_ENABLE_INLINE_RAYLOG 1` before inclusion and has a performance cost. March 2023 or newer headers are required.

---

## 6. InlineAHS and InlineIS

[D] Standard DXR 1.1-style inline traversal exits the traversal loop whenever user any-hit or intersection logic must run, then re-enters afterward. XDXR provides InlineAHS/InlineIS mechanisms that inject that logic inside the traversal loop.

[D] Benefits include simpler control flow, fewer instructions/VGPRs, and better occupancy. DevDays 2024 reports 15-20% improvement in any-hit-heavy scenes.

### HLSL 2021 form

[D] Since March 2024, the preferred implementation is template based:

- derive a struct from `InlineAHSBaseLambda`, `InlineISBaseLambda`, or `InlineAHSAndISBaseLambda`;
- implement `InlineAHS(inout XboxRayQueryProxy)` and/or `InlineIS(inout XboxRayQueryProxy)`;
- pass the lambda type as an `XboxRayQuery` template parameter;
- call `Proceed()` once rather than looping, because the hit handling is inlined;
- pass a stateful lambda instance to `Proceed()` if the lambda carries state.

[D] `XboxRayQueryProxy` exposes query/commit/abort functionality similar to the normal query object, but `CandidateType()` is not exposed in the same way. Triangle logic belongs in `InlineAHS`; procedural logic belongs in `InlineIS`.

### Deprecated HLSL 2018 form

[D] Older code used `XDXR_USE_INLINE_AHS_FUNCTION` and/or `XDXR_USE_INLINE_IS_FUNCTION` defines plus global functions. If both AHS and IS existed, both had to use the inline mechanism.

[I] For host translation, InlineAHS/IS is algorithmically significant: there may be no visible `while (Proceed())` candidate loop in source. Pattern matching only for that loop will miss inlined hit handling. Look for lambda types and template parameters in HLSL 2021-era shaders or for the older preprocessor symbols in earlier shaders.

---

## 7. Algorithmic implications

### 7.1 Stack and LDS

[D] XFest 2022 states traversal uses about 2 KiB of LDS/groupshared memory per wave32 in the discussed implementation, capping occupancy around 16 wave32s even though the hardware can theoretically reach higher occupancy. It also says reducing VGPRs below roughly 64 has little value for that reason.

[S] BVHIntrinsic uses 28 DWORDs per thread as a hand-tuned stack depth for a specific model and observes that LDS usage limits occupancy. This is sample-specific, not the XDXR header layout.

[G] Exact standalone-header stack depth and LDS layout are unknown because the headers are absent.

### 7.2 Divergent versus coherent control flow

[D] Divergent traversal is general and appropriate for incoherent rays. Hybrid/coherent traversal scalar-branches through TLAS and diverges at BLAS entry. Its uniform-input requirement follows from that design.

[I] Host `RayQuery` implementations do not expose the same algorithmic guarantee. If exact performance rather than exact instruction behavior matters, separate host shaders for coherent and divergent workloads may still be useful, but do not claim bit-identical traversal order.

### 7.3 No scheduler scratch but larger shader scope

[D] Inline traversal avoids the scheduler's save/restore overhead and global scratch. The compiler can see the full shader plus traversal code and delete unused paths, for example procedural handling when disabled.

[D] The tradeoff is shader complexity. XFest 2022 notes that substantial material variation or thousands of closest-hit material paths do not map well to a single inline shader.

[I] For translation, inline RT passes should often become host compute shaders using native inline ray queries. DXR-style multi-material shader tables should not be forced into this shape if the original Xbox pass was actually DXR 1.0; identify which architecture the title uses first.

---

## 8. Translation strategies for an emulator

### Preferred: semantic lifting to host inline RT

[I] Replace `XboxRayQuery` operations with host equivalents:

- DXR 1.1 `RayQuery` for host D3D12;
- Vulkan `GL_EXT_ray_query` for Vulkan;
- custom compute traversal only as fallback.

Preserve explicitly:

- ray flags and their Xbox-specific filtering semantics;
- instance mask;
- TMin/TMax;
- commit/abort/ignore behavior;
- triangle versus procedural candidate separation;
- committed primitive/geometry/instance IDs and transforms;
- uniform assumptions for hybrid mode;
- global singleton state ordering;
- wave32 threadgroup shape.

### Fallback: software traversal over reconstructed Xbox BVHs

[I] If host inline RT cannot be used, implement a custom compute traversal against decoded guest BVH memory. This preserves more Xbox behavior but is expected to be slow and fragile. It requires solving the BVH header, instance, procedural, multibox, and version-format gaps listed in `BVH_HARDWARE_FORMAT.md`.

### What not to do

- **[I]** Do not treat missing headers as permission to invent a byte-compatible implementation and label it documented. Mark it experimental.
- **[I]** Do not execute the RDNA `image_bvh_intersect_ray` microcode literally on NVIDIA. Either lift the operation semantically or emulate it in software.
- **[I]** Do not translate wave64 standalone code to host wave64 merely because RDNA wave64 exists. Host subgroup widths and masks differ; use wave32 unless a full wave64 emulation proof exists.

---

## 9. Validation checklist

For each inline shader/pass, record:

1. header variant inferred from strings/imports/compile artifacts;
2. GDK/header generation and BVH build generation;
3. wave32 versus wave64 compile mode;
4. threadgroup dimensions;
5. whether HT/coherent mode is active;
6. whether AHS/IS are normal-loop or inline-lambda handling;
7. use of iteration limits/raylog;
8. supported primitive types and whether procedural handling is compiled in;
9. object reuse pattern and exact completion points;
10. expected hit information consumed afterward.

Differential tests should cover miss, opaque hit, alpha-rejected hit, procedural hit, closest ordering, TMax clipping, nonuniform rays, divergent rays, and lane masks/ballots.

---

## 10. Sample evidence map

- **[S]** `DXRContent\InlineRT.hlsli` — wave32 define, short-stack header include, 8x4 compute group, sequential reuse of one query object, iteration/time heatmaps.
- **[S]** `DXRSimpleLighting\RaytracingInline.hlsl` — compact standalone traversal usage in a conventional compute pass.
- **[S]** `DXRProceduralGeo\InlineRaytracing.hlsl` — coherent `HT` header use with procedural geometry.
- **[S]** `BVHIntrinsic` — manual hardware-intrinsic traversal, useful as an approximate lower-level reference but not the XDXR standalone header itself.
- **[S]** `OfflineRT` — proves offline-built BVHs are intended to coexist with runtime/inline usage; not a source of standalone header internals.

---

## 11. Unresolved gaps

1. **[G]** Actual local header source is missing; this is the largest blocker to byte-accurate inline traversal analysis.
2. **[G]** Exact traversal state layout and stack-overflow behavior for short/long stack variants.
3. **[G]** Exact multibox algorithm and why `NoMultibox` is incompatible with offline BVHs.
4. **[G]** Exact wave64 adaptation in regular standalone traversal.
5. **[G]** Exact node/format version coupling per GDK release.
6. **[G]** Whether later GDKs changed HLSL 2021 template behavior or raylog interfaces.

---

## 12. Primary evidence anchors

- `...\features\graphics\newfeatures\raytracing\rt-standalone.md` — variants, integration, wave rules, memory, inline AHS/IS.
- `...\features\graphics\newfeatures\raytracing\rt-xdxr.md` — scheduler contrast and hybrid traversal.
- `...\features\graphics\overviews\presentations\xfest2022\gc-graphics-xfest-2022-gr09.md` — inline benefits/drawbacks and occupancy/LDS discussion.
- DevDays 2024 `G10.EN_Xbox_Raytracing_Update.XboxDevDays2024.pptx`, slides 5-15 — templated flags and InlineAHS/IS.
- Aug 2023 `2023.08 - XboxRaytracing_UpdatesAndPerformanceAdvice.pptx`, slide 29 — wave/threadgroup and GDK mismatch hangs.
- `...\tools\tools-console\pix\gpu\pix-bvh-viewer.md` — inline raylog requirements and PIX limits.
