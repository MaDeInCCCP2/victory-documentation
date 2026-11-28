# Xbox DirectStorage model

Primary evidence: `features/console/storage/directstorage/directstorage-overview.md`, `directstorage-white-paper.md`, and `reference/system/dstorage/**` in the 2026.10 GDKX markdown corpus. Sample wrapper behavior is implementation-derived, not normative console behavior.

## 1. Design intent

Xbox DirectStorage is a batched storage pipeline intended to keep NVMe hardware saturated without making the CPU the bottleneck. The design target stated in the Xbox docs is roughly **50,000 title-visible I/O operations/s at 5-10% of one CPU core**. The raw storage guarantee is **2 GB/s averaged over any 250 ms window**; the documentation describes this as both a consistent lower and upper exposure to titles so OS activity and SSD aging do not change timing behavior.

The important architectural ideas are:

- many requests are accumulated in a title-visible queue;
- batches cross pipeline-stage boundaries together;
- the title-provided destination is the final write target, avoiding CPU copies;
- hardware can reorder execution, but completion notification is reassembled into FIFO order;
- storage, decryption, decompression, and final writeback overlap as a pipeline;
- requests can be file-sourced or memory-sourced, but not mixed in one queue.

The pipeline has an approximate heartbeat cost. A dependency chain of one request at a time can see latency up to about **8 ms** on non-real-time queues. Real-time queues bypass heartbeat batching at higher CPU cost.

## 2. Object model

### Factory

`DStorageGetFactory` returns a singleton-style factory. The factory:

- opens files as `IDStorageFileX`;
- creates queues and status arrays;
- controls worker CPU affinity;
- controls debug validation;
- controls the staging-buffer size;
- through newer interfaces, exposes statistics and `CreateQueue1` options.

The first factory acquisition allocates the default **32 MiB staging buffer** from title memory. Current documentation lists legal sizes of **0, 16, 20, 24, 28, and 32 MiB**. Zero is valid only when file-sourced I/O is not needed, such as pure memory-to-memory decompression. Size changes are allowed only while no DirectStorage files or queues exist.

### File objects

Files must be opened through the factory before use. They are read-only/shared-read objects from the DirectStorage perspective. A Win32 handle can be obtained for metadata operations. Closing a file, explicitly or by final release, waits until all outstanding DirectStorage operations using it finish. The Win32 handle copy is separately reference-counted in the documented model.

During development, both loose and packaged deployments are accepted. The API does not expose whether a file is inside XVC; the platform storage layer hides that distinction.

### Queues

`DSTORAGE_QUEUE_DESC` contains:

- `SourceType`: file or memory;
- `Capacity`: fixed number of ring slots;
- `Priority`: low, normal, high, or real-time;
- `Name`: diagnostic only.

`DSTORAGE_QUEUE_DESC1` adds `DSTORAGE_QUEUE_OPTIONS`, currently only `AutoSubmitDisabled`. Memory-sourced queues must use real-time priority. Queue memory is allocated at creation and scales with capacity times the request/entry size. Queues are intended to be created during startup and reused, not created per batch.

The sample compatibility header defines `DSTORAGE_MIN_QUEUE_CAPACITY` as `0x80` and `DSTORAGE_MAX_QUEUE_CAPACITY` as `0x2000`; treat those exact constants as implementation-derived unless confirmed against the console header.

### Status arrays

`IDStorageStatusArrayX` entries are CPU-pollable completion/error slots. Enqueueing a status entry resets it to incomplete. `IsComplete(index)` is equivalent to `GetHResult(index) != E_PENDING`. Once complete, the HRESULT is either `S_OK` or the first failure since the relevant previous notification boundary. Fences do not carry error information.

## 3. Queue entry lifecycle

Conceptually each queue is a fixed circular buffer with three contiguous regions:

1. free slots;
2. enqueued but not submitted slots;
3. submitted/in-flight slots.

Producers append read/status/fence/event entries at the enqueue head. `Submit` advances the submission boundary to the current enqueue head. Completion advances the ordered read/reap position and returns slots to free.

`EnqueueRequest` normally copies the request into the ring in user mode; the caller can reuse or overwrite the `DSTORAGE_REQUEST` structure immediately after return. Request `Name` strings are different: the pointed-to string must remain live until request completion.

Automatic submission occurs when enough unsubmitted entries have accumulated since the last submission. The evidence is contradictory at the exact boundary: the current overview says enqueueing fills **more than half** of queue capacity, while the `EnqueueStatus` reference says it fills **half** of capacity since the last submission. Treat `>= half` versus `> half` as an unresolved version/semantic edge. A practical emulator should default to the safer progress-preserving `>= half` behavior and expose a strict `> half` compatibility mode. Automatic submission does not change notification ordering.

If the ring is full, enqueue blocks/spins until an earlier entry completes. With normal auto-submit this cannot deadlock because outstanding entries are already progressing. If auto-submit is disabled by `CreateQueue1`, a full queue can stall until **another thread** calls `Submit`; the newer reference explicitly warns about this and emits a debug message when error display is enabled.

`Submit` is the expensive kernel/pipeline transition. Old whitepaper figures put it around 30 us, while the 2021 deck uses about 50 us and 0.38 us per enqueue. Treat these as generation/version measurements, not constants to emulate. The semantic point is asymmetric cost: enqueue cheap, submit batched and comparatively expensive.

## 4. Request layout and validation

`DSTORAGE_REQUEST` contains:

- `Options` bitfield;
- destination virtual pointer **or** destination page array plus page offset;
- `DestinationSize`;
- file object plus file offset, memory source pointer, **or** source page array plus page offset;
- `SourceSize`;
- `IntermediateSize`;
- `CancellationTag`;
- optional `Name`.

`DSTORAGE_REQUEST_OPTIONS` bit allocation is documented as:

- bit 0: `ZlibDecompress`;
- bits 1-4: `BcpackMode` (`BC1` through `BC7`, or none);
- bits 5-20: `SwizzleMode`;
- bit 21: destination uses physical pages;
- bit 22: source type (file/memory);
- bit 23: memory source uses physical pages;
- remaining bits reserved zero.

Important rules:

- Uncompressed file reads have no 4 KiB file-offset alignment requirement. DirectStorage internally expands unaligned reads as needed.
- If zlib or BCPack is enabled, the file offset must be 16-byte aligned.
- `DestinationSize == SourceSize` when no decompression is used.
- `DestinationSize > SourceSize` when decompression is used. Shrinking/incompressible streams are not valid hardware-decompression inputs.
- `IntermediateSize` is nonzero only when zlib output is then BCPack-decoded; it is the size after zlib inflation and before BCPack expansion.
- Memory-sourced input can be virtual memory or a 64 KiB physical-page array. Destination can likewise be virtual memory or a 64 KiB physical-page array.
- The request structure itself may be copied/reused after enqueue; all backing memory and names must remain live until completion.

Size limits are versioned and subtle. The reference allows either:

- destination size no greater than 32 MiB (`DSTORAGE_MAX_4K_PAGE_DESTINATION_SIZE`), or
- combined memory-sourced source plus destination size no greater than 1 GiB, with buffers larger than 32 MiB using 64 KiB or 2 MiB pages.

The compression guide describes the upper bound for any request as 1 GiB combined source/destination. Emulate the newer documented combined limit, but keep a compatibility mode for the older strict 32 MiB behavior if targeting older GDK-era titles.

## 5. Execution and completion ordering

The hardware/storage stack may process requests out of order and split them into smaller physical operations. Nevertheless, completion visibility is strictly ordered per queue:

- a notification entry fires only after every preceding entry in that queue has completed or failed;
- once that notification fires, all preceding data writes are visible;
- notification ordering is based on queue position, not submission batch position;
- there is no guarantee about relative execution ordering between independent queues;
- there must be no data dependency between pending requests, even in one queue. Do not use one pending request's destination as another pending request's source.

The emulator can parallelize reads and decompression arbitrarily, but must maintain an in-order reaper per queue. Do not signal entries in actual worker completion order.

### Notification mechanisms

1. `EnqueueStatus(statusArray,index)` — CPU polling plus error result.
2. `EnqueueSignal(ID3D12Fence,value)` — CPU or GPU-visible fence write. Best when data can be consumed by the GPU without CPU post-processing.
3. `EnqueueSetEvent(HANDLE)` — waitable Windows event. Preferred when a title thread should sleep rather than spin.

On Xbox, `ID3D12Fence::SetEventOnCompletion` is documented as a spinning wait that consumes a hardware thread. It is not equivalent to the lower-overhead `EnqueueSetEvent` path.

Notifications consume queue slots. One notification per small read adds overhead; documentation recommends batching. A notification every four or more reads avoids the worst small-read penalty. Group notifications by object/asset readiness, not by arbitrary syscall boundaries.

## 6. Priorities

Priorities are queue-wide and inherited by every entry:

- low = -1;
- normal = 0;
- high = 1;
- real-time = 2.

Low/normal/high scheduling is byte-weighted round-robin. The documented approximate ratio is one order of magnitude per level: high:normal:low behaves roughly like 100:10:1 in bytes. If a class has no work, bandwidth is redistributed while preserving ratios among active classes. Win32 file I/O enters the same system as normal priority.

Real-time priority is weighted like high but bypasses pipeline heartbeat transitions. It minimizes latency at perhaps double normal DirectStorage CPU cost, still far below the cost of an equivalent Win32 synchronous pattern. Memory-sourced queues must be real-time. Memory-sourced real-time decompression is processed ahead of disk-sourced decompression; if file queues are uncompressed, the two paths can proceed in parallel.

## 7. Cancellation semantics

Each read carries a title-defined 64-bit tag. `CancelRequestsWithTag(mask,value)` attempts cancellation where:

```text
(CancellationTag & mask) == value
```

Semantics:

- applies only to requests enqueued before the cancellation call;
- matching requests enqueued after the call are unaffected;
- behavior is undefined if another thread is concurrently enqueueing during cancellation;
- cancellation is best-effort; entries already active in hardware cannot be cancelled;
- the API returns immediately rather than waiting;
- cancelled requests are not failures in status arrays or error records;
- completion is still reported in normal queue order;
- output of a cancellation-targeted request cannot be consumed because the request may partially or fully execute;
- backing memory, files, page arrays, names, and dependent resources must remain live until a later queue notification proves the request position has completed.

The console documentation says cancellation “is considered a success” even when the complete result was not produced. Model this as successful completion for status/error accounting plus an internal poisoned/unusable data contract, not as a guarantee that bytes are zero or unchanged.

## 8. Error and debug semantics

DirectStorage intentionally does not return per-request errors from `EnqueueRequest` (which returns `void`). Runtime errors are asynchronous:

- a failed read counts as complete for ordering and does not block later notifications;
- the queue error event signals when an error is recorded;
- `RetrieveErrorRecord` returns the count since the previous retrieval and detailed data for the first failure;
- calling it again before a new error event yields `DSTORAGE_COMMAND_TYPE_NONE`/undefined remaining data;
- status arrays expose the first failure since the previous relevant status/fence boundary, or `E_PENDING`/`S_OK`;
- individual status entries can be inserted in development builds to localize errors at a performance cost.

`DSTORAGE_ERROR_RECORD` includes the HRESULT, command type, and a copy of failing request metadata (options, destination/size, filename/offset or memory source/size, cancellation tag, truncated fixed-size name). Notification-command failures can also be represented in newer reference structures.

Debug flags:

- `DSTORAGE_DEBUG_NONE`: disabled;
- `DSTORAGE_DEBUG_SHOW_ERRORS`: print errors to debugger;
- `DSTORAGE_DEBUG_BREAK_ON_ERROR`: break on detected errors;
- `DSTORAGE_DEBUG_RECORD_OBJECT_NAMES`: include object names in ETW/PIX events.

The debug layer validates enqueue-time parameters such as bounds and reserved fields. It cannot validate the semantic correctness of compressed bitstreams or all memory contents. Runtime errors still flow through the normal error mechanism even when debug validation is off. `EnqueueSetEvent` can warn if the target event is already signaled when the operation completes.

`IDStorageFactoryX1::GetStats` exposes low-cost counters: per-priority work, virtual-disk/file counts, pending/total storage operations, retries/errors, pending/total decompression operations, decompression errors, staging stalls, memory use, and total errors. These are ideal emulator diagnostics and should be implemented early.

## 9. Semantic implementation checklist

A compatibility layer must preserve these behaviors before optimizing bandwidth:

- fixed-capacity ring slots and blocking full-enqueue behavior;
- submission boundary and configurable half-capacity auto-submit edge behavior;
- optional disabled auto-submit deadlock/stall semantics;
- FIFO completion independent of worker completion order;
- notification entries occupy slots and are queue-position based;
- cancellation best-effort race behavior and success-like completion;
- error-as-completion plus queue error event/record behavior;
- file close and queue close drain behavior;
- memory/file source-type separation and real-time rule for memory queues;
- virtual versus 64 KiB physical-page source/destination forms;
- 16-byte compressed-source alignment and size rules;
- debug-only parameter validation semantics.

Do not implement DirectStorage as “spawn one thread per read” or “complete in worker finish order.” Either mistake will pass trivial tests but break streaming engines that depend on batching, ordering, and resource lifetimes.
