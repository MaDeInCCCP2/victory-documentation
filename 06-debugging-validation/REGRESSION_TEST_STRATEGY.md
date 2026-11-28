# Regression Test Strategy for a Windows-Host Xbox Emulator

This document defines a regression-testing strategy for an emulator of Xbox Series X|S semantics running on Windows host hardware. It is written for emulator developers, not title developers.

The purpose of the strategy is not merely to detect crashes. It is to preserve **title-visible behavior**: memory contents, ordering, completion visibility, numeric results, object lifetimes, error codes, lifecycle state, timing relationships, and deterministic replay. Performance is measured separately and must never be allowed to redefine correctness.

---

## 1. Core principles

### 1.1 Correctness is semantic, not visual

A correct-looking frame is insufficient evidence. Many severe emulator bugs are invisible for seconds or minutes:

- stale memory that happens to contain the right value;
- missing synchronization hidden by host timing;
- an incorrect wave reduction affecting only rare lanes;
- descriptor generation reuse that corrupts one frame in a thousand;
- a decompression permutation error that produces plausible but wrong texture data;
- a fence that signals before memory writes are visible;
- lifecycle invalidation that only matters after a specific resume path.

Tests must compare bytes, states, event ordering, object identities, and error codes, not only screenshots.

### 1.2 Every behavior has an oracle classification

Before automating a test, classify the expected result:

1. **Exact architectural oracle** — specified console-visible behavior; compare exactly.
2. **Numeric-tolerance oracle** — floating-point or analog behavior with a documented tolerance and rationale.
3. **Reference-hardware oracle** — behavior is not public enough to derive; use a hardware-generated golden capture.
4. **Implementation-defined oracle** — behavior may vary legitimately; test invariants rather than one exact result.
5. **Negative oracle** — expected behavior is a precise error, fault classification, or controlled rejection.
6. **Performance oracle** — a budget or trend, not correctness.

Do not silently convert a reference-hardware unknown into a hard-coded implementation accident.

### 1.3 The emulator is never its own golden reference

Snapshots produced by the emulator can detect unintended change, but they cannot prove correctness. Use them only as change-detection goldens after the behavior has been justified independently. High-value cases require one of:

- an independent CPU/software oracle;
- a truth table derived from architectural semantics;
- reference-hardware output;
- two independent emulator backends compared against each other;
- a semantic invariant such as ordering, conservation, or exact byte counts.

### 1.4 Timing-dependent behavior requires both deterministic and adversarial tests

Use deterministic scheduling for reproducibility, then rerun the same semantic workload under randomized/adversarial scheduling. A test that only passes with sleeps or fixed thread ordering is not a regression test; it is a timing coincidence.

### 1.5 Negative tests are first-class

Real titles depend on failure behavior: unresolved imports, invalid memory, failed allocations, corrupt compressed streams, missing files, lifecycle-aborted operations, invalid descriptors, device loss, network outages, and malformed input. Silent success is often worse than a clean failure because it teaches the title to continue into corrupt state.

### 1.6 Host convenience must not hide guest semantics

Examples of invalid host shortcuts:

- host virtual memory always zero-fills while console allocation does not;
- host queue execution accidentally serializes work that should race;
- host shader compiler reassociates arithmetic or removes NaN checks;
- host texture compression makes layout mistakes visually invisible;
- host DirectStorage completion order is used directly instead of guest FIFO order;
- host window focus is treated as console lifecycle state;
- host process termination is treated as sufficient guest object cleanup.

Where stronger host ordering is required initially, validation mode must still detect missing guest-level dependencies.

---

## 2. Test pyramid

Use a pyramid in which most defects are caught by small deterministic tests.

```text
        rare/manual reference-hardware comparison
       release/integration title scenarios
      subsystem scenario tests
     invariant/property/stress/fault tests
    unit and microkernel truth tests
   parser/decoder/loader static tests
  host self-tests and test-oracle validation
```

### Layer 0 — host and harness self-tests

Validate that the test system itself is trustworthy:

- host CPU features and endian assumptions;
- host GPU feature probe and backend selection;
- timing source monotonicity;
- deterministic RNG seeding;
- file fixture generation;
- memory-pattern generation;
- readback correctness;
- test artifact writer;
- clean process teardown and GPU-device recovery.

A failure here invalidates the entire test run rather than being reported as an emulator regression.

### Layer 1 — static format and ingest tests

Test all parsers before executing anything:

- PE/PE32+ headers, sections, imports, relocations, exceptions, and `.xbld` provenance;
- shader containers, compression wrappers, reflection/root-signature parts, unknown sections;
- package manifests, configuration files, resource indexes, chunk metadata, add-on manifests;
- texture metadata, mip/array/volume layout parameters, compression metadata descriptions;
- serialized or opaque pipeline/BVH artifacts as defensive inputs.

Malformed-input fuzzing belongs here. A parser must never read out of bounds, panic without context, or execute bytes that failed structural validation.

### Layer 2 — object, ABI, and HLE contract tests

Test each service boundary without needing a full game:

- initialization and uninitialization ordering;
- version negotiation;
- reference counting and destruction order;
- handle generation/reuse invalidation;
- exact error codes and output-parameter behavior;
- thread-safety guarantees;
- lifecycle-dependent validity;
- options/config conflicts;
- object-leak detection.

Mock or virtualize system services so each contract can be tested independently.

### Layer 3 — memory, paging, and synchronization microtests

These tests form the correctness core because graphics, storage, and runtime behavior all depend on them:

- physical-page authority and aliases;
- fixed/reserved-range/scatter mappings;
- protection and cache attributes;
- write visibility through aliases;
- nonzero-fill behavior;
- fragmentation and bandwidth-class budget failure;
- low-address memory allocation;
- fence signal/wait visibility;
- cross-queue producer/consumer ordering;
- barrier ordering and memory visibility;
- remapping while work is in flight.

### Layer 4 — shader and wave truth tests

Use tiny machine-code or generated shader workloads with known outputs. They must exercise execution masks, lane behavior, control flow, memory ordering, numerical behavior, and stage interfaces. Detailed truth tables appear later in this document.

### Layer 5 — GPU command and resource tests

Test command-list recording/submission, resource transitions, descriptor mutation, indirect execution, copies, clears, texture conversion, RT objects, frame presentation, and fault behavior. These tests use small synthetic scenes and deterministic readback.

### Layer 6 — storage/system-service scenario tests

Test DirectStorage ordering/cancellation/errors, package installation state, file systems, saves, input streams, audio endpoints, network initialization, lifecycle transitions, and exception/crash artifacts.

### Layer 7 — integration scenarios

Combine subsystems in game-like patterns:

- render while streaming textures;
- suspend during loading and network activity;
- GPU-generated indirect arguments consumed in the same frame;
- dynamic resolution reacting to injected GPU load;
- raytracing structures updated while compute work is in flight;
- save and crash interactions;
- shader compilation/cache pressure during gameplay;
- many small allocations under memory pressure.

### Layer 8 — performance regression

Measure throughput, latency, memory footprint, CPU overhead, cache hit rates, host GPU idle time, translation time, upload/detile bandwidth, DirectStorage batching, and shader/wave emulation cost. Performance results are machine-qualified and trend-based; they do not replace semantic correctness.

---

## 3. Golden-data acquisition and governance

### 3.1 Golden types

Use distinct golden formats rather than one opaque snapshot system:

| Golden type | Examples | Comparison |
| --- | --- | --- |
| Exact bytes | memory output, compressed output, texture texels, page contents, queue status sequence | bit equality |
| Structured state | object states, event ordering, fault records, package metadata | canonical serialized equality |
| Numeric tolerance | floating-point lighting, DSP output, transcendental approximations | documented absolute/relative/ULP tolerance |
| Image perceptual | complex rendered scenes only after byte-level tests pass | strict threshold plus region diagnostics |
| Timing/order | event sequence, fence order, lifecycle ordering | causal order and monotonicity, not wall-clock equality |
| Performance | frame time, translation time, upload throughput | trend/budget by host configuration |
| Negative | HRESULT, validation error, fault class, unsupported diagnostic | exact stable error identity |

### 3.2 Acquisition sources

Preferred sources, in descending order:

1. mathematically independent oracle generated by test code;
2. documented architectural semantics encoded as truth tables;
3. reference-console output captured with a minimal clean fixture;
4. multiple independent host implementations agreeing;
5. previously accepted emulator output, explicitly labeled as change-detection only.

### 3.3 Reference-hardware capture requirements

When reference hardware is available, capture enough context for the result to be interpretable:

- console model and operating-system generation;
- title/test binary hash;
- input seed and deterministic script;
- memory configuration;
- output format/resolution/color space;
- exact byte readback where possible;
- timing/trace markers;
- tool versions used for capture;
- whether output is raw, converted, or display-processed.

Do not record confidential or copyrighted game data in public golden repositories. Generate original synthetic fixtures.

### 3.4 Golden mutation policy

A golden may be updated only when one of the following is true:

- the old expected result was demonstrably wrong;
- the test definition intentionally changed;
- a newly documented semantic distinction invalidates the old comparison;
- host-independent output format changed and the semantic comparison remains equivalent.

Every update requires a written reason, before/after artifact, and review. Never update goldens merely because a large refactor produced different output.

### 3.5 Unknowns and gaps

Where exact behavior is unknown, encode that explicitly:

```text
expected: implementation-defined within invariant X
reference_status: missing_hardware_probe
emulation_mode: conservative/approximate/unsupported
```

Do not hide missing knowledge by copying the emulator's current behavior into a golden.

---

## 4. Universal correctness invariants

These invariants apply across all layers. Every regression test should identify which invariants it protects.

### 4.1 Memory invariants

- **M1:** every virtual address resolves through canonical physical-page ownership and mapping state.
- **M2:** an alias write is visible according to the same coherence/ordering rules regardless of which alias was used.
- **M3:** memory is not reused before all dependent CPU, GPU, storage, readback, and translation operations retire.
- **M4:** memory not contractually zero-filled must not accidentally become deterministic zeros in a way that hides title bugs; diagnostics may poison it in strict mode.
- **M5:** failed required allocations do not silently fall back to an incompatible memory class.
- **M6:** protection/cache transitions are ordered and heavyweight, not metadata-only illusions.

### 4.2 Ordering and fence invariants

- **F1:** a fence completion implies visibility of memory effects ordered before that fence.
- **F2:** operations on one guest queue have a total title-visible order.
- **F3:** hidden host parallelism cannot reorder memory or notification effects.
- **F4:** splitting or merging synchronization cannot remove an original dependency edge.
- **F5:** completion order, not worker finish order, determines guest-visible notification order.
- **F6:** waits must not be implemented as arbitrary sleeps.

### 4.3 Descriptor and binding invariants

- **D1:** descriptor writes are observed in program/submission order by consuming commands.
- **D2:** host descriptor-slot reuse is generation-safe.
- **D3:** shader indexing, root state, heap layout, null descriptors, and remapping are one coherent contract.
- **D4:** resource lifetimes include hidden emulator-created host resources.

### 4.4 Shader invariants

- **S1:** wave width is a guest semantic property and must not silently become host subgroup width.
- **S2:** inactive lanes have no side effects.
- **S3:** cross-lane operations use logical guest lane numbering.
- **S4:** groupshared memory is scoped to threadgroups and synchronized by correct barriers.
- **S5:** host fast-math cannot alter guest-visible integer/floating-point semantics.
- **S6:** unsupported instructions fail explicitly or enter a labeled fallback.

### 4.5 Texture and compression invariants

- **T1:** supported layout conversion is bit-exact at color/depth data level.
- **T2:** all write paths invalidate dependent texture consumers before use.
- **T3:** unsupported planes/formats/metadata fail visibly rather than partially rendering as correct.
- **T4:** compression metadata may be host-inexact internally, but fast-clear/undefined-read/write visibility semantics must be correct.
- **T5:** decompression errors are deterministic and never fabricate valid data.

### 4.6 Storage and lifecycle invariants

- **ST1:** per-queue completion notification is FIFO regardless of worker completion order.
- **ST2:** destination writes are visible no later than the completion signal.
- **ST3:** cancellation is best-effort, non-error, and still ordered.
- **L1:** lifecycle state is global, ordered, and propagated to every subsystem.
- **L2:** suspension preserves memory but invalidates lifecycle-dependent objects.
- **L3:** time domains remain distinct; suspended time does not become simulation time merely because wall time passed.

### 4.7 Diagnostic invariants

- **DG1:** unsupported behavior produces a stable diagnostic, not silent success.
- **DG2:** emulator-internal invariant failure stops safely and never masquerades as a guest error.
- **DG3:** validation-mode strictness may add diagnostics but must not silently alter required results.
- **DG4:** every crash/fault artifact contains enough identity information to reproduce the exact build and scenario.

---

## 5. Loader, package, and installation regression matrix

### 5.1 PE and module loading

Test cases:

1. valid x64 executable and DLL dependency graph;
2. unresolved module import;
3. unresolved named function and ordinal;
4. circular dependencies;
5. malformed section table, overlapping sections, bad entry point, invalid image size;
6. managed PE and wrong machine type;
7. `.xbld` present, absent, empty, truncated, and high-entropy/unreadable;
8. writable/executable sections and `.textbss`-like anomalies;
9. exact PDB match, mismatched PDB, missing PDB, long path;
10. encrypted or anti-tamper-looking input.

Expected outcomes must distinguish fatal malformed input, valid-but-unsupported input, missing optional provenance, and emulator implementation gaps.

### 5.2 Configuration and capability tests

- primary executable selection;
- multiple executable packages;
- target device family mismatch;
- executable architecture mismatch;
- required configuration missing/malformed;
- capabilities implemented/emulated/unsupported;
- memory quota declarations;
- visual/resource references missing;
- localization resource selection;
- service configuration absent or present in wrong environment profile.

### 5.3 Installation/chunk tests

- launch set only;
- complete install;
- chunk missing, pending, corrupted, updating, installed;
- language and hardware-specific chunks;
- feature activation/removal;
- base plus add-on combinations;
- dynamic reordering;
- package identity collision/mismatch.

Validate title-visible file presence and installation-status APIs, not just backing-store bytes.

---

## 6. Memory and synchronization regression matrix

### 6.1 Memory microtests

Use unique byte/page patterns and CPU readback:

- allocate at fixed and arbitrary addresses;
- reserve an address range, split it, replace it, and exercise overlap negative cases;
- 4K/64K/2M page sizes;
- out-of-order and repeated physical pages;
- alias same physical page at two virtual addresses;
- writable/read-only alias pairs;
- low 32-bit-addressable memory exhaustion;
- nonzero-fill detection;
- cacheable/write-combined/uncached/coherent classes;
- bandwidth preferred/required success/failure;
- fragmentation preventing contiguous allocation;
- page-table memory accounting;
- mapping replacement while GPU work is queued.

### 6.2 Fence truth tests

For each combination, verify result and visibility:

| Producer | Consumer | Synchronization | Expected |
| --- | --- | --- | --- |
| same queue write | same queue read | none beyond order | ordered visibility |
| queue A write | queue B read | fence signal/wait | visibility after wait only |
| queue A write | CPU read | fence completion | readback sees final data |
| copy write | shader read | barrier + fence | correct layout/state and bytes |
| shader atomic write | shader read | memory ordering operation | no stale/torn result |
| write | consumer | missing fence/barrier | validation diagnostic in strict mode |
| never-signaled fence | wait | timeout/watchdog | classified wait state, no corruption |

### 6.3 Enhanced barrier matrix

Exercise all combinations of:

- sync: none, draw/dispatch/copy/compute/render-target, split begin/end;
- access: shader read/write, render target, depth read/write, copy source/destination, UAV;
- layout: common, render target, shader resource, copy source/destination, present, undefined;
- full resource vs subresource;
- normal vs aliasing barrier;
- discard before/after partial writes.

Pass criteria are dependency correctness and final bytes, not the exact number of host barriers inserted.

### 6.4 Stress invariants

Run randomized operation scripts with a checker model:

- many physical-page maps/unmaps;
- interleaved fences;
- descriptor mutations;
- small copies;
- cache-attribute transitions;
- queue waits;
- resource destruction.

At every checkpoint compare canonical memory and event order. Use random seeds recorded in artifacts; every random test must be replayable.

---

## 7. Shader and wave truth-table strategy

Shader tests should be generated as microkernels that write numeric/bit patterns to buffers. Each test must state whether expected results are exact, tolerance-based, or reference-derived.

### 7.1 Wave-width and lane identity

| Case | Required result |
| --- | --- |
| lane-count query | guest width 32 or 64, independent of host width |
| lane index query | contiguous logical index matching guest numbering |
| low/high half separation | wave64 halves map correctly to host 32-lane implementation |
| inactive lanes | excluded from ballots/reductions and side effects |
| lane crossing | operations documented as half-local cannot cross lanes 31/32 |
| threadgroup 31/32/33/63/64/65/128 | wave formation and group IDs correct |

### 7.2 Ballot and mask operations

Use controlled branch masks:

- all active;
- no active lanes where legal;
- lane 0 only;
- lane 31 only;
- lane 32 only;
- lane 63 only;
- odd/even lanes;
- divergent nested branches;
- helper lanes in pixel shaders.

Compare full bitmasks exactly. For wave64, ensure bit order and half composition are correct.

### 7.3 Reductions and first-active-lane operations

Test addition, multiplication, min/max, bitwise operations, and first-active-lane selection using values that reveal ordering, signedness, and inactive-lane inclusion. Include NaN and signed-zero operands where floating-point reductions exist.

### 7.4 Permutes and byte/word movement

Cover:

- half-local permutes;
- full-wave permutes if supported;
- rotate patterns crossing half boundaries;
- byte permutes with duplicate destination bytes;
- overlapping source/destination patterns;
- inactive source lanes;
- uniform versus lane-varying indices.

Duplicate or undefined cases require reference hardware or an implementation-defined invariant, not invented exact values.

### 7.5 Divergence and reconvergence

Generate control flow with:

- uniform scalar branches;
- lane-dependent branches;
- nested divergent branches;
- nonuniform loop trip counts;
- early returns;
- cross-lane operations inside and after divergence;
- threadgroup barriers in uniform control flow;
- barriers that cannot be legally translated directly.

Pass criteria include correct outputs, no host deadlock, and explicit classification when the translated shader uses a conservative fallback.

### 7.6 Groupshared memory and atomics

- initialize/write/read in same wave and across waves in a threadgroup;
- producer/consumer patterns across different waves;
- bank-conflict-shaped patterns;
- atomic add/min/max/exchange/compare-exchange;
- mixed 32/64-bit widths where supported;
- append/consume counters;
- ordered operations with strict ordering requirements.

Expected aggregate results must be exact even if individual operation ordering is implementation-defined.

### 7.7 Pixel quads, derivatives, and helper lanes

Test derivative output at:

- interior quads;
- triangle edges;
- discard boundaries;
- multisample pixels;
- quad-aligned coordinate discontinuities.

Validate that helper lanes affect derivatives but not final color stores.

### 7.8 Numeric truth tables

At minimum cover:

- integer overflow wraparound;
- signed/unsigned division edge behavior where defined;
- floating add/mul/FMA contraction;
- rounding and conversion;
- denormal input/output;
- signed zero;
- NaN propagation;
- min/max with NaN;
- reciprocal, reciprocal square root, log/exp/trig approximations;
- half-precision packing/conversion;
- typed-load/store conversion;
- floating exceptions in masked and strict modes.

Do not use one global epsilon. Exact operations require bit equality; approximation operations require error bounds or reference-generated tables.

### 7.9 Memory and cache-control operations

- scalar versus vector memory loads;
- flat/global/scratch spaces;
- buffer/image/typed formats;
- out-of-range behavior per contract;
- cache-policy bits as conservative stronger coherence;
- memory-return dependency ordering;
- atomics under contention.

### 7.10 Stage-interface truth tests

- vertex input fetch conversion;
- inter-stage parameter packing/interpolation;
- unused-output deletion semantics;
- render-target/depth/coverage exports;
- mesh/amplification payload and limits;
- compute thread/group ID mapping.

---

## 8. GPU command, texture, and presentation regression matrix

### 8.1 Command-list and queue semantics

- record/reset/reuse legal sequences;
- simultaneous recording on independent allocators where legal;
- submission order across frames;
- command lists with no work, only barriers, only copies, only fences;
- hidden parallelism disabled/enabled modes;
- queue thread-safety requirements.

### 8.2 Descriptor mutation matrix

- write descriptor immediately before draw;
- overwrite descriptor between two draws in one list;
- overwrite after submission but before execution;
- copy heap ranges as raw bytes;
- wide vector-style writes;
- out-of-range and null descriptors;
- computed indexing;
- sampler comparison/noncomparison mismatch.

Strict validation should catch illegal mutation timing; faithful mode should contain/report resulting faults.

### 8.3 Indirect execution matrix

- CPU-written and GPU-written argument buffers;
- draw, indexed draw, dispatch, constants, descriptors;
- zero count, count one, count max, stride variations;
- culling/compaction before execution;
- malformed count/arguments;
- GPU update while execution is pending;
- unsupported signature rejection.

### 8.4 Copies, clears, and aliasing

- overlapping copies;
- buffer-to-texture and texture-to-buffer pitches;
- subresource/array/mip copies;
- depth/stencil planes;
- block-compressed dimensions;
- fast clear then partial write;
- discard and undefined contents;
- aliased transient resources separated by correct barriers.

### 8.5 Texture layout golden suite

Generate position-coded inputs. Include:

- block sizes and swizzle families;
- pipe-XOR variants for both console models;
- mip tail at smallest offsets and mip 0 at largest offset;
- array of mip chains;
- volume textures;
- BC1-BC7;
- depth/stencil;
- multisample if supported;
- odd dimensions;
- compressed metadata planes.

Compare canonical unpacked texels exactly. Store failure output with coordinate, byte offset, mip, slice, and expected/actual values.

### 8.6 Presentation and frame scheduling

- present planes independently and together;
- immediate vs interval-aligned present;
- frame interval changes;
- frame-event scheduling offsets;
- token/statistic monotonicity;
- dynamic resolution resize boundaries;
- injected CPU/GPU jitter;
- lifecycle invalidation of frame state;
- forced device loss/recovery behavior.

### 8.7 Host-backend differential testing

When multiple host backends or host GPUs exist, run the same workload and compare canonical outputs. Differences must be resolved into one of:

- emulator semantic bug;
- host capability limitation;
- implementation-defined behavior;
- numeric tolerance with documented reason;
- incorrect test oracle.

Do not select whichever output looks better as the golden.

---

## 9. Raytracing regression matrix

### 9.1 Acceleration-structure construction

- single triangle, shared-edge pair, coplanar triangles, long thin triangles, deep hierarchy;
- rotated/scaled/mirrored instances;
- instance masks and contribution-to-hit-group index;
- full build, update/refit, compaction;
- batched builds with unique scratch;
- negative overlapping scratch;
- prebuild-info mismatch;
- missing or mutated vertex/index input.

### 9.2 Shader binding table and pipeline tests

- table base/stride alignment;
- local record payload preservation;
- hit/miss/closest-hit/any-hit flow;
- zero dispatch dimensions;
- maximum recursion/payload/attribute configuration;
- invalid shader identifier handling;
- serialized/offline artifact version mismatch;
- unsupported callable table use.

### 9.3 Result comparison

Compare at least:

- hit/miss status;
- primitive/geometry/instance identity;
- hit distance within tolerance;
- barycentrics;
- transform correctness;
- ordering-insensitive any-hit aggregate counts.

Exact edge-tie behavior may require reference hardware. Tests should distinguish semantic mismatch from legitimate implementation-defined tie ordering.

### 9.4 Memory-failure amplification

Because BVH graphs amplify missing-memory errors, include explicit missing-page and late-write tests:

- zero-filled BVH node detection;
- SBT page missing;
- instance descriptor missing;
- vertex buffer late write before rehydration;
- scratch reused before retirement.

The correct result is a correctness fault or validated rejection, never wild host GPU execution.

---

## 10. DirectStorage and file-system regression matrix

### 10.1 Queue semantics

- auto-submit strictly beyond half capacity;
- exactly half does not auto-submit;
- explicit submit boundaries;
- full-ring back-pressure;
- auto-submit-disabled stall behavior;
- notification entries consuming slots;
- per-queue FIFO under reversed worker completion;
- cross-queue independence.

### 10.2 Error and cancellation states

Use deterministic fault injection at open/read/decompress/writeback/notification stages. Validate:

- error-as-completion ordering;
- first-failure reporting;
- error record retrieval/reset;
- cancellation tag mask/value matching;
- cancellation in each pipeline state;
- poisoned-output contract;
- lifetime until completion.

### 10.3 Codec and memory tests

- RFC 1950 zlib vectors: stored, fixed, dynamic, long-distance matches, truncation, checksum corruption;
- unsupported codec explicit failure;
- unaligned uncompressed reads;
- compressed 16-byte alignment rules;
- physical-page scatter/gather;
- destination outside requested bytes unchanged;
- huge request boundaries;
- file close drain.

### 10.4 File-system backing modes

Run identical semantic tests over loose files, emulator archive abstraction, and synthetic slow/failing media. Label performance by backing mode.

---

## 11. Lifecycle and system-runtime regression matrix

### 11.1 State machine truth tests

Cover all legal transitions and illegal attempts:

```text
Running -> Constrained -> Running
Running -> Suspending -> Suspended -> Resuming -> Running
Running|Constrained -> Suspending -> Terminating
Suspending -> Terminating due to timeout
Any state -> Terminating
```

Each subsystem must receive ordered transition notifications. Assertions should include callback count/order, state visibility to guest APIs, and rejection of work during invalid states.

### 11.2 Cross-subsystem suspend storms

Inject suspension while:

- rendering continuously;
- shader translation is in progress;
- DirectStorage batches are in flight;
- audio streams are active;
- network requests are active;
- input devices disconnect/reconnect;
- a save operation is in progress;
- an exception occurs;
- memory pressure is high.

Resume and verify object generations, time domains, memory contents, and clean failure behavior.

### 11.3 Runtime initialization/object tests

- initialize/uninitialize balanced and unbalanced;
- incompatible versions/options;
- use before initialization;
- use while suspended;
- object leak at final uninitialize;
- stale handle after terminal uninitialize;
- cross-generation handle rejection.

### 11.4 Input/audio/network tests

- timestamped input stream ordering and device generations;
- focus/background input policy;
- audio endpoint invalidation and recreation;
- no accumulated audio backlog after suspension;
- network initialization delay and reset;
- security/API use before initialization;
- abort/cleanup of in-flight networking;
- socket/kernel-memory budget pressure.

### 11.5 Crash/exception tests

- vectored/frame/unhandled dispatch order;
- C++ exception unwinding;
- worker-thread faults;
- crash while heap corrupted;
- crash during suspend;
- helper-process failure;
- registered crash attachments missing/open/present;
- host bad-pointer containment in HLE boundaries.

Artifacts must capture guest, not merely host, context and identity.

---

## 12. Fault-injection catalog

Fault injection should be centralized and reproducible. A fault definition includes trigger point, probability or deterministic schedule, duration, seed, subsystem, and expected classification.

| Fault family | Examples | Required emulator behavior |
| --- | --- | --- |
| Input corruption | malformed PE/package/config/shader/container | safe parse rejection with context |
| Missing content | absent file/chunk/resource/config/symbol | correct API error or load failure |
| Memory faults | unmapped page, protection fault, missing page, torn alias write | guest fault/error; no host crash |
| Allocation pressure | partition, bandwidth class, contiguous page, kernel-object quota exhaustion | correct failure and accounting |
| Synchronization faults | unsignaled fence, circular wait, timeout, wait-chain cycle | classify and contain; no indefinite deadlock |
| Command corruption | invalid opcode/length/descriptor/root state | validation rejection or controlled guest-compatible fault |
| Shader faults | infinite loop, invalid memory, unsupported instruction, divergence edge | watchdog/fallback/explicit unsupported result |
| RT faults | invalid BVH/SBT/scratch/instance memory | reject before wild host access |
| Storage faults | EOF, host I/O error, corrupt stream, slow media, cancellation race | deterministic asynchronous error/order |
| Lifecycle faults | suspend timeout, object use while suspended, resume race | correct state/error and artifact |
| Service faults | network down, delayed initialization, account absent, entitlement absent | deterministic title-visible behavior |
| Host faults | GPU device loss, out of host memory, driver crash, worker failure | isolate from guest semantics; recover or terminate cleanly |
| Harness faults | corrupted fixture, bad golden, dead oracle | invalidate run, never report as emulator regression |

Negative tests should verify both strict-validation behavior and faithful-hardware behavior when those intentionally differ. The mode must be recorded in every result.

---

## 13. Test harness architecture

### 13.1 Components

A practical harness needs these independent components:

1. **Fixture generator** — deterministic memory, texture, compressed-stream, package, and network fixtures.
2. **Guest microdriver runner** — executes small synthetic guest programs or direct API scripts.
3. **Independent oracle library** — CPU implementations of layout, compression, memory, wave arithmetic, and queue ordering.
4. **Deterministic scheduler** — controls thread interleaving, queue completion, storage completion, and injected delays.
5. **Randomized stress scheduler** — replays seeds and records exact operation sequences.
6. **Fault injector** — structured per-subsystem failure insertion.
7. **Readback/verifier** — canonical byte/state comparisons independent of presentation.
8. **Trace recorder** — causally ordered events with sequence IDs and memory/fence identities.
9. **Golden registry** — versioned metadata, oracle classification, acquisition provenance, and comparison rules.
10. **Artifact writer** — machine-readable result plus human-readable first-pass diagnosis.

### 13.2 Artifact schema

Every test artifact should contain:

- test ID and semantic invariant IDs;
- emulator commit/version and feature flags;
- host CPU/GPU/driver/backend and capability probe;
- guest console-model/memory-mode configuration;
- input fixture hash and random seed;
- scenario transcript or operation sequence;
- expected-oracle classification;
- result status and exact mismatches;
- timing/counter summary;
- crash/hang artifacts when relevant;
- strictness/faithfulness mode.

### 13.3 Replay determinism

For each randomized or concurrent test, record:

- operation sequence seed;
- scheduler seed;
- injected fault seed;
- relevant host timing configuration;
- external service simulation state.

A failure must be replayable locally. If exact replay is impossible, the test is a stress probe rather than a deterministic regression gate and must be labeled as such.

---

## 14. Regression promotion workflow

Use this workflow whenever a bug is found in a complex title or manual test:

1. **Capture the failure** with package/build identity, trace, memory state, host environment, and reproduction steps.
2. **Classify the symptom**: wrong bytes, wrong order, wrong image, crash, hang, performance, missing feature, environment/test failure.
3. **Reduce to the smallest legal scenario** preserving the failure. Remove unrelated rendering/content.
4. **Identify the violated invariant** and assign one or more invariant IDs.
5. **Determine the oracle**: architectural exact, tolerance, reference hardware, implementation-defined, or negative.
6. **Write an independent microtest** rather than copying the whole game scenario.
7. **Add negative and boundary variants** around the original trigger.
8. **Fix the implementation**, then verify the microtest, original scenario, related stress test, and host-backend matrix.
9. **Promote the test permanently** into the correct continuous-integration tier.
10. **Document unavoidable residual differences** as known approximations rather than deleting the test.

If a failure cannot be reduced to any existing invariant, the invariant model is incomplete. Add a new invariant or document why the behavior is genuinely emergent.

---

## 15. Continuous-integration tiers

### 15.1 Pre-merge fast gate — target under 15 minutes

Must run on every change:

- parser/decoder unit tests;
- memory and fence core microtests;
- shader truth-table core subset;
- descriptor mutation subset;
- texture layout core formats;
- DirectStorage FIFO/error core;
- lifecycle state-machine core;
- crash/exception basic tests;
- malformed-input fuzz seeds;
- host self-tests.

Any failure blocks merge.

### 15.2 Nightly full correctness gate

Adds:

- full shader truth tables including wave64;
- full texture layout matrix;
- RT matrix;
- DirectStorage cancellation/physical pages/codec matrix;
- lifecycle suspend storms;
- memory-pressure and fragmentation stress;
- command/indirect/copy/enhanced-barrier matrix;
- randomized invariant stress with fixed seeds;
- multi-backend differential tests where hardware exists.

### 15.3 Weekly/reference gate

Adds:

- reference-hardware comparisons for approved synthetic fixtures;
- long endurance runs;
- rare console-mode and memory-mode combinations;
- broad host GPU/driver matrix;
- numeric and edge-case goldens requiring hardware.

### 15.4 Performance gate

Run on controlled hardware with stable power/driver settings. Track trends for:

- boot/package ingestion time;
- shader translation time and cache hit rate;
- texture detile/upload bandwidth;
- command translation CPU cost;
- fence/wait overhead;
- DirectStorage requests/sec and CPU per request;
- decompression throughput;
- memory footprint;
- frame latency and host GPU idle gaps.

A performance regression is not automatically a correctness failure, but large unexplained changes require investigation because they often signal hidden synchronization or serialization changes.

### 15.5 Release gate

Before a compatibility claim is made:

- all correctness gates pass;
- no unresolved crash/hang in the mandatory matrix;
- unsupported features produce explicit diagnostics;
- known approximations are documented;
- performance baselines are recorded;
- artifacts are reproducible;
- golden provenance is reviewed.

---

## 16. Environment and compatibility matrix

Do not multiply the matrix blindly. Select dimensions with independent semantic effect.

### Core dimensions

- console model: larger vs smaller memory/performance configuration;
- memory mode: standard vs advanced;
- host backend and host GPU architecture;
- host driver version family;
- strict-validation vs faithful-hardware mode;
- synchronous vs asynchronous shader translation;
- low-memory vs normal-memory host pressure;
- offline vs simulated-service environment;
- clean profile vs reuse of caches/snapshots.

### Rotating dimensions

- language/locale;
- input device type/count;
- audio endpoint configuration;
- storage backing mode;
- package installation state;
- network initialization delay/service outage;
- refresh-rate/present mode;
- shader cache cold/warm/corrupt.

Record the exact matrix cell in artifacts. A pass on one host backend is not evidence for all host backends.

---

## 17. Flake, quarantine, and failure policy

### 17.1 Flake classification

When a test fails intermittently, classify it before retrying:

- product race;
- test race;
- oracle ambiguity;
- host instability;
- timing-sensitive but valid implementation-defined behavior;
- hardware/driver issue;
- harness corruption.

Retries may help diagnosis but must never convert a real intermittent failure into a pass.

### 17.2 Quarantine rules

A test may be quarantined only if:

- the failure is understood and tracked;
- the test is non-deterministic by design or depends on unavailable hardware;
- the affected invariant is covered by another active test;
- a maximum quarantine lifetime and owner are recorded.

Do not quarantine a deterministic failure merely because it is inconvenient. Either fix the implementation, correct the oracle, or mark the feature unsupported.

### 17.3 Failure reporting

A high-quality failure report answers:

- what invariant failed;
- expected versus actual state;
- first divergent event/byte, not only final outcome;
- which input seed and host environment;
- whether strict or faithful mode was active;
- whether it reproduced under deterministic replay;
- whether it is a correctness, performance, environment, or harness failure.

---

## 18. Minimum viable regression suite

If resources are extremely limited, implement these first:

1. PE/import/config parser positive and malformed suite.
2. Memory alias/reserved-range/scatter/protection/accounting suite.
3. Fence visibility and cross-queue producer/consumer suite.
4. Enhanced-barrier and descriptor write-to-use matrices.
5. Wave32/wave64 ballot/reduction/permute truth tables.
6. Divergence, LDS atomics, derivatives, numeric core microkernels.
7. Texture swizzle/mip/array/BC byte-exact suite.
8. ExecuteIndirect CPU/GPU argument suite.
9. DirectStorage batching/FIFO/error/cancellation suite.
10. Lifecycle suspend/resume invalidation suite.
11. Exception dispatch/crash artifact suite.
12. GPU hang containment and fence-watchdog negative suite.
13. One end-to-end render-while-streaming integration scenario.
14. One suspend-during-streaming-and-networking integration scenario.
15. Golden-registry and artifact infrastructure.

Everything else expands from these foundations.

---

## 19. Success criteria

The regression system is healthy when:

- most bugs are caught below the integration layer;
- failures identify first divergence in bytes/events/state;
- randomized failures are replayable;
- goldens have provenance and oracle classifications;
- strict and faithful modes are both intentional;
- unsupported features fail clearly;
- performance changes cannot silently alter semantic results;
- full-game defects are consistently reduced into durable microtests;
- reference hardware is used to resolve unknowns, not to generate unexamined magic snapshots;
- test count growth is driven by invariant coverage rather than by accumulating unminimized title scenarios.

The ultimate goal is a suite where a developer can change memory translation, shader lowering, host backend, synchronization implementation, or storage backend and receive a precise answer to the question: **which title-visible semantic contract changed, where, and why?**
