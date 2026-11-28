# Xbox Series X|S BVH build pipeline

**Scope.** Runtime and offline BVH construction, batched builds, build-tuning parameters, update/refit behavior, serialization/compression/rehydration, and the failure modes an emulator must reproduce or intercept.

Confidence tags: **[D]** documented fact, **[S]** sample evidence, **[I]** inference/design interpretation, **[G]** unresolved gap.

---

## 1. The two builders

### 1.1 Runtime builder (GPU, on-console)

[D] The runtime driver builder uses LBVH (linear BVH) construction followed by treelet reconstruction, executing on the console GPU at command-list execution time. It supports full builds and refits/updates.

### 1.2 Offline builder (CPU, PC tool time)

[D] The offline builder is Embree-based (Intel Embree library) and runs on a PC through the Scarlett PC UMD at content-build time. Key properties:

- higher quality trees, including triangle-splitting techniques for long/thin triangles;
- better quad-leaf formation, producing smaller BVHs;
- no runtime scratch requirement for the build;
- build calls execute **immediately on the CPU** when invoked — addresses passed in/out are CPU virtual addresses, not GPU addresses.

[D] Offline BVHs support BLASes, including static and updatable BLASes. Typical titles build most BLASes offline and perform runtime TLAS builds plus selective BLAS updates.

[S] OfflineRT sample measurements/documentation claim offline builds are smaller, faster to trace (roughly 5-10%+ depending on content), and need no runtime build scratch. Xfest/deck data across real game scenes: offline BLAS traversal gains of 5-30% (sometimes much more for long/thin/off-axis triangles), offline k-DOP 1-20%, automated instance splitting 1-20%.

### 1.3 Version coupling

[D] Offline BVHs are valid only for the GDK version they were built against. The August 2023 deck lists server/test-machine GDK mismatch as a hang class.

[I] An emulator must tag every BVH blob with its producing GDK version. Host-side semantic rebuilds bypass this coupling; byte-level reuse does not.

---

## 2. Batched builds

[D] XDXR provides batched build APIs (`BuildRaytracingAccelerationStructureBatchedX` and `...Batched2X`). Documentation states batched builds are **10x-25x faster than sequential** builds because the driver can overlap/saturate GPU work. Sequential builds are not merged or collapsed by the driver — there is no benefit to issuing them separately.

[D] Titles can mix BLAS and TLAS builds in one batch.

[D] Batched2 adds per-build extended parameters; see the build-params reference family (`D3D12XBOX_RAYTRACING_BUILD_PARAMETERS1/2/3`).

### 2.1 Scratch rules

[D] Scratch overlapping is a documented hang class:

- sequential builds sharing one scratch allocation require full barriers between builds;
- batched builds need unique scratch per build in the batch.

[I] For emulation, scratch aliasing analysis is a correctness issue only if reproducing hangs/artifacts matters; more importantly, incorrect synchronization in the emulator itself can reproduce these failure classes accidentally. Track scratch as a real allocation with real lifetime and fence dependencies.

---

## 3. Prebuild info and extended parameters

[D] When extended build parameters are used, `GetRaytracingAccelerationStructurePrebuildInfoX` must be called **with matching options**. Mixing ordinary prebuild info with extended-parameter builds causes wrong sizes, heap corruption, and GPU hangs.

[D] `ValidateAccelerationStructureBuildDescCrc32X` exists to validate build descriptors against expectations — useful for detecting mismatched offline/rehydration inputs.

### 3.1 PARAMETERS1 — offline quality controls

[D] Key fields:

- `QuadJoinThreshold` — offline-only pre-quad formation; reasonable values around 1-2;
- `FP16BoxInflationThreshold` — controls acceptable FP16 box inflation; values above 10 effectively force FP16 wherever representable, below 1 forces FP32/disables FP16;
- treelet controls: first level, number of levels, step size, round limiter.

[D] FP16 boxes halve box memory but inflate bounds (rounding outward), reducing traversal efficiency. This is a size/quality tradeoff knob.

### 3.2 PARAMETERS2 — splitting, tessellation, TAPU

[D] Key fields:

- `TriangleSplitFactor` (range 1.0-3.0) — offline-only primitive splitting; despite the name it can split quads. Roughly 20-30% larger BLAS at high settings, not a 3x footprint. Do not combine with pre-quadding expecting both benefits — choose size (pre-quad) or trace quality (splitting);
- `NumberOfElementsAllocated` — TAPU-related allocation control;
- offline builder thread count;
- `KDOPTesselationFactorN` — k-DOP/apex-point-map density (below);
- `DisableTLASOptimization1`.

### 3.3 PARAMETERS3 — TLAS instance splitting

[D] Automated TLAS instance splitting:

- instances can split into 4 or 16 pieces, up to 15 extra elements per original instance;
- `PREFER_FAST_TRACE`-style default allocation is roughly floor(35% of instance count), increasing TLAS memory/build cost by ~35%;
- `InstanceSplit16Fraction` (default 0.2) controls the 16-way versus 4-way budget;
- `IsolateSARatio` isolates objects with large surface-area ratios into separate branches; sign controls ordering and it should not be combined with treelet reordering.

[I] Instance splitting affects TLAS topology only, not geometry identity. An emulator rebuilding TLAS semantically can either reproduce splits (memory cost) or rely on host-builder quality; reproducing the exact topology is only needed for bit-level compatibility research, not correctness.

---

## 4. k-DOP / apex point maps

[D] k-DOP improves world-space bounds for rotated instances. Only the apex point map is retained at runtime, not the full k-DOP.

[D] Size is `144 * N^2` bytes per BLAS:

| N | Bytes |
|---:|---:|
| 1 | 144 |
| 2 | 576 |
| 4 | ~2.3 KiB |
| 8 | ~9.2 KiB |
| 15 | ~32.4 KiB |

[D] Build cost grows O(N^2); suggested starting range 2-8, maximum 15. Frequently updated BLASes are poor candidates.

[G] The exact apex-point-map memory layout and lookup math are not in the inspected docs — another obstacle to byte-level TLAS emulation.

---

## 5. Leaf quadding and pairing

[D] XDXR leaves hold up to two triangles sharing an edge; good index-buffer connectivity is essential; quads cannot span geometries.

[D] Runtime pairing is more limited than offline search. Pre-formed quads make BVHs 7-10% smaller at a small trace cost. October 2023 "late pairing/late quadding" gives ~5-7% size savings without trace cost and appears dotted in the PIX BVH viewer.

[D] Updatable offline BVHs require a 1:1 leaf/parent mapping, so no triangle splitting or late quadding for those assets.

[I] Quadding affects memory layout and leaf-level metadata, not geometric results — except for edge/tie behavior at shared edges, which can interact with watertightness and double-hit behavior. Keep this in mind when differential-testing hit counts.

---

## 6. Refit/update versus rebuild

[D] Refits after large pose/deformation deltas destroy hierarchy quality; builders should use neutral/well-separated bind poses and rebuild rather than refit when divergence is significant. XFest 2022 states titles generally fully rebuilt the TLAS every frame rather than updating it.

[D] Refit is correct for small coherent deformation; it preserves topology so it cannot fix hierarchy degradation.

[I] For host translation, refit (`D3D12_RAYTRACING_ACCELERATION_STRUCTURE_BUILD_MODE_UPDATE` equivalent) maps naturally onto host update builds. Quality degradation concerns are shared by host APIs, so reproducing title build-mode choices is usually correct.

---

## 7. Serialization, compression, dehydration, rehydration

### 7.1 Timeline

| Era | Mechanism |
|---|---|
| Original | `SERIALIZE`/`DESERIALIZE` copy modes; GPU deserialize on async pipe recommended |
| March 2022 | CPU compression (`SERIALIZE_AND_COMPRESS`), 4-6x on-disk reduction, ~1 GB/s single-thread decompression — too slow for SSD-rate streaming; runtime memory unaffected |
| March 2023 | GPU batched decompression, ~3.5-5.5x compression, 25-50 GB/s GPU output, batchable >10x for small/medium BVHs; compute-based, async-friendly |
| March 2024 | Unified in-place dehydration/rehydration; same format for CPU/GPU paths; file becomes ~5x more compressible with standard DEFLATE/ZLIB |

### 7.2 GPU batched decompression era

[D] `XGBVHComputer` provides/related APIs include deserialization (in-place), required-GPU-scratch queries, and `ValidateDecompressedBVH` which tolerates small floating-point differences. The old CPU `DecompressBVH` is deprecated/removed in favor of rehydration.

### 7.3 Dehydration/rehydration (March 2024+)

[D] The dehydrated format preserves file size but zeroes reconstructible portions; an ~8 KiB window rearrangement groups surviving data so zeros form contiguous runs, making the file compress well externally.

[D] Rehydration reinserts missing triangle vertex data using retained geometry/primitive indices plus the original vertex/index buffers, then recursively recomputes hierarchy AABBs toward the root. Split-triangle variance is preserved: bounds differing from trivially recomputed child bounds are not dehydrated — more splitting means worse compressibility.

[D] CPU rehydration (`ID3D12Device11::RehydrateRaytracingAccelerationStructureX`) is free-threaded but not batched. Source, destination, vertex, and index data must be CPU-accessible; avoid write-combined memory.

[D] GPU rehydration (`ID3D12GraphicsCommandList8::RehydrateRaytracingAccelerationStructureBatchedX`) records command-list work and is not free-threaded; batch aggressively. Constraints:

- vertex/index buffers GPU-readable;
- source GPU-readable and CPU-readable;
- in-place (source==destination) requires GPU read/write;
- **the source must already be resident at command-list recording time** because the CPU inspects it then — record-first/load-later is impossible.

[D] External compression interaction: to avoid transient double allocation, DirectStorage/MDU must hardware-decompress before memory. CPU-side DEFLATE still creates a transient second copy even when final rehydration is in-place.

[I] Emulator implication: rehydration is a **semantic rebuild step keyed off original geometry**. This is a gift for host translation — the inputs needed to reconstruct a host acceleration structure (vertex/index buffers + primitive/geometry indices) are exactly what rehydration requires. Intercepting rehydration inputs is one of the cleanest ways to obtain full geometry association for a host-side rebuild. Conversely, if the title streams dehydrated BVHs and the emulator's memory reconstruction lags, the CPU-side inspection at recording time will read garbage — a prime hang/corruption source under fault-mediated memory.

---

## 8. Memory footprint reality

[D] XDXR BVH memory is roughly **120-140 bytes per triangle** including header, boxes, triangle data, and metadata, even after compaction. XFest 2022 states this is about three times NVIDIA's PC BVH size and is fixed by the hardware format.

[I] Do not reproduce this memory cost on the host — host acceleration structures have their own sizes. But the guest-side memory footprint matters for emulated memory capacity/pressure: a title's memory budgeting assumes Xbox BVH sizes.

---

## 9. Statistics and validation APIs

[D] Offline statistics expose `NumTriangles`, `NumGeometries`, `NumLeaves`, `NumLeafBounds`, `NumFP16Nodes`, `NumFP32Nodes`, and `TreeSAH`. `NumTriangles/NumLeaves` near 2 indicates good leaf packing; TreeSAH is a rough traversal-cost heuristic.

[D] `QueryBVHStatsCPUX` can inspect any complete, hydrated, CPU-visible BLAS — including runtime-built or decompressed ones — but errors on dehydrated/incomplete structures.

[I] For emulator validation, TreeSAH deltas between original and host-rebuilt structures are not meaningful across hardware formats; use end-to-end ray-result comparisons instead.

---

## 10. Hang/failure catalog (build-side)

From the August 2023 deck and reference docs:

1. deallocated/invalid BLAS, TLAS, or scratch memory;
2. overlapping scratch (sequential without barriers; batched without unique scratch);
3. mismatched prebuild-info sizing when extended parameters are used — heap corruption;
4. offline BVH built against the wrong GDK version;
5. rehydration inputs not resident/visible at recording time;
6. unfenced async copies feeding builds;
7. vertex/index buffers mutated without proper synchronization before rehydration;
8. invalid instance-desc memory or transforms (NaNs propagating into bounds).

[I] Failure classes 1-3 and 5-7 are all amplified by fault-mediated memory reconstruction in an emulator. Prioritize completeness of BVH/build-input memory over most other memory types.

---

## 11. Sample evidence

- **[S]** OfflineRT `readme.md` lines 84-128: PC UMD build executes immediately on CPU; CPU virtual addresses; Embree quality claims; serialization/deserialization flow; async-pipe recommendation.
- **[S]** OfflineRT demonstrates runtime vs offline BVH toggle with measured size/performance stats in-HUD.
- **[S]** OfflineRT March 2024 update demonstrates `BuildRaytracingAccelerationStructureFromCanonicalBVH` for custom hierarchies.

---

## 12. Unresolved gaps

1. **[G]** Exact canonical layout of dehydrated blobs beyond the conceptual description.
2. **[G]** Apex-point-map memory format.
3. **[G]** Exact treelet parameter semantics/defaults per GDK version.
4. **[G]** TAPU details behind `NumberOfElementsAllocated`.
5. **[G]** Precise interaction of instance splitting with host-equivalent rebuild quality.
6. **[G]** Whether 10x-25x batched-build speedup figures still hold in the 2026 GDK.

---

## 13. Primary evidence anchors

- `...\features\graphics\newfeatures\raytracing\rt-bvhbuilders.md` — both builders, batching, tuning parameters, refit guidance.
- `...\features\graphics\newfeatures\raytracing\rt-compression.md` — compression generations.
- `...\features\graphics\newfeatures\raytracing\rt-kdop.md` — apex point map costs.
- `...\gc\reference\graphics\d3d12_xs\structs\d3d12xbox_raytracing_build_parameters1/2/3*.md` — parameter fields.
- `...\d3d12_xs\interfaces\ID3D12GraphicsCommandList4\methods\id3d12graphicscommandlist4_buildraytracingaccelerationstructurebatched2x.md` — batched builds.
- `...\d3d12_xs\interfaces\ID3D12Device11\methods\*rehydrate*` and `ID3D12GraphicsCommandList8` rehydration refs — March 2024 unified format.
- DevDays 2024 G10 deck — dehydration/rehydration internals and constraints.
- Aug 2023 deck slides 27-33 — hang classes.
- `2026.10-GDKX-SamplesOnly\GDKSamples\Graphics\OfflineRT\readme.md` — end-to-end offline pipeline.
