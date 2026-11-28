# File-system and high-rate NVMe I/O performance

Primary evidence: `gdk-dev/console-dev/overviews/file-system/Maximizing_File_Performance_Win32_Scarlett.md`, DirectStorage white papers, GameStackLive 2021 SysTools07, and DevDays 2024 T10 “File I/O at 12+ GB/s”.

## 1. Xbox Series baseline

Xbox Series X|S replaced rotational storage with NVMe. The title-visible guarantee is **2 GB/s over any 250 ms window** for raw bytes. This guarantee is intentionally stable: OS activity, drive aging, a full drive, or use of approved expansion storage should not change what a well-behaved title observes. Approved expansion NVMe has the same behavioral guarantee as internal storage.

The bandwidth increase relative to Xbox One is far larger than the CPU increase. Consequently, the bottleneck moved from the drive to request issuance, completion handling, decryption/decompression, and title-side resource management.

Units matter:

- bandwidth figures in the docs/decks are decimal GB/s or MB/s;
- block sizes are binary KiB/MiB;
- at 2 GB/s the drive consumes about **2 MB per ms**;
- at 60 FPS one frame of saturated input is about **33.2 MB**.

## 2. Win32 behavior on Xbox Series

### Synchronous/blocking reads

Blocking reads serialize the title and the drive. The hardware is idle while the caller is resumed and the next request is prepared. Blocking access to the same file can serialize even across threads. A blocking pattern does not reach the 2 GB/s guarantee until individual reads are several MiB in size.

Approximate documented measurements:

- random 128 KiB blocking reads: about **368 MB/s**;
- sequential 128 KiB blocking reads: about **472 MB/s**;
- one async Win32 `ReadFile` call: about **20 us** of issue cost;
- blocking completion can add roughly **10 us** of context-switch cost;
- at 2 GB/s, 20 us corresponds to roughly 40 KiB of drive time, so small requests cannot be issued fast enough by one core.

### Overlapped reads

Use `FILE_FLAG_OVERLAPPED` for multiple simultaneous requests. `FILE_FLAG_NO_BUFFERING` is orthogonal; it bypasses the normal file cache and usually requires 4 KiB-aligned file offsets/sizes. DirectStorage removes that title-visible alignment requirement by performing internal expansion and staging.

The Series recommendation changed from rotational-drive queue depths of 12-20 to “as many as reasonable.” At least eight overlapped requests are needed to absorb variation; deeper queues perform better and have no inherent penalty. A queue depth of one is effectively synchronous performance.

Approximate documented Series measurements:

- random 128 KiB reads improve from about 368 MB/s blocking to about **1,350 MB/s** overlapped;
- random 256 KiB overlapped reads approach maximum drive behavior;
- smaller reads benefit most because drive reordering and merging hide OS overhead;
- unusual small-read behavior can make random faster than sequential because SSD banks parallelize random spans, but the effect disappears for large requests.

Completion notification for Win32 overlapped I/O uses APCs on the initiating thread. If that thread is low priority or busy, completion handling can be delayed even though hardware finished. Issue I/O from threads with predictable priority and low contention.

### File caches

Two caches matter on console:

1. the normal Windows file cache in unused title-partition memory;
2. the Xbox game cache, controlled indirectly by the memory configuration.

On Series X, choosing `Standard` rather than maximum title memory can leave memory for the Xbox game cache. It is used even for `FILE_FLAG_NO_BUFFERING` reads, but it does not exist on devkits; retail behavior can therefore exceed devkit worst-case behavior. Xbox Series S uses the corresponding memory differently for some system services, so do not blindly generalize.

Signed packaged builds are required to test Xbox game-cache benefit. Loose-file builds do not benefit in the same way. The cache persists across launches of the same title and ages out as other titles run.

## 3. DirectStorage performance behavior

DirectStorage reduces CPU cost through batch transitions and FIFO completion. Important performance rules from the Xbox documents:

- do not throttle to a small number of requests;
- enqueue work as soon as it exists rather than buffering it in the title;
- keep the pipeline full; bubbles waste fixed heartbeat/time bandwidth;
- strive for at least **16 MB** in flight as a heartbeat baseline;
- if work is issued once per 60 FPS frame, at least **33.2 MB** should be in flight, preferably more;
- create queues at startup and reuse them;
- capacity should be at least twice the maximum simultaneous entries, with another newer recommendation of four times the per-frame creation count when notification entries and drift are significant;
- avoid dependency chains in which one read must finish before the next can even be constructed.

Read-size guidance evolved slightly:

- the older whitepaper says bandwidth rises rapidly to 16 KiB and starts topping out at 32 KiB;
- the newer overview says a large jump starts at 32 KiB and tops out around 64 KiB;
- both agree that reads below 32 KiB are inefficient and that merging everything into huge reads is unnecessary on NVMe;
- above roughly 512 KiB, prefer multiple parallel decompression requests rather than one serialized huge request.

Ordering is less important than on rotational disks because seek time is absent. However, locality still matters at 64 KiB NVMe granularity. A 4 KiB isolated request can cause much of a 64 KiB device block to be wasted unless adjacent pending requests reuse it. Sequential/coalesced layout remains useful, but not because of head movement.

Unaligned DirectStorage requests are allowed but not free. The platform expands to 4 KiB boundaries internally, potentially reading up to 4 KiB before and after the requested range. The expanded bytes count against bandwidth accounting.

## 4. DevDays 2024 T10: 12+ GB/s PC-oriented lessons

T10 measurements were made on a modern AMD desktop CPU and a Phison E26 NVMe drive. They are **not Xbox Series measurements** and not a promise for console hardware. They are still directly relevant to an emulator host with Gen4/Gen5 NVMe.

Key numerical framing:

- Gen4 x4 around 7 GB/s means 7,000 bytes/us;
- Gen5 x4 around 14 GB/s means 14,000 bytes/us;
- at 12 GB/s, a 32 KiB request arrives every ~2.7 us;
- that is roughly **366,000 IOPS**;
- a single core generally cannot create, issue, and process enough small requests at that rate.

Costs called out in the deck:

- context switch: roughly 5-10 us;
- CPU C-state exit: roughly 1-2 us;
- `CreateFile`: around 60 us;
- overlapped `ReadFile`: roughly 3-15 us;
- memory allocation: roughly 1.5-3 us;
- ISR/DPC: around 20 us.

Rules:

1. Reduce per-request CPU work before buying or tuning faster storage.
2. Use asynchronous behavior; synchronous multi-threading is not a substitute because threads still serialize/stall around completion.
3. Keep hardware queues deep. Do not throttle based on a small fixed queue depth.
4. Batch submission and completion processing.
5. Use multiple submission/enqueue threads for small-block high-rate streams. Deck graphs show IORing and DirectStorage reaching the multi-GB/s plateau at much smaller sizes when five threads participate.
6. Poll at a controlled interval when appropriate; cover at least about three polling intervals with outstanding requests. Event signaling costs a context switch.
7. Coalesce adjacent reads, but measure how much extra unread data is acceptable.
8. Use speculative read-ahead carefully; balance miss rate and memory consumption, and use cancellation.
9. Reuse memory. Registered buffers matter on host IORing/DirectStorage because virtual-to-physical registration/pinning is expensive. Xbox DirectStorage does not expose a separate title registration API; it performs this work internally.
10. Consider GPU-resource destinations on host PC DirectStorage to remove intermediate copies. This is a host acceleration concept, not an exposed Xbox Series queue destination type.

Deck comparison graphs show qualitative ordering rather than exact emulator targets:

- overlapped Win32 queue depth 16 lags badly at small sizes;
- IORing reaches about 12 GB/s near 32 KiB in the test configuration;
- PC DirectStorage reaches the plateau around 64 KiB in single/few-thread cases;
- five submission threads let both IORing and DirectStorage sustain high bandwidth at much smaller blocks;
- all mechanisms converge near the drive limit for 256 KiB-1 MiB reads.

## 5. CPU decompression and decryption at high rates

Compression now serves two different goals: smaller packages and higher effective bandwidth. At modern host rates it can consume enormous CPU capacity. The T10 example uses a 2x ratio: 12 GB/s compressed input becomes 24 GB/s output. Even at an optimistic 2-3 GB/s/core decompression rate, that implies roughly 8-12 cores merely to keep up.

Software decryption can likewise consume several cores and may be hidden in system processes rather than obvious title threads. On Xbox, fixed-function decryption/decompression exists precisely to avoid this. In an emulator, decide whether fidelity or host throughput is the goal, measure both, and expose CPU/GPU decompression utilization in diagnostics.

## 6. Package layout and asset aggregation

Performance-relevant packaging rules:

- put data needed together close together;
- align compressed DirectStorage streams to 16 bytes;
- use 64 KiB pages/streams for SFS tile data unless a measured reason exists otherwise;
- aggregate tiny assets so reads are at least tens of KiB;
- do not aggregate unrelated data so aggressively that streaming pulls large amounts of unwanted bytes;
- preserve 4 KiB alignment inside pack files for efficient XVC content updates;
- group frequently changing tiny assets adjacent to reduce many scattered update blocks;
- layout chunk order is also default install order, not merely metadata.

## 7. Loose versus packaged behavior

Packaged XVC installed through streaming install is the closest development proxy for retail feature and IO behavior. The compression measurements in the MDU documentation were explicitly made from installed XVCs in retail drive mode. Loose-file measurement is expected to be slightly lower because:

- development drives can fragment data;
- read-only XVC installations enable optimizations unavailable to mutable loose layouts;
- package encryption/decryption and layout behavior differ.

Push deployment copies loose files to the devkit. It has more consistent IO/CPU behavior than network deployment after copying, but it remains a development approximation. Run-from-PC presents network-hosted files as `G:\` and can stream them during execution; it adds network/CPU overhead and is not a valid performance proxy. On Series X devkits, Run-from-PC data caching is required for DirectStorage and is opt-in because it currently caches a whole file on open.

For emulator development, prefer a local extracted/loose file tree for correctness and a package-like contiguous archive for performance experiments. Report which mode every benchmark used.

## 8. Emulator performance recommendations

The host backend should be designed around these priorities:

1. correctness of ordering/error/memory semantics;
2. enough concurrency to prevent artificial pipeline bubbles;
3. zero or few copies for uncompressed reads;
4. reused/registered destination arenas instead of per-request allocation;
5. batched host OS submission using IOCP, io_uring, or another high-rate mechanism;
6. optional host IORing/DirectStorage acceleration only where semantics align;
7. parallel decompression workers and optional GPU offload;
8. host scheduler weighted by bytes and priority, not by request count;
9. continuous instrumentation: submitted bytes, completed bytes, queue occupancy, staging stalls, decode time, host OS time, and title-visible latency.

Do not cap emulation at exactly 2 GB/s by default. Xbox timing fidelity may require a configurable 2 GB/s shaping mode, but many emulator users will expect faster loading on modern NVMe. Provide separate modes: `xbox-timing`, `host-unlimited`, and `debug-deterministic`.
