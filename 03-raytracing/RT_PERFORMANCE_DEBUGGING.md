# Raytracing performance and debugging on Xbox Series X|S

**Scope.** Documented performance characteristics, occupancy mechanics, content-tuning guidance, hang classes, and tooling (PIX BVH viewer, HIX) — plus translation of these diagnostics into emulator-relevant validation.

Confidence tags: **[D]** documented fact, **[S]** sample evidence, **[I]** inference/emulator application, **[G]** unresolved gap.

---

## 1. Hardware performance envelope

[D] Per-clock fixed-function rates: each texture data block does 4 ray/AABB or 1 ray/triangle test per clock, 2 TDs per WGP. Peaks: Series S 125.0G box / 31.26G tri tests per second; Series X 379.6G box / 94.9G tri.

[D] Inactive lanes are largely free (exec-mask or NaN/Inf-encoded). Partially active waves cost almost the same as full waves — divergence waste is structural, not proportional.

[I] Emulator performance comparisons must account for the fact that on console, box tests are 4x cheaper than triangle tests in unit throughput; host GPUs have different ratios. A workload balanced for Xbox may bottleneck differently on host.

---

## 2. Occupancy model for RT shaders

### 2.1 DXR 1.0 RTPSOs

[D] Occupancy is determined worst-case across **all shaders combined in the RTPSO** because VGPR/scratch allocation is shared. Practical consequences:

- split RTPSOs per effect (shadows vs reflections vs GI) where possible;
- an expensive shader in a shared RTPSO degrades every ray type using that RTPSO;
- `__XBOX_MAX_VGPR_COUNT` can force the compiler to spill in exchange for occupancy; use multiples of 8; a deck example uses 112 as reasonable.

[G] The KB-level claim that even *unreferenced* shaders in an RTPSO affect occupancy is plausible given shared allocation but was not directly verified in extracted text — treat as probable, verify per-GDK.

### 2.2 Inline/standalone traversal

[D] XFest 2022 inline discussion: ~2 KiB LDS per wave32 caps occupancy near 16 waves regardless of VGPR reductions below ~64. Inline shaders typically need fewer VGPRs than scheduler-based equivalents (examples in the tens-of-VGPRs range savings) because there is no save/restore across indirect calls.

[D] Reported real-title gains of 20%+ when moving suitable shadow/AO workloads inline; InlineAHS adds 15-20% in any-hit-heavy scenes.

[I] Host translation does not inherit these occupancy numbers — host compilers allocate differently — but the *shape* of the advice carries over: small focused RT shaders, minimal state across hit invocations.

---

## 3. Scheduler memory traffic

[D] DXR 1.0 shader transitions save/restore full register state through memory; this traffic can dominate total RT bandwidth — more than BVH/vertex/index/texture/UAV traffic combined in bad cases. Guidance:

- avoid recursion beyond depth 1;
- avoid any-hit shaders unless necessary;
- minimize live state across `TraceRay`;
- keep `TraceRay` at raygen function scope rather than nested loops/flow control;
- use the extension query intrinsics instead of payload round-trips for simple hit/miss tests.

[D] Scheduler scratch can approach ~1 KiB per ray in adverse cases; `DispatchRays` is internally subdivided into batches rolling through driver scratch with fences. Insufficient scratch reduces concurrency/performance rather than failing.

[I] For emulation, this explains why Xbox titles are often already written in a host-friendly style (minimal payload, shallow recursion). The inverse hazard: titles relying on scratch-size queries (`GetInformationX`) for tuning may behave oddly if the emulator returns implausible values.

---

## 4. BVH/content performance guidance

[D] Measured improvements across game scenes (Xfest/decks):

| Technique | Traversal gain |
|---|---|
| offline-built BLAS | 5-30% (more for long/thin/off-axis triangles) |
| offline k-DOP | 1-20% |
| automated instance splitting | 1-20% |

[D] Content/build guidance:

- FP16 boxes halve box memory but inflate bounds — size vs trace tradeoff controlled by `FP16BoxInflationThreshold`;
- triangle splitting (1.0-3.0) improves trace quality for sliver triangles at ~20-30% memory cost at high settings; mutually exclusive tradeoff with pre-quadding;
- large overlapping instance bounds destroy sorted-order effectiveness because rays inside multiple boxes see all-zero entry distances;
- refit quality degrades with large deformation; rebuild in neutral pose;
- batch all builds — 10-25x faster than sequential;
- XDXR BVHs cost ~120-140 bytes/triangle regardless; memory pressure on Series S is a real constraint and motivated offline builds (no runtime scratch).

[D] Prefer separate selective TLASes over skip flags (unsupported anyway); batched TLAS builds are cheap.

---

## 5. PIX raytracing tooling

[D] The PIX BVH viewer supports `DispatchRays` events and standalone-traversal `Dispatch`/`Draw` events (ray-path display limited for draw-based inline). Capabilities:

- visualize TLAS/BLAS/instances;
- color by quads, depth, opacity, geometry index, BLAS;
- TreeSAH statistics display;
- ray paths and iteration-count heatmaps;
- ray filtering;
- late-paired quads render with dot pattern; valid paired quads in paired shades; lone triangles grey;
- experimental "Modify TLAS" — delete instances or force opacity and re-time the dispatch (incompatible with ray heatmap).

[D] PIX iteration counts are **recomputed by re-executing traversal** and may overestimate because original MaxT is unknown.

[D] Inline ray logging requires `XDXR_ENABLE_INLINE_RAYLOG 1` before the header include (March 2023+ headers) and costs performance.

[I] Emulator equivalent: implement iteration counters and BVH visualization in host tooling. Since host acceleration structures are opaque, retain the emulator's own semantic copies of geometry/topology for debug visualization — do not expect host-API introspection.

---

## 6. Hang investigation (HIX) and common hang classes

[D] HIX is the Xbox hang-investigation pipeline: hang dumps, shader hash/disassembly, command-buffer disassembly, register/fence state, developer blobs, bucketization. Relevant docs: `tools-console/hix/hix.md`, `tools-console/pix/pix-gpu-debugging.md`, DevDays 2024 GPU debugging deck.

### 6.1 RT-specific hang catalog (Aug 2023 deck + reference docs)

1. deallocated/invalid BLAS, TLAS, or scratch memory;
2. overlapping scratch (sequential without barriers / batched shared scratch);
3. incomplete or unfenced shader binding table;
4. invalid shader IDs or shader memory → wild instruction pointers in traversal threads;
5. inline traversal compiled/dispatched with wrong `numthreads`/wave-size combination;
6. offline BVH built against wrong GDK version;
7. prebuild-info mismatch with extended build params → heap corruption;
8. rehydration inputs non-resident at recording time.

### 6.2 Generic GPU debugging practices (label: not RT-specific)

[D] The DevDays 2024 debugging deck recommends: validated device creation, PIX checklist discipline, exception detection for numeric/memory violations, programmatic `EnableLiveDebuggingX`/`ReportGpuHaltX`, live shader debugging, postmortem HIX, retail hang dumps.

[I] Emulator equivalents: strict validation layers on the host API, DRED/device-lost breadcrumbs, NVIDIA Aftermath or equivalent, deterministic memory-fill patterns for uninitialized guest memory, and guest-address annotations in host validation messages.

---

## 7. Emulator-specific failure amplification

[I] Priority-ordered risks when running translated RT workloads on host:

1. **Fault-mediated memory lag** — zero/partial BVHs produce wild pointer graphs rather than missing texels. Symptoms on host: device lost, infinite loops in software traversal, host validation errors. Mitigation: dependency-closure prefetch, zero-node detection.
2. **SBT lifetime violations** — guest records reused across async/graphics pipes. On console these are title bugs (hangs); in emulation they may additionally alias host memory incorrectly.
3. **Wave-size mistranslation** — wave64 guest shaders on 32-wide host subgroups: broken ballots/stack indexing, typically deadlock or garbage hits rather than crashes.
4. **Scratch aliasing reproduction** — if the emulator reproduces guest scratch memory literally, overlapping-scratch bugs reproduce as corruption; if it doesn't, scratch-dependent behavior diverges. Choose deliberately; document.
5. **Version-coupled formats** — byte-level paths must re-verify GDK version tagging or produce inscrutable corruption.
6. **Rehydration ordering** — CPU-side inspection at record time means emulator CPU memory view must be synchronous at recording, not just at execution.

---

## 8. Performance validation methodology for translation

[I] A pragmatic harness:

1. capture per-dispatch iteration counts where available (instrumented shaders) on reference hardware or from PIX captures;
2. compare host-translated dispatch times against Xbox timings only in ratio terms — absolute numbers are meaningless across architectures;
3. track host-side metrics: RT-core utilization proxies, memory traffic, occupancy per shader;
4. regression-test with fixed camera/scene captures; use deterministic RNG;
5. watch for pathological divergence amplification on host — Xbox tolerates divergence structurally, NVIDIA RT cores penalize incoherent rays more strongly. Titles tuned for Xbox may underperform relatively on host without shader-level ray coherence improvements — but never change semantics for performance.

[I] Do not use Xbox PIX iteration counts as host performance predictors; they measure Xbox-hardware-specific traversal cost.

---

## 9. Unresolved gaps

1. **[G]** Exact per-GDK scheduler scratch formula beyond the wave32/1 KiB rounding rule.
2. **[G]** Whether unreferenced RTPSO shaders measurably affect occupancy in the 2026 GDK.
3. **[G]** Precise interaction of `__XBOX_MAX_VGPR_COUNT` with RTPSO linking in current GDKs.
4. **[G]** Whether HIX exposes RT-specific node validation in newer versions.
5. **[G]** Exact behavior/perf of late-paired quadding beyond the 5-7% size figure.

---

## 10. Primary evidence anchors

- `...\features\graphics\newfeatures\raytracing\rt-xdxrbestpractices.md` — occupancy, state minimization, traversal hints.
- `...\features\graphics\overviews\presentations\xfest2022\gc-graphics-xfest-2022-gr09.md` — scheduler memory traffic, inline benefits, LDS occupancy cap.
- DevDays 2024 `G07.EN_Xbox_Raytracing_Performance.XboxDevDays2024.pptx` — RTPSO occupancy, PIX workflows, leaf internals (slides 47-55).
- Aug 2023 `2023.08 - XboxRaytracing_UpdatesAndPerformanceAdvice.pptx` slides 27-33 — hang classes.
- `...\tools\tools-console\pix\gpu\pix-bvh-viewer.md` — viewer capabilities/limits.
- `...\tools\tools-console\hix\hix.md` + `pix-gpu-debugging.md` — hang investigation infrastructure.
- `...\features\graphics\newfeatures\raytracing\rt-hardware-design.md` — hardware rates.
