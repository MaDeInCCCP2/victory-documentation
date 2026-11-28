# Emulator storage architecture

## 1. Architectural goals

Preserve title-visible semantics:

- per-queue FIFO completion even with parallel execution;
- queue capacity/back-pressure and explicit submission boundaries;
- priority behavior and real-time low-latency behavior;
- status/fence/event notification placement;
- error-as-completion and cumulative first-error records;
- best-effort cancellation without retroactivity;
- file/queue close draining;
- virtual-memory and 64 KiB physical-page source/destination forms;
- exact output bytes for compression and shuffle transforms.

Exploit the host:

- asynchronous NVMe I/O with deep queues;
- reused/registered buffers;
- parallel CPU decompression;
- optional GPU decompression/upload;
- optional bandwidth shaping for Xbox-like timing.

Do not expose host DirectStorage or host filesystem quirks directly.

## 2. Process structure

```text
title thread(s)
  -> COM API frontend
    -> queue rings and validation
    -> submission scheduler
      -> storage backend (host async I/O)
      -> decode workers / GPU decode jobs
      -> optional memory-move/upload stage
    -> per-queue ordered reaper
      -> status arrays / virtual fences / events
```

Suggested major objects:

- `XboxStorageFactory` — singleton service, debug flags, stats, staging budget;
- `XboxStorageFile` — virtual path resolution, host file handle lifetime, metadata name;
- `XboxStorageQueue` — ring, producer state, submission state, cancellation state, close state;
- `QueueEntry` — tagged union for read/status/fence/event;
- `IoScheduler` — cross-queue byte-weighted selection;
- `StorageBackend` — IOCP/io_uring/thread-pool abstraction;
- `DecodeEngine` — CPU codec pool plus optional GPU implementations;
- `MemoryRouter` — guest virtual and physical-page translation;
- `CompletionReaper` — strictly ordered per queue.

## 3. Queue ring design

Use fixed-capacity rings indexed by monotonically increasing sequence numbers rather than moving entries. Each slot needs at least:

- entry type;
- copied request or notification payload;
- enqueue sequence;
- submit generation;
- state (`free`, `pending`, `submitted`, `reading`, `ready_decode`, `decoding`, `ready_write`, `writing`, `complete`, `error`, `cancelled`);
- bytes charged against priority scheduling;
- diagnostic name pointer or copied stable metadata;
- cancellation match state;
- dependency/work handles.

A small mutex per queue is acceptable initially. The ring fast path can later use a producer mutex plus atomic indices, but semantic behavior matters more than lock-free cleverness. `Enqueue` copies the request exactly as Xbox does. The caller-provided `DSTORAGE_REQUEST` must not be retained.

`Submit` records the current enqueue sequence as the new submission horizon. Auto-submit occurs around the half-capacity pending-entry threshold; because the corpus contradicts itself on `>= half` versus `> half`, implement both modes and default to `>= half` so a title cannot stall merely because exactly half is pending. With auto-submit disabled, a full enqueue waits for an explicit submit from another thread. Implement that with a condition variable for host practicality but preserve the externally visible stall.

`Close` blocks until all existing enqueued entries complete/fail, then suppresses further completion. New enqueue behavior after close should follow the reference/sample: fail or reject consistently rather than corrupting ring state.

## 4. Scheduler

The scheduler should select submitted, not-yet-started work across queues. Use bytes as the weighting unit. Maintain per-class deficit counters approximating high:normal:low at 100:10:1. Real-time queues are high-weight but additionally wake workers immediately rather than waiting for pipeline heartbeat.

Implementation detail:

- choose work in small batches to amortize locking;
- cap per-host-operation size if beneficial, but retain the original queue-entry completion;
- avoid starvation when low-priority queues contain very large requests;
- count actual expanded read bytes when modeling Xbox bandwidth shaping;
- expose scheduler decisions in tracing because priority bugs are otherwise hard to diagnose.

Do not enforce strict FIFO execution. Only completion visibility is FIFO.

## 5. Storage backends

### Baseline portable backend

Use asynchronous host file I/O:

- Windows: IOCP with overlapped reads, completion ports, and reused buffers;
- Linux: io_uring where available, otherwise a bounded pread worker pool;
- memory sources: no file operation, directly enter decode/copy stage.

A worker pool fallback is valid for correctness but will not hit high-rate small-I/O targets. Keep it as a deterministic/debug backend.

### Optional host acceleration

Host PC DirectStorage can accelerate uncompressed file-to-memory or file-to-GPU-resource operations, but it cannot be the whole implementation:

- Xbox uses physical-page arrays and Xbox-specific priorities/errors;
- Xbox compression codecs include BCPack and zlib chaining not represented by standard PC GDeflate;
- host notification ordering may not match;
- host file handles do not understand emulator virtual packaging;
- title memory may not be directly representable as the exact host destination type expected by PC DirectStorage.

Therefore treat host DirectStorage as a fast path inside `StorageBackend`, not as the public Xbox API implementation.

### Registered/reused memory

Xbox titles do not register buffers explicitly. The platform owns that cost internally. On the host, registration/pinning is expensive, so the emulator should use long-lived arenas:

- compressed-read staging arenas;
- virtual destination mappings;
- physical-page backing memory already owned by the memory emulator;
- optional GPU upload buffers.

When host APIs require registration, register these long-lived arenas once. Avoid per-request allocation in steady state. Track memory lifetime through queue completion, not merely host I/O completion.

## 6. Memory translation and physical pages

The XMem layer must expose a stable translation service:

```text
guest virtual address -> host writable span
64 KiB physical page number + offset -> host writable span
```

Destination page arrays can be non-contiguous. Reads/decode output must use scatter/gather segmentation at page boundaries. Do not linearize into a contiguous buffer unless measurement proves the copy cost worthwhile; correctness and allocation behavior suffer.

The same service must synchronize with memory protection, cache emulation, and GPU visibility:

1. before write, ensure pages are resident/writable;
2. after write, invalidate any host-side cached translation;
3. if memory backs a GPU texture, enqueue any required upload/detile operation before signaling completion;
4. retain pages until the completion point passes, not just until codec workers finish.

Source physical pages must be snapshotted or protected if mutation during read can cause host faults. Xbox does not specify snapshot semantics; simplest correct behavior is direct reads plus undefined behavior on concurrent mutation, consistent with normal asynchronous storage expectations.

## 7. Compression pipeline

Represent decompression as a composable typed pipeline:

```text
input bytes
  -> optional RFC1950 zlib stage (produces IntermediateSize)
  -> optional BCPack stage (produces UncompressedSize/DestinationSize)
  -> optional shuffle stage
  -> destination scatter-write
```

Each stage should support independent tests. Validation checks:

- compressed source alignment;
- sizes monotonic in the required direction;
- exact consumed input and produced output sizes;
- mode-compatible destination multiples;
- intermediate size consistency;
- no reserved option bits.

Use a capability table:

| Codec | Initial status | Notes |
|---|---|---|
| pass-through/copy | implement first | includes memory-to-memory DMA semantics |
| RFC 1950 zlib | implement early | validate zlib wrapper, not just raw deflate |
| BCPack BC1-BC7 | blocked/proprietary | require licensed spec or clean-room vectors |
| shuffle modes | implement only from exact documented transforms | validate against fixtures |
| host GDeflate | optional host-only acceleration | not an Xbox MDU codec |

A missing BCPack implementation must produce explicit unsupported-codec telemetry. Silent pass-through creates misleading rendering bugs that look like GPU emulation failures.

## 8. GPU integration

Xbox unified memory means DirectStorage writes can be consumed by title GPU work after a fence/notification. On a host with discrete GPU memory, “bytes are in CPU memory” and “texture/buffer is usable by GPU” may be different states.

The completion contract must mean the title-visible data is ready. Therefore insert hidden host operations before notification:

```text
decode/write guest memory
  -> host memory flush/visibility fence
  -> optional copy to GPU resource or page table update
  -> signal virtual ID3D12Fence/status/event
```

This ordering is more important than maximizing overlap. If GPU upload is asynchronous, the completion reaper must wait for the upload dependency. Otherwise titles using fence-triggered GPU consumption will race.

For shuffle content, remember the MDU produces grouped/intermediate data and the title's compute shader performs final repair. GPU emulation must run that shader faithfully; DirectStorage should not secretly produce final repaired data unless the exact hardware algorithm proves otherwise.

## 9. Completion reaper

Each queue owns an in-order reaper. It scans from the lowest incomplete submitted sequence:

1. if head entry is incomplete/error/cancelled, stop;
2. if read entry complete, mark slot complete and advance;
3. if notification entry reached, signal it using accumulated first-error state;
4. free slots and wake producers.

Errors count as completion. Cancellation counts as successful completion for notification/error accounting. Worker completion order only changes internal readiness, never reaping order.

Status array entries are shared objects and need atomic HRESULT/complete state. Fence signaling must integrate with the virtual D3D12 fence implementation. Event signaling should use real host events so sleeping title threads wake correctly.

## 10. Error handling and diagnostics

Implement `DSTORAGE_ERROR_RECORD` faithfully:

- increment failure count for every failed entry since last retrieval;
- retain first failure details;
- capture filename plus copied request fields;
- classify read/status/fence/event command type;
- signal the queue error event once per error batch according to documented semantics;
- reset retrieval state after successful retrieval.

Add emulator-only diagnostics outside the ABI:

- host errno/HRESULT mapping;
- virtual path and backing package/loose source;
- compressed/destination sizes and codec modes;
- sequence number and queue name;
- staging waits, decode time, host I/O time;
- unsupported codec or malformed bitstream detail.

`GetStats` counters should be updated even in the portable backend. They are useful both for title behavior and emulator debugging.

## 11. Bandwidth and latency shaping

Expose independent knobs:

- `host-unlimited` (default development): maximum host throughput;
- `xbox-guarantee`: shape raw input to 2 GB/s averaged over 250 ms, while allowing implementation slack;
- `deterministic`: fixed virtual time per byte/stage for reproducible tests;
- `latency-scale`: heartbeat real-time behavior tuning;
- `decompression-scale`: output-rate limiting to approximate two MDU modules.

Never use shaping to hide incorrect ordering. Performance shaping belongs after correctness passes.

## 12. Incremental implementation plan

Phase 1 — semantic skeleton:

- files, queues, status arrays, events;
- ring/submission/FIFO reaper;
- uncompressed file and memory copies;
- cancellation/error/close behavior;
- virtual destinations.

Phase 2 — memory and compression:

- physical-page arrays;
- RFC 1950 zlib;
- exact shuffle scaffolding;
- stats/tracing;
- XBTC metadata parser/test fixture loader.

Phase 3 — parallelism/performance:

- deep async backend;
- byte-weighted priorities;
- parallel decode workers;
- staging budget/backpressure;
- bandwidth shaping modes.

Phase 4 — GPU integration:

- virtual D3D12 fence coupling;
- upload-before-completion dependencies;
- GPU codec experiments behind bit-exact validation;
- SFS physical-page workflows.

Phase 5 — proprietary codec work:

- obtain legitimate BCPack specification or clean-room it from licensed test vectors;
- implement CPU reference decoder first;
- only then optimize with SIMD/GPU.

## 13. Explicit non-goals initially

- direct parsing/mounting of encrypted XVC containers;
- reproducing exact hardware heartbeat latency;
- bit-level power/thermal behavior;
- using PC GDeflate as a substitute for BCPack;
- exact host-drive bandwidth equality with Xbox;
- per-request immediate error returns that the real API does not provide.
