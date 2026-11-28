# Performance Model

Performance work is meaningful only when correctness mode, host configuration, cache state, memory pressure, and frame content are controlled. This document defines the bottleneck taxonomy and measurement method.

## 1. Performance goals and non-goals

Primary goals:

1. preserve correctness invariants while reducing latency and stalls;
2. achieve stable frame pacing on NVIDIA Windows hosts;
3. make bottlenecks attributable to a subsystem;
4. distinguish base rendering performance from DLSS/FG-enhanced output.

Non-goals:

- matching Xbox silicon bandwidth or latency exactly;
- using frame generation to hide base render cost;
- treating one scene or one run as representative;
- optimizing by silently dropping title-visible work.

## 2. High-level frame cost equation

Model each frame as:

```text
T_frame =
  T_title_cpu
+ T_hle
+ T_command_translate
+ T_shader_translate_or_cache
+ T_descriptor_sync
+ T_texture_dirty_scan
+ T_detile_decompress
+ T_upload_copy_cpu
+ T_submission_cpu
+ T_host_gpu_render
+ T_memory_copyback_or_settle
+ T_residency_eviction
+ T_storage_io_decompress
+ T_present_framegen
+ stalls(ordering, fences, synchronous waits, resource creation)
```

These are not independent additive lanes: work can overlap. Measure both wall time and critical-path time.

## 3. Bottleneck taxonomy

### 3.1 Submission and synchronization bottlenecks

**Mechanisms.**

- synchronous wait after every submission;
- present-forced flushes;
- fence/event round trips;
- serialized host queue use;
- split-wait or late-settle logic;
- copy-back of GPU-written memory before fences/present.

**Metrics.**

- submissions/frame, lists/frame, commands/list;
- CPU time in record/translate/submit/wait;
- host queue idle time between submissions;
- fence wait latency distribution;
- number of forced flushes/present;
- late-submission in-flight count and settle cost.

**Experiments.**

- synchronous vs pipelined submission with identical correctness checks;
- split waits on/off;
- forced present flush policy variants;
- controlled fake GPU workload to separate CPU and GPU cost.

### 3.2 Descriptor synchronization and binding

**Mechanisms.**

- scanning write-watch pages;
- copying changed descriptor slots;
- decoding/creating host descriptors;
- dynamic table allocation;
- texture upload queues hidden in descriptor processing;
- heap mirroring worker contention.

**Metrics.**

- title heap slots, changed slots/frame, bytes scanned/frame;
- host writes/frame by descriptor type;
- dynamic tables requested/allocated/refused;
- heap occupancy, null-clamped accesses, remap hits/misses;
- time in pre-submit heap sync and async worker queue depth.

**Experiments.**

- exact write-watch vs hook-assisted vector-store detection;
- direct mirror vs slot remap/multi-bank;
- dynamic slot pool sizes;
- synchronous vs asynchronous pre-submit sync.

### 3.3 Shader translation and pipeline creation

**Mechanisms.**

- first-use GFX10 decode/translation;
- wave64 strategy retries;
- DXIL validation/driver compilation;
- pipeline variant generation per render-target formats;
- background driver compilation.

**Metrics.**

- cold/warm pipeline creation time;
- translation time per stage and total bytes;
- strategy distribution: direct/exact/paired/approximate/refused;
- cache hit rate and cache-key mismatch causes;
- driver background compile CPU time;
- frame-time spikes correlated with first use.

**Experiments.**

- cold cache, warm cache, prewarmed cache;
- optimization pass matrix;
- wave policy matrix with correctness labels;
- background D3D12 compilation on/off (diagnostic only);
- pipeline creation at load vs first use.

### 3.4 Texture detection, detiling, and upload

**Mechanisms.**

- write-watch scanning or full-content hashes;
- whole-texture refresh instead of dirty regions;
- CPU SIMD detile;
- GPU detile shader;
- staging allocation/copy;
- repeated upload of unchanged textures;
- texture readback/copy-back.

**Metrics.**

- bytes hashed/scanned per frame;
- dirty bytes vs uploaded bytes ratio;
- textures changed/uploaded per frame;
- CPU detile GB/s and worker utilization;
- GPU detile cost;
- staging bytes allocated/reused;
- upload bytes/frame and copy count/frame.

**Experiments.**

- CPU vs GPU detiling;
- whole-texture vs subresource/page dirty upload;
- hash cadence vs write-watch exactness;
- staging pool reuse vs allocate-per-upload;
- plane 0 baseline vs full-plane correctness build.

### 3.5 Memory reconstruction, copy-back, and residency

**Mechanisms.**

- shadow copies for buffers;
- dynamic raw-memory directory updates;
- page fault readback/repair;
- copy-back of GPU-written memory;
- eviction under VRAM pressure;
- physical-page lazy materialization.

**Metrics.**

- pages/copies/arena bytes tracked;
- directory update bytes/frame;
- fault count and bytes repaired late;
- copy-back bytes/frame;
- shadow memory total;
- local/nonlocal DXGI budget/usage;
- evictions/frame and reupload cost after eviction.

**Experiments.**

- lazy chunks on/off;
- memory pressure at controlled budget levels;
- eviction enabled/disabled where safe;
- copy-back synchronous vs deferred;
- arena sizing variants.

### 3.6 Ray tracing / BVH / traversal

**Mechanisms.**

- BVH validation/rebuild/conversion;
- memory directory maintenance;
- fault-mediated reconstruction;
- wave64 traversal emulation;
- skipped RT pipelines or empty-structure approximations.

**Metrics.**

- BVH build/validation time and bytes;
- traversal shader time by pass;
- page faults/missing nodes;
- exact/approximate/refused RT shader count;
- TDR/device-lost events;
- visual difference vs RT-off/reference.

**Experiments.**

- RT off, exact-only RT, approximate RT;
- bounds validation levels;
- builder fences on/off;
- page preloading vs fault repair.

### 3.7 Storage/decompression

**Mechanisms.**

- file I/O latency/throughput;
- zlib/BCPack/software decompression;
- worker scheduling;
- destination memory invalidation;
- texture upload downstream of streamed pages.

**Metrics.**

- requests/frame, bytes/request distribution;
- compressed/uncompressed throughput;
- worker utilization and queue latency;
- completion-order stalls;
- downstream texture invalidation bytes.

**Experiments.**

- small vs large request mixes;
- weighted priority variants;
- synchronous small reads vs batched pipeline;
- CPU affinity of decompression workers.

### 3.8 Presentation, DLSS, frame generation

**Mechanisms.**

- final-image resolve/copy;
- host swapchain latency/vsync;
- DLSS SR dispatch cost;
- frame generation cost/latency;
- incorrect camera/MV inputs causing visual but not necessarily measured cost changes.

**Rules.**

- always report base rendering and DLSS/FG separately;
- never compare DLSS-on emulator output to native Xbox output for performance claims;
- measure input-to-photon or at least frame-event latency when Reflex/FG is active.

## 4. Measurement methodology

### 4.1 Required run metadata

Every benchmark record must include:

- emulator source commit and dirty-diff hash;
- binary hash/build features;
- title build/config hash;
- scene/save/replay identifier;
- exact correctness/performance environment variables;
- shader/pipeline cache state before run;
- GPU model/driver/OS;
- display mode/vsync/frame cap;
- DLSS/FG/Reflex state;
- memory-pressure configuration;
- start/end timestamps and frame IDs.

### 4.2 Frame metrics

Collect at minimum:

- frame wall time percentiles: mean, p50/p90/p95/p99/max;
- CPU frame time by subsystem;
- host GPU time by queue/pass where possible;
- submission-to-completion latency;
- present interval and frame-event latency;
- memory bytes uploaded/downloaded/decompressed;
- cache hits/misses and translation stalls;
- correctness-mode counters: dropped commands, approximate shaders, missing pages, null slots.

### 4.3 Experiment isolation

Change one variable at a time. Required control design:

| Variable | Fixed controls |
|---|---|
| submission policy | same shader cache, same scene, same texture policy |
| shader policy | same cache state or cold/warm explicitly controlled |
| texture policy | same residency budget and submission policy |
| DLSS/FG | same base rendering config, report separately |
| memory chunking | same VRAM budget and workload |
| driver/API feature | same binary/cache keys invalidated deliberately |

Use replayable captures whenever possible. Live gameplay input is not a benchmark.

## 5. Cache and warm-up model

Define cache states precisely:

1. **cold** — no shader/pipeline/layout cache entries;
2. **seeded** — cache generated by another machine/run but compatible;
3. **warm exact** — all entries generated by same binary/config/host;
4. **steady** — no first-use translation during measured frames;
5. **invalidated** — cache exists but keys intentionally mismatched.

For user experience, measure both cold-start and steady-state. For optimization comparisons, prefer steady-state unless the feature under test is translation/caching itself.

Pipeline cache keys must include host probe and translation environment. A warm cache that silently reuses incompatible shaders is a correctness bug, not a performance win.

## 6. Memory accounting

Report memory in separate buckets:

```text
host RAM:
  title virtual/physical backing
  write-watch/journal metadata
  shadow CPU copies
  texture staging
  decompression/worker buffers
  descriptor metadata/remap tables
  shader/cache memory

host VRAM:
  ordinary resources
  upload shadows
  texture host copies
  RT/scratch/arena copies
  descriptor heaps/root tables
  swapchain/present/DLSS surfaces

unattributed/driver:
  driver allocations, fragmentation, internal cache
```

Track both allocated and resident memory. DXGI local/nonlocal telemetry is host truth, not Xbox truth; use it for host pressure decisions only.

## 7. Performance anti-patterns

1. **Silent dropping as optimization.** Dropping indirect commands, RT programs, texture planes, or wave64 work may raise FPS but invalidates performance claims.
2. **FG-first benchmarking.** Frame generation multiplies output frames without reducing base simulation/render cost.
3. **Whole-frame averages only.** Spikes from shader translation, texture streaming, or eviction define user experience.
4. **Dirty-tree comparisons.** Source and binary mismatch make results unreproducible.
5. **Unlabeled approximate wave modes.** Approximate shaders can reduce cost by changing semantics.
6. **Ignoring driver compilation.** D3D12/driver background compile can dominate minutes after cache load.
7. **Ignoring memory copies.** CPU-side translational overhead often hides in upload/download/settle paths rather than command translation.
8. **Confusing host queue idle with low GPU cost.** It can indicate starvation from CPU synchronization instead.

## 8. Optimization priority model

Rank work by:

```text
score = user-visible frame-time reduction
      × probability of success
      × correctness-preservation confidence
      / implementation risk
```

1. asynchronous but correctness-preserving submission;
2. descriptor dirty-scan/write reduction and dynamic slot management;
3. texture dirty-region upload and conversion parallelism;
4. shader translation warm cache correctness and parallelization;
5. memory copy-back avoidance for memory never title-visible;
6. RT exact validation without frame-late reconstruction;
7. eviction policy that avoids reupload storms;
8. present pipeline latency reduction after base correctness is stable.

## 9. Minimum benchmark suite

- synthetic empty frame/present loop;
- CPU-only HLE/import stress;
- command-list record/submit scaling;
- descriptor churn scaling;
- texture streaming/detile scaling;
- shader translation cold/warm scaling;
- wave64 conformance/performance kernels;
- memory remap/copy-back stress;
- RT validation/traversal stress;
- DirectStorage batching mix;
- representative captured game scenes, each with fixed camera/replay input.

Every optimization must report correctness counters beside frame time. A result is valid only if the exactness mode is unchanged or any approximation is explicitly part of the experiment.
