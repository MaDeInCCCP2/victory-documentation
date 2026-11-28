# Correctness Invariants

These are non-negotiable title-visible properties. A performance optimization may change implementation timing, but may not violate these invariants unless the build is explicitly labeled approximate/diagnostic.

Each invariant includes failure symptoms and practical tests.

## 1. Memory lifetime and aliasing

### I-M1 — Physical-page authority is canonical

**Invariant.** Every virtual mapping, descriptor, texture, command buffer, indirect buffer, RT structure, storage destination, or shader memory reference resolves through the canonical physical-page authority. No subsystem may infer lifetime solely from a virtual address range.

**Why.** Xbox titles allocate/free/map/remap/scatter physical pages and may alias memory. A virtual address can be reused while the underlying physical page is not the same object.

**Failure symptoms.** Stale texture data, descriptor references to recycled memory, RT structures replaced by unrelated data, copy-back into wrong pages.

**Tests.**

- allocate A, map at V, unmap, map B at V, verify consumers distinguish A/B;
- scatter-map pages in reverse order and validate content;
- alias same physical page at two addresses and write through each;
- stress remap during queued GPU work.

### I-M2 — No reuse before dependent work retires

**Invariant.** Memory and host resources may be recycled only after every dependent host submission, copy, readback, descriptor mirror, and fence-visible epoch has retired.

**Why.** Xbox titles expect fence-protected destruction; emulation adds hidden host dependencies beyond the title-visible object.

**Failure symptoms.** Intermittent corruption after memory pressure, asynchronous submission, or eviction.

**Tests.**

- create/destroy resource inside consecutive frames under queue backlog;
- force eviction during in-flight use;
- compare synchronous and late/asynchronous submission modes.

### I-M3 — Writes through any alias are visible once

**Invariant.** A CPU write through any valid alias must be observed exactly once in the dependency graph, regardless of which mapping was written.

**Failure symptoms.** Textures update late/nearly never; descriptor writes missed; stale streamed data.

**Tests.** write-watch coverage for pagefile-backed sections, low-memory mappings, physical-page views, and aliased views.

### I-M4 — GPU writes needing CPU visibility are copied back in order

**Invariant.** If title CPU code can observe GPU-written memory, the emulator must copy/reconcile it before the observation point implied by fences or API semantics.

**Failure symptoms.** fence says complete but CPU reads zeros/old data; occasional query/indirect/RT output corruption.

## 2. Fence and synchronization visibility

### I-F1 — Fence signal implies ordered memory visibility

**Invariant.** When a fence value becomes visible to the title, all memory effects ordered before that signal in the console contract must be visible in the same domain.

**Failure symptoms.** resource destruction too early, copy-back missing, compute output read as zeros, sporadic race-only corruption.

**Tests.**

- write memory in a dispatch, signal fence, immediately CPU-read after wait;
- interleave copy/upload/compute/present dependencies;
- test wait timeout vs completed-value paths;
- test event registration for already-completed and future values.

### I-F2 — Queue submission order is total per title-visible queue

**Invariant.** Operations submitted to the same console queue must have a deterministic total order. Hidden parallelization may not reorder title-visible memory or fence effects.

**Failure symptoms.** intermittent pass ordering bugs, exposure/whiteout, missing shadows, particles/decals flickering.

### I-F3 — Split waits do not merge away ordering edges

**Invariant.** If wait/signal operations are split or optimized, every original dependency edge must remain represented.

**Failure symptoms.** race-dependent corruption only when split waits or late submission enabled.

### I-F4 — Present is a correctness boundary, not just display logic

**Invariant.** Present must force/flush/complete the work required for the presented image and frame events without incorrectly advancing unrelated fences.

## 3. Descriptor and resource binding

### I-D1 — Descriptor write-to-use ordering is explicit

**Invariant.** A descriptor write that precedes a command in title order must be reflected in the host descriptor state used by that command.

**Tests.**

- write descriptor immediately before draw;
- overwrite descriptor between two draws in one list;
- vector/AVX2-style wide stores;
- descriptor table copied as raw bytes;
- heap slots above host cap/null clamp.

### I-D2 — Host slot reuse is generation-safe

**Invariant.** If host slots are dynamically allocated or remapped, a physical slot may not be reused until every command generation that referenced it has retired.

**Failure symptoms.** random wrong textures/constants under heavy dynamic-table load, especially in large scenes.

### I-D3 — Shader indexing assumptions match heap construction

**Invariant.** Emitted shader code, root constants, slot remaps, stride tables, null slots, and heap bases must be generated from one coherent binding contract.

**Tests.** computed-index buffer/texture access, root descriptor plus heap descriptor mixtures, sampler comparison/noncomparison behavior, negative/out-of-range indices.

### I-D4 — Resource destruction is retained through translation dependencies

**Invariant.** The emulator must retain host resources referenced by descriptors, uploads, copies, RT structures, or command lists until all dependent work completes, even if the title releases its object earlier in a legal fence-protected pattern.

## 4. Shader semantics

### I-S1 — Wave classification is explicit and exactness-labeled

**Invariant.** Every translated shader must carry one of: wave-independent, exact wave32, exact paired/emulated, native wave64 required, approximate, unsupported. Approximate execution must be visible in logs and tests.

**Why.** NVIDIA hosts generally expose wave32; Xbox wave64 code can encode cross-lane behavior that is not representable by a simple instruction rewrite.

**Failure symptoms.** wrong reductions, shadow/light tile corruption, missing particles, incorrect traversal results, hangs.

**Tests.** ballot/permutex/reduction workloads with known answers under divergent control flow; lane-count invariant tests; paired-vs-native comparisons.

### I-S2 — Group barriers preserve convergence semantics

**Invariant.** A group barrier may not be inserted where host threads cannot converge, nor removed where memory ordering depends on it, unless the shader is explicitly classified approximate.

**Why.** NVIDIA waits for every thread; console wave behavior can differ when lanes are inactive or waves complete independently. Divergent barriers can TDR the host.

**Tests.** barriers in loops/branches/early exits, cross-wave producer-consumer LDS patterns, stress with TDR instrumentation.

### I-S3 — Floating-point and special-value behavior is specified

**Invariant.** Rounding, NaN propagation, signed zero, atomics, min/max, denormals, and typed-store behavior must either match console semantics or be documented as approximate.

**Tests.** targeted arithmetic microkernels, NaN source propagation, atomic integer/64-bit operations, typed UAV stores.

### I-S4 — Shader cache keys are complete

**Invariant.** Every translation-affecting input must be in the cache key: host wave limits/features, descriptor indexing model, memory model, loop limits, wave policy, group-sync policy, instrumentation, compiler version, optimization passes, numeric policy.

**Failure symptoms.** bugs disappear/appear after changing env vars but cache continues to load old shaders.

## 5. Texture layout, compression, and upload

### I-T1 — Layout conversion is exact for supported formats

**Invariant.** Mip placement, mip tails, array slices, block compression, swizzle mode, alignment, row pitch, and endianness must match the console layout model.

**Tests.** bitwise golden images across mip chains, array slices, BC formats, odd dimensions, 3D textures, multisample where supported.

### I-T2 — Dirty tracking covers the write actually used

**Invariant.** If any CPU/GPU/DirectStorage path can write texture memory, that path must invalidate the texture dependency graph before sampling use.

**Failure symptoms.** loading animations flicker between old/new frames, glyphs missing, video frames stale, streamed pages late.

### I-T3 — Plane and format coverage must be complete or fail loudly

**Invariant.** A correctness build may not silently sample only plane 0 when other planes are semantically required. Unsupported depth/stencil/multiplane cases must be explicit.

### I-T4 — Compression metadata is part of state even when emulated

**Invariant.** DCC/HTile/CMask/fast-clear state transitions must be represented accurately enough to preserve title-visible color/depth results, even if host hardware cannot reproduce the exact compression mechanism.

**Tests.** fast-clear then partial write; compressed/uncompressed transitions; aliasing of color/depth views; clear-value correctness.

## 6. Indirect execution and command ordering

### I-C1 — Unsupported commands fail observably

**Invariant.** If a draw/dispatch/copy/indirect operation cannot be translated exactly, it must be counted, logged with frame/pass/pipeline identity, and either fail-safe approximated or omitted in a labeled approximate mode.

### I-C2 — Indirect argument memory obeys normal memory/fence rules

**Invariant.** CPU/GPU writes to argument buffers must be visible before execution and remain alive through completion.

### I-C3 — Copies preserve overlap and layout semantics

**Invariant.** Copy operations must handle overlap, tiling, pitches, planes, compression state, and queue synchronization exactly enough for title-visible bytes.

## 7. RT/BVH/SBT validity

### I-R1 — No wild GPU reads/writes from invalid structures

**Invariant.** BVH nodes, scratch, instance data, shader binding tables, and ray metadata must be bounds-validated or sandboxed before traversal/build use.

**Failure symptoms.** device removal, TDR, system-wide GPU instability, zero-filled structures, frame-late reconstruction.

### I-R2 — Missing pages are correctness faults, not silent zeros

**Invariant.** If a memory page needed for traversal/build is absent, the emulator must either make it available before use or record a correctness fault and use an explicit empty/degenerate structure in approximate mode.

### I-R3 — Scratch and structure lifetimes do not overlap illegally

**Invariant.** Scratch memory may not be reused before build/traversal dependencies retire; output structure memory must remain stable for all readers.

### I-R4 — Wave-dependent traversal semantics are exact or labeled

**Invariant.** RT programs using wave reductions/permutations/group coupling must follow the same wave classification rules as all compute shaders.

## 8. Storage completion and destination visibility

### I-ST1 — Status completion is in queue order

**Invariant.** A DirectStorage status entry may complete only after all prior requests in its queue complete; failure reporting must preserve queue-order first-failure semantics.

### I-ST2 — Destination writes invalidate memory consumers before completion

**Invariant.** Texture/page/memory consumers must observe DirectStorage destination writes no later than the completion/fence visibility point.

### I-ST3 — Decompression errors are deterministic

**Invariant.** Truncated files, invalid compressed streams, destination faults, and cancellation must produce stable error codes and completion ordering.

## 9. Lifecycle and system runtime

### I-L1 — Lifecycle state is global and ordered

**Invariant.** Running/Constrained/Suspended transitions must propagate consistently to GPU submission, presentation, audio, input, DirectStorage, timers, and title callbacks.

**Failure symptoms.** audio continues while suspended, frame events advance, storage completes after suspend checkpoint, deadlocks on resume.

### I-L2 — Thread affinity/priority is semantic, not cosmetic

**Invariant.** Xbox core count, affinity masks, priority classes, and timing behavior must be represented sufficiently for title logic. Host oversubscription must not change correctness ordering.

### I-L3 — Object lifetime and HRESULT behavior are ABI-correct

**Invariant.** HLE objects must preserve reference counts, destruction order, thread-safety expectations, and documented error codes. Silent success is prohibited for unimplemented behavior.

## 10. Presentation, frame scheduling, DLSS

### I-P1 — Frame events are causally ordered

**Invariant.** Scheduled frame events, wait events, frame statistics, and present completion must reflect the actual ordered frame pipeline.

### I-P2 — Frame generation is downstream of base rendering

**Invariant.** DLSS/FG may not alter input color/depth/MV correctness, fence ordering, or title-visible frame accounting. It is an optional host output stage.

### I-P3 — Performance features must not hide correctness failures

**Invariant.** Visual validation requires DLSS-off/FG-off captures. DLSS-on output can supplement, not replace, base-render comparisons.

## 11. Minimum invariant test suite

Implement these as automated microtests before full-game testing:

1. page alias/remap/scatter matrix;
2. fence memory visibility matrix;
3. descriptor overwrite/write-to-use matrix;
4. computed-index bindless access tests;
5. wave32/wave64 ballot/permute/reduction conformance;
6. barrier divergence stress;
7. texture layout/detile golden suite;
8. texture dirty/write-watch alias suite;
9. indirect draw/dispatch signature suite;
10. copy overlap/pitch/plane suite;
11. invalid/missing BVH/scratch/SBT negative tests;
12. DirectStorage ordering/error suite;
13. lifecycle transition integration suite;
14. present/fence/frame-event ordering suite;
15. host device-lost/TDR recovery diagnostics.

Every full-game bug should be reduced toward one of these microtests. If it cannot be reduced, the invariant list is incomplete.
