# Testing Xbox storage and DirectStorage emulation

The test program must separate semantic conformance, codec correctness, performance, and host-environment behavior. Passing a large-file sequential benchmark proves almost nothing about DirectStorage correctness.

## 1. Test fixture strategy

Use generated fixtures rather than copyrighted game content:

- deterministic pseudo-random byte files;
- compressible text/image-like patterns;
- incompressible high-entropy data;
- exact-boundary sizes: 0, 1, 15, 16, 4095, 4096, 4097, 32 KiB, 64 KiB, 512 KiB, 1 MiB, 32 MiB;
- sparse/unaligned ranges;
- zlib streams generated at multiple compression levels and window usages;
- BCn-like tile arrays generated with simple endpoint/index patterns;
- corrupted bitstreams and truncated inputs.

For XBTC layout tests, create a minimal parser fixture from the documented header/record sizes. Do not distribute proprietary XBTC outputs unless licensing permits. If licensed XBTC tooling is available locally, generate private vectors and record tool version/options.

## 2. Queue semantic tests

### Submission batching

1. Enqueue N reads below half capacity; assert no completion before `Submit` in a controlled backend.
2. Enqueue entries around the half-capacity boundary in both auto-submit compatibility modes; assert submission definitely occurs after the boundary is crossed and record whether exactly half triggers. The corpus is contradictory at exactly half.
3. Enqueue multiple batches and place notifications in positions not aligned with `Submit`; assert position-based completion.
4. Repeat with auto-submit disabled; assert no progression until explicit `Submit`.

### Capacity and back-pressure

- fill a queue completely;
- verify an additional enqueue blocks rather than overwriting or failing silently;
- complete one entry and verify exactly one producer wakes;
- test minimum/maximum capacities and odd capacities;
- test queue creation/destruction under memory pressure.

### FIFO completion

Use a fault-injection storage backend that completes operations in reverse or random order. Verify externally visible notifications remain per-queue FIFO. Include interleaved status, fence, event, read, error, and cancelled entries.

### Cross-queue independence

Run multiple queues with different priorities. Verify one queue's blocked head does not prevent unrelated queue completion. There is no cross-queue FIFO guarantee.

## 3. Notification tests

- `IsComplete`/`GetHResult` return `E_PENDING` before completion.
- A status entry resets its slot when enqueued.
- Status completion carries first failure since the prior notification boundary.
- Fences signal exact monotonic values.
- Events become signaled only when their queue position is reached.
- Notifications consume capacity.
- A batch containing only notifications still follows queue ordering.
- No per-request implicit notification exists.

Also test misuse that the debug layer should catch: invalid indices, null arrays/fences/events, duplicate status slots if disallowed by implementation, and already-signaled events.

## 4. Cancellation tests

Use deterministic worker gates so cancellation can be attempted in each state:

- pending/unsubmitted;
- submitted but not started;
- host I/O active;
- queued for decode;
- decode active;
- writeback active;
- already complete.

Assertions:

- cancellation returns immediately;
- matching is exactly `(tag & mask) == value`;
- post-cancellation enqueues with the same tag are unaffected;
- cancelled entries complete in FIFO position;
- status/error accounting treats cancellation as non-error;
- resources cannot be safely reused until a later notification;
- output is never required for correctness of cancellation tests because partial execution is legal.

Race tests should run enqueue/cancel loops under TSAN or equivalent. Since concurrent enqueue during cancellation is documented undefined on Xbox, do not require identical race outcome; instead assert no corruption/deadlock in the emulator.

## 5. Error semantics tests

Inject failures at multiple layers:

- file open failure;
- file offset beyond EOF;
- host I/O error;
- corrupted zlib stream;
- incorrect decompressed size;
- invalid BCPack mode/unsupported codec;
- bad page array/page offset;
- notification object failure where representable.

Assertions:

- a failed read still completes for ordering;
- later entries and notifications continue;
- queue error event signals;
- first error details are stable until `RetrieveErrorRecord`;
- failure count accumulates;
- retrieval resets only after retrieval;
- status arrays expose first failure and then reset at the next boundary;
- debug flags do not change required runtime error propagation.

Use fault injection that can fail every Nth operation, random operations, entire files, particular offsets, and particular codec modes.

## 6. Request and memory tests

### Alignment

- uncompressed unaligned offsets and sizes succeed;
- compressed file offsets not divisible by 16 are rejected or error exactly as reference behavior dictates;
- unaligned reads write only requested bytes, not expanded bytes;
- backing memory outside the requested range is unchanged.

### Size combinations

- uncompressed `DestinationSize == SourceSize`;
- compressed `DestinationSize > SourceSize`;
- zlib+BCPack `IntermediateSize` validation;
- oversized requests at 32 MiB/1 GiB boundaries;
- truncated compressed stream;
- extra compressed bytes after a valid stream.

### Physical pages

Use page arrays with repeated, out-of-order, and deliberately discontiguous 64 KiB pages where API legality permits. Verify scatter writes hit exact pages and offsets. Test page offset near 64 KiB so a request crosses a page boundary immediately.

### Lifetime/races

- overwrite caller-owned `DSTORAGE_REQUEST` immediately after enqueue;
- free/reuse the request structure but keep backing memory;
- close file only after legal completion point;
- test close blocking behavior;
- keep/release `Name` storage according to documented lifetime.

## 7. Codec tests

### zlib/RFC 1950

Use vectors for:

- stored blocks;
- fixed Huffman;
- dynamic Huffman;
- full 32 KiB-window matches;
- concatenated/truncated/corrupt streams;
- maximum-distance matches crossing output block boundaries;
- zlib checksum validation.

Compare output bit-for-bit against a trusted zlib implementation. Also test negative cases: raw deflate should not be silently accepted as RFC 1950 unless compatibility evidence requires it.

### BCPack

Until a legitimate spec/vectors exist, tests should simply assert the capability is absent and reported clearly. Once available:

- independent vectors for BC1-BC7;
- all-zero, all-one, random, and structured endpoint/index streams;
- odd dimensions/tile-edge cases;
- combined zlib+BCPack chaining;
- bit-exact CPU output comparison;
- GPU output comparison against CPU reference.

### Shuffle modes

Generate small fixtures whose byte positions can be uniquely identified. Verify:

- all four documented modes;
- required uncompressed-size multiples;
- exact byte permutation;
- composition after zlib/BCPack;
- grouped output expected before title compute fixup, not final repaired output.

Do not validate merely by “texture looks right”; visually plausible output can hide permutation errors.

## 8. File-system and package-mode tests

Expose the same virtual files through multiple backing modes:

1. loose host directory;
2. emulator-owned contiguous archive;
3. future XVC parser if legitimately available.

For each mode run identical semantic tests. Performance results must be labeled by backing mode. Tests should cover:

- long paths and case behavior;
- concurrent opens of shared-read files;
- file metadata via `GetHandle`;
- files spanning archive/chunk boundaries if emulator archive supports them;
- pathological fragmentation simulation;
- slow/failing backing media through fault injection.

## 9. Performance tests

Measure at least these dimensions:

### Synthetic IOPS/bandwidth

- request sizes: 4, 8, 16, 32, 64, 128, 256, 512 KiB, 1 MiB;
- random and sequential;
- 1, 4, 16, 64, 256 entries in flight;
- one queue versus many queues;
- one producer thread versus multiple producer threads.

Report CPU per completed request, host IOPS, host bandwidth, title-visible bandwidth, latency distribution, queue occupancy, and submission batch sizes.

### Notification overhead

Compare one notification per request, per 2/4/8/16/64 requests, and per frame. This reproduces the documented small-read notification cliff and catches implementation overhead in event/fence/status signaling.

### Decompression throughput

Matrices:

- input 32/64/128/256/512 KiB and 1 MiB+;
- compression ratios approximately 1.2x, 1.6x, 2x, 4x, highly compressible memset-like data;
- 1/2/4/8 CPU workers;
- CPU versus optional GPU decode;
- compressed input bandwidth and decompressed output bandwidth separately.

Do not report only output bytes/sec; that hides compressed-input requirements.

### Priority behavior

Run low/normal/high queues concurrently. Measure byte throughput ratios, not request counts. Real-time latency should be measured as enqueue-to-visible-completion under controlled load.

## 10. Endurance and stability tests

Run mixed workloads for hours:

- random queue capacities/priorities;
- random cancellation masks;
- random injected errors;
- memory/file source mixtures in separate queues;
- physical-page destinations;
- debug validation enabled and disabled;
- low-memory/arena exhaustion;
- repeated file open/close and queue close.

Invariants after every operation:

- no sequence number completes twice;
- no notification appears before its position;
- ring slots are never leaked;
- memory/page references return to the allocator;
- error count monotonicity is correct;
- stats counters are internally consistent.

Use ASAN/UBSAN/TSAN where host support exists plus heap and handle-leak detection.

## 11. PIX and observability validation

PIX DirectStorage documentation describes per-request pipeline timing events and aggregate throughput views. Even without using PIX against the emulator initially, emulate that observability:

- unique sequence IDs;
- timestamps at enqueue/submit/read start/read end/decode start/decode end/write end/reap/notification;
- queue and priority tags;
- error/cancel cause;
- bytes in each stage.

Then verify the emulator's internal trace against independent host measurements. If a host DirectStorage fast path is used, compare behavior with the portable backend under identical deterministic fixtures.

## 12. Acceptance gates

Minimum correctness gate:

- all semantic tests pass with deterministic backend;
- zlib vectors bit-exact;
- physical-page scatter/gather exact;
- cancellation/error FIFO behavior exact under injected disorder;
- no leaks or data races.

Performance gate:

- host backend can sustain available host bandwidth at 64-256 KiB reads with realistic CPU usage;
- completion/notification overhead does not collapse small-read throughput;
- parallel decompression does not reorder completion;
- priority ratios approximately match byte-weighted policy;
- memory use remains bounded under maximum queue occupancy.

Release-quality gate additionally requires:

- BCPack capability either correctly implemented or explicitly disabled with clear user-facing diagnostics;
- GPU upload completion races covered by stress tests;
- backing-mode labels in every benchmark;
- compatibility mode selection documented per title.
