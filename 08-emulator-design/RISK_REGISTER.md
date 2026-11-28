# Risk Register

Risks are prioritized by impact × likelihood. Severity meanings: **S1** host instability/security/data corruption or pervasive incorrectness; **S2** major rendering/runtime failure; **S3** significant compatibility/performance problem; **S4** diagnostic/maintainability problem.

## 1. Priority table

| Rank | Risk | Severity | Likelihood | Primary detection signal | Main mitigation |
|---|---|---|---|---|---|
| 1 | Unified-memory visibility incomplete | S1/S2 | High | stale textures/descriptors/RT data, zero reads, fence-visible but old memory | canonical physical-page authority + memory journal + exact invalidation tests |
| 2 | Wave64/group-barrier translation causes wrong results or NVIDIA TDR | S1/S2 | High | device removal, hangs, wrong tile/reduction/RT output | wave classification, exactness labels, conformance kernels, conservative refusal |
| 3 | Fence/order violation in asynchronous submission | S1/S2 | High | corruption only in async/late mode; lifetime races | synchronous reference mode, dependency graph, invariant tests |
| 4 | Descriptor write/indexing mismatch | S2 | High | wrong textures/constants, null-slot reads, corruption under descriptor churn | canonical descriptor DB, generation-safe host reuse, heap-limit validation |
| 5 | RT memory reconstruction is frame-late or invalid | S1/S2 | High in RT paths | zero-filled structures, missing geometry, wild traversal, TDR | preload/validation/bounds checks; missing pages treated as correctness faults |
| 6 | Texture conversion misses planes/writes/aliases | S2 | High | flicker, stale video/glyphs/streaming, depth artifacts | full-plane implementation, dirty extents, alias-aware invalidation |
| 7 | Indirect execution unsupported or mistranslated | S2 | Medium/high | missing draws/dispatches, wrong instance counts | signature translation validation; count/log all drops; microtests |
| 8 | Host heap limits and dynamic-slot exhaustion | S2 | High on NVIDIA | dropped draws, null slots, corruption in large scenes | probe limits, remap/multi-bank design, allocation pressure metrics |
| 9 | Compression/fast-clear semantics ignored | S2 | Medium | incorrect clears/depth/color after transitions | semantic compression state model and transition tests |
| 10 | Provenance mismatch/dirty working tree | S3/S4 | Very high in prototype | irreproducible bugs, stale evidence contradictions | source/diff/binary/env hash in every log and benchmark |
| 11 | Security exposure from native title execution | S1 | Medium | arbitrary host file/memory access, unsafe DLL loading | sandboxed process/user, virtual FS, strict patch/import policy |
| 12 | DirectStorage completion or destination invalidation wrong | S2 | Medium | streaming corruption, out-of-order failure behavior | ordered completion tests, memory integration, deterministic errors |
| 13 | DLSS/FG masks base-render defects | S3 | High | good-looking/high-FPS output despite broken base input | DLSS-off/FG-off mandatory controls and metrics separation |
| 14 | Residency/eviction causes reupload storms or in-flight eviction | S2/S3 | Medium | stutter, memory spikes, corruption under pressure | fence-aware eviction, budget accounting, pressure benchmarks |
| 15 | Shader cache key incomplete | S2/S3 | Medium | behavior changes only after cache deletion | include every host/translation/env input; version caches |
| 16 | Audio SHAPE/APU partial implementation mistaken for complete | S3 | High | silent/missing audio, middleware hangs | explicit feature matrix, acknowledgements tied to real completion |
| 17 | Lifecycle propagation inconsistent | S2/S3 | Medium | suspend/resume hangs, audio/storage/present continues | global lifecycle bus and integration tests |
| 18 | Host driver differences invalidate assumptions | S2/S3 | Medium | bugs only on one driver/version/GPU | runtime probes, driver matrix, cache keying, conformance suite |
| 19 | Machine-code hooking fragile across builds/drivers | S2/S3 | Medium | crashes/hooks missing writes after title update | prefer semantic interception/write watches; isolate optional hooks |
| 20 | Evidence misread due to confidential legacy/Xbox One material | S3/S4 | Medium | wrong design assumptions | tag evidence generation/platform/version; prefer Series X|S sources |

## 2. Risk details and mitigations

### R1 — Unified-memory visibility incomplete

**Description.** Xbox titles treat CPU and GPU memory as unified. Windows/NVIDIA translation introduces host resources, shadows, upload buffers, arenas, readbacks, write watches, and lazy copies. Missing one path breaks everything downstream.

**Early signals.**

- fence completes but CPU reads old data;
- texture updates one or several frames late;
- writes through one alias visible, through another invisible;
- RT traversal sees zeros;
- corruption disappears when synchronous submission is enabled.

**Mitigations.**

1. canonical physical-page authority;
2. single memory-visibility event journal consumed by textures/descriptors/RT/storage;
3. exact alias/write-watch tests;
4. synchronous reference implementation;
5. copy-back audit for every GPU-writable host resource;
6. never treat fault zeros as valid data in correctness mode.

**Residual risk.** High even after implementation; this is the core emulator risk.

### R2 — Wave64 and barrier semantics on NVIDIA

**Description.** Xbox RDNA-family shaders can depend on 64-lane wave behavior. NVIDIA usually executes 32-lane waves and has strict group-barrier convergence behavior.

**Early signals.**

- TDR/device removal in compute-heavy passes;
- incorrect light/shadow tiles, reductions, ray counts, particle behavior;
- failures only in divergent control flow;
- results differ by wave policy.

**Mitigations.**

- classify every shader exact/approximate/unsupported;
- golden cross-lane microkernels;
- prohibit hidden approximate mode in correctness builds;
- avoid barriers in non-convergent host code;
- implement paired-lane or multi-wave protocols with explicit memory ordering;
- conservative fallback/refusal for unsafe programs.

**Residual risk.** High. Some shaders may be practically impossible to execute exactly at acceptable speed on NVIDIA.

### R3 — Fence/order violation

**Description.** Hidden host copies, uploads, readbacks, descriptor updates, and present operations create dependencies not present in the title-visible command list.

**Mitigations.** Build a dependency graph keyed by resource/memory generation and submission epoch; test synchronous vs asynchronous equivalence; ensure fence publication occurs after copy/settlement.

### R4 — Descriptor virtualization mismatch

**Description.** The descriptor system sits between raw memory, shader indexing, host heap constraints, and resource lifetime. Small mismatches produce widespread wrong-resource rendering.

**Mitigations.** Decode canonical descriptor state; generation-safe slot reuse; validate computed indices; probe host heap caps; count null clamps/exhaustion; test wide/vector writes.

### R5 — RT invalid memory / frame-late reconstruction

**Description.** RT structures may be streamed, rebuilt, packed/unpacked, and addressed by raw memory. A missing page can become zeros this frame and valid data next frame, creating nondeterministic corruption or host instability.

**Mitigations.** Treat missing pages as correctness faults; prevalidate/preload structures; bound reads/writes; use explicit degenerate structures only in approximate mode; never allow unbounded wild writes.

### R6 — Texture coverage gaps

**Description.** Tiled layouts, mip tails, multiple planes, depth/stencil, compression state, write aliases, and descriptor-invisible uses make texture correctness hard.

**Mitigations.** golden layout suite; all-plane support; dirty extents; alias-aware invalidation; explicit unsupported-format failures; visual capture comparisons.

### R7 — Indirect execution mistranslation

**Description.** Indirect buffers combine memory visibility, command signatures, stride/alignment semantics, and lifetime. Older evidence may incorrectly say the feature is entirely absent.

**Mitigations.** maintain command-signature test matrix; validate buffer flags; count unsupported cases; compare indirect vs equivalent direct commands.

### R8 — NVIDIA descriptor heap limits

**Description.** NVIDIA host heap caps can be lower than title demand. Naive mirroring fails in large scenes.

**Mitigations.** runtime probe, null-slot semantics, multi-bank/remap design, dynamic allocation metrics, pressure tests. Do not hard-code limits by GPU name.

### R9 — Compression metadata semantics

**Description.** DCC/HTile/CMask cannot be directly replicated on NVIDIA, but visible behavior still matters: clear expansion, plane transitions, depth correctness, color correctness.

**Mitigations.** semantic state machine independent of hardware compression; transition tests; explicit approximate labels for hardware-level differences.

### R10 — Provenance mismatch

**Description.** Prototype trees often contain dirty diffs, stale binaries, generated caches, and outdated knowledge-base claims. This can invalidate debugging conclusions.

**Mitigations.** every log starts with source commit/diff hash/binary hash/env/config/cache key; archive benchmark manifests; treat source inspection as time-stamped evidence.

### R11 — Native-code security

**Description.** Running title machine code natively gives it broad process authority unless sandboxed.

**Mitigations.** separate low-privilege process, job object, file-system virtualization, restricted DLL search paths, no unnecessary host passthrough, syscall/escape monitoring where feasible.

### R12 — DirectStorage ordering

**Mitigations.** queue-order completion tests, first-failure tests, deterministic decode errors, destination invalidation before completion visibility.

### R13 — DLSS/FG masking

**Mitigations.** require DLSS-off/FG-off validation; separately label base-render FPS, upscaled FPS, generated FPS, and latency; validate input color/depth/MV before integration.

### R14 — Residency/eviction

**Mitigations.** fence-aware retirement, never evict in-flight dependencies, separate host pressure from Xbox memory semantics, pressure regression scenes.

### R15 — Shader cache correctness

**Mitigations.** cache schema version, complete key inputs, record key-mismatch reasons, cache audit tool.

### R16 — Audio incompleteness

**Mitigations.** public feature matrix; explicit silence/unsupported counters; acknowledge commands only when semantics complete; prioritize middleware paths actually used by titles.

### R17 — Lifecycle inconsistency

**Mitigations.** central lifecycle bus, ordered callbacks, suspend/resume integration tests covering GPU/storage/audio/input/presentation.

### R18 — Driver variability

**Mitigations.** probe rather than assume; cache-key driver-relevant features; run conformance suite per driver; maintain known-good driver matrix.

### R19 — Hook fragility

**Mitigations.** prefer documented/semantic interception; isolate machine-code patches behind capability checks; fail safely if byte patterns mismatch; test after title updates.

### R20 — Evidence-generation confusion

**Mitigations.** evidence entries must include platform generation, document date/version, whether fact is API semantic/hardware implementation/sample inference, and whether corroborated by Series X|S-era material.

## 3. Triage decision rules

1. **Any host TDR/device loss is S1 until proven otherwise.** Disable optional performance features, capture shader/submission identity, reproduce on WARP if possible.
2. **Any corruption affected by synchronous submission is ordering/lifetime until proven otherwise.**
3. **Any corruption affected by cache deletion is cache-key or shader translation until proven otherwise.**
4. **Any visual issue affected by texture hash/write-watch cadence is memory visibility until proven otherwise.**
5. **Any RT issue with zero/missing pages is memory reconstruction/validation until proven otherwise.**
6. **Any issue disappearing with wave64 refusal is wave/barrier semantics until proven otherwise.**
7. **Any issue appearing only with DLSS/FG is integration/input metadata until base renderer is proven correct.**
8. **Any irreproducible issue without complete provenance is process failure first, not emulator analysis.**

## 4. Risk review cadence

Review the register after:

- every host driver update;
- every target-title update;
- every memory/submission/descriptor/shader architecture change;
- every new correctness invariant;
- every benchmark claiming improvement;
- every new evidence source.

A risk can be closed only when a test exists that would detect its recurrence.
