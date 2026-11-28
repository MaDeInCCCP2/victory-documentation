# Host RT translation strategies (Xbox Series X|S → PC host)

**Scope.** How an emulator can translate Xbox Series X|S raytracing onto host GPU RT APIs (DXR on D3D12, Vulkan ray tracing, OptiX-class backends). Because the corpus contains **no host-API mapping guidance**, this document is predominantly engineering inference built on the documented Xbox facts in the sibling files. Host-API statements are general graphics-programming knowledge, not Xbox-corpus facts.

Confidence tags: **[D]** documented Xbox fact, **[S]** sample evidence, **[I]** inference/design recommendation, **[G]** unresolved gap.

---

## 1. The fundamental problem

[D] Xbox traversal is built on:

- fixed RDNA2 hardware interpreting a semi-documented BVH node format in guest memory;
- shader ISA instructions (`image_bvh_intersect_ray`/`image_bvh64_intersect_ray`) embedded in title shaders (inline mode) or in driver scheduler code (DXR 1.0 mode);
- driver-internal TLAS instance/procedural node formats that are not publicly specified;
- GDK-version-locked layouts.

[I] Host RT acceleration structures in DXR/Vulkan/OptiX are **opaque, driver-owned, and non-portable**. There is no host API that accepts an Xbox-format BVH, and no way to make host hardware interpret guest node memory. Therefore byte-level reuse of Xbox BVHs is impossible as a performance path; the only uses for parsed guest BVHs are debugging, validation, and software-fallback traversal.

---

## 2. The three viable architectural strategies

### Strategy A — semantic rebuild from original inputs (preferred)

[I] Intercept acceleration-structure build calls at the API level and build **host-native** acceleration structures from the original geometry descriptions:

1. Capture `D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_DESC` inputs (geometry descs, vertex/index buffer GPUVAs, formats, strides, counts, transforms, flags) and instance-desc arrays for TLAS builds.
2. Translate geometry topology as-is: triangle geometry maps directly; procedural AABB geometry maps to host AABB geometry.
3. Reproduce build mode (build/update) and flags (`ALLOW_UPDATE`, `PREFER_FAST_TRACE/BUILD`, compaction) with host equivalents.
4. Maintain a mapping layer for identity: Xbox geometry index ≤ 24 bits is embedded in leaf metadata, while host APIs expose `GeometryIndex()` per geometry desc — semantics align well if geometry ordering is preserved.
5. Apply the same refit-versus-rebuild policy the title uses; host builders share the same quality-degradation caveats.

Advantages: native host RT-core performance; version-independent; works with host DXR `RayQuery`/VK `rayQuery`.

Costs/risks: requires complete, correctly synchronized guest memory for all referenced inputs at build time; loses Xbox-specific BVH tuning (FP16/FP32 box choice, quadding, splitting, instance splitting) — usually acceptable because those are performance/memory optimizations, not correctness semantics.

### Strategy B — parse/convert guest BVHs into host structures

[I] Decode the Xbox BVH (per `BVH_HARDWARE_FORMAT.md`) and rebuild a host acceleration structure using the decoded triangles/boxes as geometry input.

- Feasible for pure-triangle BLAS content given current knowledge.
- Blocked for TLAS/procedural/multibox content by undocumented instance-node, procedural-node, and header formats **[G]**.
- Doubly indirect: decode then rebuild; strictly worse fidelity-to-input than Strategy A while being more work.
- Only sensible where original build inputs are unrecoverable (e.g. canonical-BVH-only custom hierarchies or assets baked without visible build calls).

### Strategy C — software emulation of Xbox traversal

[I] Implement the documented `image_bvh_intersect_ray` semantics in host compute code and reproduce the traversal loop (as the BVHIntrinsic sample itself does for reference). This is the only bit-approximate fallback:

- decode node pointers/boxes/triangles per the hardware doc;
- reproduce sorted/unsorted box returns, box-growing ULP inflation, watertight-ish edge behavior (approximately), triangle remap modes;
- implement the XDXR software layer (instances, procedural, multibox) on top — currently blocked by format gaps.

Use cases: validation golden model, last-resort compatibility for pathological titles, bring-up before host-RT plumbing exists. Never a shipping performance path.

### Decision matrix

| Concern | A: semantic rebuild | B: convert guest BVH | C: software traversal |
|---|---|---|---|
| Performance | native RT cores | native RT cores | very slow |
| Format knowledge needed | low | high | highest |
| TLAS/procedural support | yes | blocked by gaps | blocked by gaps |
| Exact Xbox edge behavior | approximate | approximate | closest |
| Memory-input dependence | build inputs | final BVH bytes | final BVH bytes |
| Version robustness | high | low | low |

---

## 3. Translating the two execution architectures

Xbox titles use either or both of two architectures; the translation differs fundamentally.

### 3.1 DXR 1.0-style pipeline titles (scheduler-based)

[D] These use RTPSOs, shader binding tables, `DispatchRays`, raygen/miss/closest-hit/any-hit/intersection shaders, and the driver scheduler/traversal core.

[I] Translation pipeline:

1. **Recover or reconstruct the semantic RTPSO** — export names, hit groups, shader associations, payload/attribute sizes, recursion depth. Sources: original DXIL libraries embedded in title data (many titles ship them or they are recoverable from XVC/metadata), runtime `CreateStateObject` interception with full subobject graph, or offline-serialized metadata where present.
2. **Translate shader bodies** with the existing Xbox-shader→host pipeline, treating RT shader stages like other stages plus stage-specific system values (`RayTCurrent`, barycentrics, instance/primitive/geometry indices, object-to-world transforms).
3. **Regenerate the host RTPSO** in host DXR (closest match) or Vulkan RT pipeline form. Callable shaders never appear.
4. **Rebuild the SBT**: never copy guest shader identifiers. Build a guest-record→export mapping and emit fresh host records preserving the guest record payload bytes verbatim after the host handle.
5. **Emulate Xbox-only intrinsics** in shader translation:
   - `XDXR_RayTCurrent/TMin` → host equivalents (`RayTCurrent()` exists in DXR; TMin may need payload/global tracking);
   - hit/pending/committed triangle vertex positions → no host equivalent; options: (a) recompute from geometry buffers using primitive/geometry indices — needs vertex/index buffer binding scheme; (b) store positions in payload via closest-hit — changes payload contract; (c) side-channel structured buffers indexed by instance/primitive;
   - BLAS leaf/instance node pointers → no host equivalent; replace with stable emulator-generated IDs via side tables;
   - `XDXR_SetShortCircuitIntersectNodes` → no host equivalent; requires custom traversal or accept-as-gap.

[G] The scheduler's exact shader-invocation ordering for divergent multi-hit scenarios is not observable-relevant for well-written titles, but titles with side effects in any-hit shaders (e.g. accumulation) may depend on ordering/continuation semantics. DXR's any-hit ordering is unspecified on both platforms, so this is usually safe — flag exceptions.

[I] Scratch memory: host DXR/Vulkan RT pipelines manage their own traversal internally. The Xbox scheduler scratch model (per-lane bytes, wave32 rounding, rolling batches) need not be reproduced — but `DispatchRaysX` scratch arguments must still be validated for guest-memory consistency because titles may read/write them indirectly or rely on sizing behavior for occupancy tuning. `GetInformationX` queries should return plausible synthetic values or intercepted real ones, since shader behavior can theoretically branch on them (rare).

### 3.2 Inline/standalone traversal titles

[D] These compile traversal into compute/pixel shaders via `XboxRayQuery` headers; the shader binary contains `image_bvh_intersect_ray` instructions directly.

[I] Two sub-strategies:

**AOT semantic lifting (preferred).** Detect the inlined-header code pattern in shader DXIL/binaries and replace the traversal machinery wholesale with host `RayQuery`/`rayQueryEXT`. The detection problem is significant: the headers are missing locally, so no exact fingerprint database exists **[G]**. Practical alternative: perform translation at the HLSL/IL level when building custom tooling, or implement a generic pattern match on the characteristic loop + groupshared stack + bvh-intrinsic instructions.

**Generic instruction translation (fallback).** Translate `image_bvh_intersect_ray` into a software-emulation subroutine implementing Strategy C semantics. The surrounding control flow (stack management in groupshared, ballot-driven traversal) translates mechanically. Performance will be poor but correctness-approximate. Requires solving the instance/procedural node gaps for real content.

[I] For inline titles using only triangle geometry and no XDXR extensions, host `RayQuery` semantics align closely. The divergent-vs-hybrid distinction is a performance detail on host; use one host implementation unless profiling justifies two.

---

## 4. Memory-system interaction (the decisive constraint)

[I] All RT translation strategies share one dominant hazard: **guest memory completeness and timeliness**. RT data structures are interdependent pointer graphs:

- TLAS references instance-desc memory and BLAS GPUVAs;
- BLAS references vertex/index buffers whose contents define both build and rehydration;
- SBT records reference shader-identifier-derived addresses and payload buffer pointers;
- build scratch must be coherent at fence points;
- dehydration rehydration reads vertex/index data at **command-list recording time** on CPU.

[I] Required emulator mechanisms:

1. **Dependency-aware prefetching**: when a TLAS build/traversal is observed, synchronously resolve the entire transitive closure — instance descs, BLAS bytes or their build inputs, vertex/index buffers, SBT, shader bindings.
2. **Versioned memory tracking**: if vertex buffers are updated between build and rehydration, the rehydrated result must reflect the correct version. Track write-after-read hazards on geometry inputs.
3. **Lifetime pinning**: guest acceleration structures must pin their inputs for the emulated GPU-visible lifetime, mirroring console semantics where titles manage this manually — the emulator must not reclaim/repurpose pages early.
4. **Zero-page detection**: a BVH whose interior contains implausible zero nodes is evidence of reconstruction lag; treat as a debug assertion, not valid input.

Unified-memory GPUVA mapping simplifies address interpretation but solves none of the lifetime/visibility problems.

---

## 5. Host-API-specific notes

### 5.1 D3D12 DXR on host

[I] Closest semantic match: same object model (state objects, SBT, geometry descs, instance descs, build modes), `RayQuery` available for inline. Differences to handle:

- host shader identifiers are host-generated; SBT rebuilt;
- host requires `D3D12_RAYTRACING_PIPELINE_CONFIG` max recursion ≥ title value; Xbox unsupported-pipeline-flags ignored;
- Xbox memory-based root-signature ABI is console-internal — irrelevant after recompiling shaders for host, but root *semantic* mapping must be preserved;
- host DXR has no equivalent of coherent-ray hint or XDXR extension queries.

### 5.2 Vulkan ray tracing

[I] Viable alternative: `VK_KHR_acceleration_structure` + `VK_KHR_ray_tracing_pipeline` (or `rayQueryEXT` for inline-only). Notes:

- geometry/instance model maps cleanly; transform matrix layout is row-major 3x4 like DXR;
- SBT concepts exist with different alignment rules (queried per implementation);
- `rayQueryEXT` in compute is mature and matches inline usage well;
- wave/subgroup control: `VK_KHR_shader_subgroup_uniform_control_flow` or careful barrier placement needed for uniformity assumptions; hybrid-mode uniformity must map to wave32-equivalent subgroup sizing (32 on NVIDIA).

### 5.3 Wave-size translation (critical)

[D] Xbox regular standalone traversal supports wave32/wave64 with strict threadgroup==wave rules; hybrid is wave32-only; the DXR scheduler is internally wave32.

[I] On NVIDIA, force/assume 32-wide subgroups. Hazards when translating wave64 Xbox shaders (per existing KB):

- 64-bit ballot/exec masks — split into host 32-bit halves with correct ordering;
- wave reductions across 64 lanes — emulate with two-step reductions;
- LDS indexing strided by 64 — recompute strides for 32 or preserve virtual indexing;
- divergent re-convergence points differ; never rely on host reconvergence matching RDNA wave64 behavior;
- threadgroup size 64 with wave32 subgroups means *two* subgroups per group: groupshared/barrier semantics still hold group-wide, but ballot/quad/wave ops are per-32 — audit every wave intrinsic.

### 5.4 OptiX / CUDA-class backends

[G] No corpus evidence. [I] Generally a poor fit: interop overhead, separate pipeline model, no benefit over host-native DXR/Vulkan for a D3D12-centric emulator. Not recommended except as research.

---

## 6. Numerical and behavioral fidelity risks

[I] Items requiring targeted differential testing because host behavior will differ:

1. **Watertightness**: Xbox documents watertight single-precision tests. Host implementations are also watertight in general, but edge-tie specifics (which of two adjacent triangles is reported, double-hit suppression) can differ. Titles using `FORCE_OPAQUE`/non-culled geometry usually insensitive; titles with edge-dependent alpha test logic sensitive.
2. **FP16 box inflation**: Xbox-specific memory optimization; host rebuilds use exact FP32-ish bounds — slightly *fewer* false-positive box tests, harmless semantically.
3. **Box-growing ULP amount**: descriptor-controlled on Xbox; no host equivalent. This is effectively a conservative-bounds dilation; absence on host is again conservative-safe (fewer false positives, never misses real hits — assuming geometry-exact leaf tests).
4. **Sorted traversal order**: affects any-hit shader invocation order only; unspecified ordering means compliant titles cannot depend on it, but real titles sometimes do.
5. **NaN/Inf lane deactivation**: Xbox uses NaN/Inf ray inputs as free-lane encoding internally; titles shouldn't rely on NaN behavior, but if guest shaders pass NaNs, host behavior is undefined-different.
6. **Tie distances / closest-hit selection**: implementation-defined everywhere.
7. **Degenerate triangles**: filtering behavior differs across drivers.

---

## 7. Recommended implementation roadmap

1. **Phase 0 — memory correctness**: dependency closure resolution for RT object graphs before any RT rendering; zero-page detection on BVH input.
2. **Phase 1 — semantic capture**: intercept all build/copy/rehydrate/dispatch calls; log and store full semantic descriptors; implement host BLAS/TLAS rebuild for triangle geometry only.
3. **Phase 2 — inline lifting**: implement `XboxRayQuery`→host-RayQuery translation for triangle-only compute passes (covers shadows/AO — the most common inline use).
4. **Phase 3 — DXR pipelines**: host RTPSO regeneration + SBT rebuild + basic intrinsic emulation.
5. **Phase 4 — procedural/instance-split/rehydration edge cases**, XDXR extension approximations.
6. **Continuous — differential validation harness** (below).

---

## 8. Differential validation harness

[I] Build a test matrix independent of any specific title:

- synthetic scenes: single triangle, shared-edge pairs (watertightness), coplanar overlap, deep hierarchies, long/thin off-axis triangles;
- every build mode: runtime-equivalent build, update/refit sequences, compaction;
- TLAS: identity/rotated/scaled/mirrored instances, instance masks, instance contribution to hit group index;
- ray flags: opaque/non-opaque, cull variants, accept-first-hit;
- inline AHS/IS patterns vs shader-table AHS/IS;
- TMin/TMax edge values; rays originating inside boxes (zero-distance sorting);
- lane-masking patterns: partially active waves, divergent rays per lane.

Compare hit/miss status, primitive/geometry/instance IDs, hit distance (within fp tolerance), barycentrics (post-remap), and ordering-insensitive aggregate statistics. Capture reference results on real hardware via PIX or documented sample harnesses where possible; otherwise use the corpus-documented semantics as golden.

---

## 9. Unresolved gaps blocking full translation

1. **[G]** Missing standalone traversal headers — needed for exact inline lifting fingerprints and node decoding.
2. **[G]** Instance-node/procedural-node/multibox byte formats.
3. **[G]** Scheduler-linked shader binary internals — needed only if DXIL recovery fails.
4. **[G]** `XDXR_SetShortCircuitIntersectNodes` semantics beyond the summary description.
5. **[G]** Whether titles in the target compatibility set use canonical-BVH custom hierarchies (needs per-title reconnaissance).
6. **[G]** Exact apex-point-map format for k-DOP instance culling (performance-only on host; can be dropped).

---

## 10. Primary evidence anchors

- Sibling docs in this directory — all Xbox-side facts.
- `...\features\graphics\newfeatures\raytracing\rt-xdxr.md` — scheduler/traversal split, extension list.
- `...\features\graphics\newfeatures\raytracing\rt-hardware-design.md` — instruction semantics for Strategy C.
