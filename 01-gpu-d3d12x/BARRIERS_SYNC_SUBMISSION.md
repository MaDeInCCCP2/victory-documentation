# Barriers, Synchronization, Command Submission, and Presentation

The most emulation-critical document in this set: ordering and visibility rules are *correctness* semantics, not performance detail. Sources: `overviews/gpu-synchronization-scarlett.md` ("sync doc"), `overviews/enhanced-barriers.md` ("EB doc"), `directx/frame-scheduling-and-presentation.md` ("frame doc"), d3d12_xs reference (`Signal2X`, `SyncTopOfPipeX`, `ResourceBarrierX`, suspend/resume), ATG 2021, DevDays GR08. Exact citations in `EVIDENCE_MAP.md`.

## 1. Hardware synchronization model (the mental model behind the API)

Command buffers are PM4 packet streams consumed by the CP (see GPU_ARCHITECTURE §6). Per sync doc "Command Processor Internals":

- **PFP** (prefetch parser) runs ahead: handles index-buffer fetch, indirect args, predication, and *synchronizes with the ME*.
- **ME** issues draws/dispatches, triggers cache flushes, has 32+ CPDMA slots for memory ops.
- **MEC** feeds compute waves in parallel.
- Packets of interest: `EVENT_WRITE`/`EVENT_WRITE_EOP`/`EOS` (end-of-pipe events), `RELEASE_MEM` (write memory or signal event at bottom-of-pipe, optionally after cache flush/writeback), `ACQUIRE_MEM`/`WAIT_REG_MEM` (poll memory at top-of-pipe), `DMA_DATA` (synchronous or async copies), `PFP_SYNC_ME`.
- **Fences are memory**: signal = `RELEASE_MEM`-style writeback after flush; wait = polling read at PFP. *Blocks the entire pipe front-end* — overuse serializes the GPU.
- Partial flushes: `VS/PS/CS EVENT_WRITE` packets wait for that stage's completion only, not the whole pipe.
- **Bottom-of-pipe vs top-of-pipe** is the fundamental axis of Xbox sync control (exposed in the API as `SyncTopOfPipeX`/`SyncBottomOfPipeX`/`SignalX`/`Signal2X`).

### Cache coherency rules titles rely on

From sync doc cache tables — GPU block-local caches are *not* coherent automatically:

| Producer→consumer hazard | Required action |
|---|---|
| GPU write (any block) → shader read via L0/L1 | invalidate L0/L1 (they never snoop) |
| Shader write (write-through L0) → CB/DB read or scanout | L2 writeback flush before reader |
| CB/DB write (rendering) → anything | CB/DB caches writeback+invalidate when resource leaves CB/DB use |
| Texture copy → texture use | conservative: copies may have used CB/DB caches, force writeback/invalidate |
| `$K` (scalar cache) read of updated constants | invalidate `$K` on transition into use |
| LM metadata cache | invalidate when metadata (DCC/CMask/HTile) may have changed |

The driver encodes these as cache-control PM4 ops around transitions. **L2 full flushes are rare on Scarlett** (unlike Xbox One) — range flush exists in L1/L2. Sync doc contains a worked CS-write→PS-read example.

## 2. Enhanced barriers (EB) — the current model (March 2023 GDK+)

EB replaces monolithic `D3D12_RESOURCE_STATES` with **three independent axes** (EB doc):

1. **Sync** — *when* work happens: which pipeline stages must have finished (drained) before dependent work begins, and which later stages must be blocked.
2. **Access** — *how* memory is accessed: read/write type per access flag, determining which caches need flush/invalidate.
3. **Layout** — compression/swizzle-visible layout for textures: `D3D12_BARRIER_LAYOUT` values (`UNDEFINED`, `COMMON`, `UNORDERED_ACCESS`, `SHADER_RESOURCE`, `COPY_SOURCE/DEST`, `RENDER_TARGET`, `DEPTH_STENCIL_*`, `DIRECT_QUEUE_*`, `COMPUTE_QUEUE_*`, …).

Barrier types: **GLOBAL** (sync+access, all memory), **TEXTURE** (sync+access+layout per resource/subresource range), **BUFFER** (sync+access per buffer). Batched via `ID3D12GraphicsCommandList7::Barrier`. `D3D12_BARRIER_FLAG_DISCARD` transitions layout via UNDEFINED (contents garbage — cheap).

Benefits driving adoption: fewer unnecessary flushes, no promotion/decay mystery-state, discard-on-transition, aliasing barriers, concurrent read+write expressions, self-copy.

### Xbox-specific deviations from the PC EB spec (EB doc — high emulation relevance!)

1. **No implicit flush at `ExecuteCommandLists` boundaries, and no barrier-free access across them.** On PC, ECL boundaries act as full syncs; on Xbox a resource written in one command list and read in the next *still needs an explicit barrier*. This changes visible behavior of any host translation that assumes ECL-boundary ordering.
2. **Compression state is not tracked per subresource for color** — partial-subresource texture barriers can affect the *whole* resource's compression layout. Depth/stencil compression can be independent per plane.
3. **Split barriers are accepted but converted pessimistically into immediate barriers** — the "end" half is ignored; CE/PFP blocking is conservative. There is no actual split-barrier latency benefit on Xbox.
4. **Copies/clears are serialized against other work by default** unless the driver hint `D3D12XBOX_CMDLIST_DRIVER_HINT_DONT_SYNC_ON_CLEAR_OR_COPY` is set (naming note: the EB doc uses `..._DONT_SYNC_ON_COPY`; the DevDays GR08 article uses `..._DONT_SYNC_ON_CLEAR_OR_COPY` — treat the GR08 form as current, verify in headers). The hint pays one up-front sync, then allows overlap.

### Legacy↔EB interop

- Legacy `ResourceBarrier` calls are **translated by the driver into EB ops** (PIX shows the legacy call with a translated child barrier). A resource must be in `D3D12_RESOURCE_STATE_COMMON` the first time an EB touches it; mixing rules are validated. A title can disable translation with a `D3D__DisableLegacyResourceBarrierTranslation` file (then legacy calls must truly vanish).
- New resource-creation APIs take `D3D12_BARRIER_LAYOUT` initial layouts instead of states (`CreatePlacedResource2`, `CreateCommittedResource3`, `CreateComponentPlacedResourceX2`…).
- Layout implications for compression: transitions to readable layouts may trigger **fast-clear eliminate/decompress** GPU work — the barrier is where hidden decompression cost (and correctness dependency) materializes.

## 3. Legacy Xbox barriers — `ResourceBarrierX` action model

Beyond PC `ResourceBarrier`, Xbox exposes `ResourceBarrierX` (d3d12_xs reference) which returns the **list of pipe/cache actions the driver computed** for the requested state transitions: writes-before/after sync points, cache invalidate/writeback flags, decompress/eliminate operations. Titles can trim or reorder the action list manually and submit it through the lower-level sync APIs. `D3D12XBOX_RESOURCE_BARRIER_FLAG_PREVENT_PIPELINE_SYNC` suppresses pipeline sync generation. Emulator significance: this is the closest the public API gets to exposing the underlying cache-management microcode — an HLE implementation can treat it as a hint stream but must still enforce the *memory-visible outcome* (writes visible before reads).

## 4. Low-level sync primitives (Series-only API)

From the d3d12_xs reference pages (`SyncTopOfPipeX`, `SyncBottomOfPipeX`, `Signal2X`, fence write methods):

- `ID3D12GraphicsCommandList::SyncTopOfPipeX(D3D12XBOX_SYNC_PARAMS)` / `SyncBottomOfPipeX` — raw control over pipe stalls and cache operations using `D3D12XBOX_SYNC_FLAGS`. Flags include engine-selection control bits plus sync semantic bits: full-pipe drain vs stage-level waits, cache invalidate/writeback selections, "sync CE/PFP" blocking behavior. Execution order within a single call is fixed (syncs happen in defined order) — see reference page.
- `Write32BitValueBottomOfPipe2X`/`Write64BitValueBottomOfPipe2X` — write a value to memory at bottom-of-pipe with control over pre-write sync — this *is* fence signaling, hand-rolled.
- `ID3D12CommandQueue::SignalX(fence, value, D3D12XBOX_FLUSH)` — flush-control fence signal (Xbox One family; flush enum controls how much is flushed before the writeback). `Signal2X(fence, value, params, reserved)` — Series form using `D3D12XBOX_SYNC_PARAMS`; pair with `WaitX` + sync calls. **Titles are told to always use SignalX/Signal2X over stock `Signal`.**
- `RegisterCustomFenceLocationX` — fences written to title-chosen memory locations (must be correct cache flavor — see MEMORY_RESIDENCY §4).

## 5. Command submission model

- `ExecuteCommandLists` / **`ExecuteCommandLists2X(count, lists, frameToken, flags)`** — the token threads frame-pacing correlation through (see §7). Flags: `NO_SWITCH_BUFFER` — skip the primary-ring `SWITCH_BUFFER` packet; title must guarantee the same command list is never executed twice consecutively (rule given in ATG). `CHAIN_SEGMENTS` — one ring kickoff for all segments of a list instead of one kick per segment; requires lists created with `ENABLE_IB_CHAINING`. Both are pure optimizations — semantically execution is in-order per queue.
- **Queues are not thread-safe**; title serializes submissions. Only one graphics queue. Compute queues bind to pipes (parallel execution) or indexes within pipes (time-sliced same-pipe queues). DMA/copy queue = DMA engine index 1.
- **Execute-before-close / async list execution**: with automatic-kickoff behavior (or explicit `KickoffX`), portions of a still-open command list are submitted to the GPU while recording continues. Consequence for emulation: GPU-visible work ordering is *not* a clean list boundary model; memory writes by the CPU into command memory must be visible to the GPU prefetcher at kickoff time (why command memory is NOCACHE write-combined).
- `SuspendX`/`ResumeX` (connected standby): full GPU state save/restore; exclusive-mode titles must implement; shared-mode titles get implicit prolog/epilog per kickoff. Between suspend and resume all other D3D12 calls are illegal.
- **No implicit cross-command-list synchronization** (EB §2 item 1): an executor that batches multiple command lists onto one host queue must inject real dependencies.

## 6. Async compute scheduling controls

- `ID3D12Device::SetComputeShaderLimitsX`/`SetGraphicsShaderLimitsX` (`D3D12XBOX_COMPUTE_SHADER_LIMITS_DESC`/`D3D12XBOX_GRAPHICS_SHADER_LIMITS_DESC`): cap waves-per-stage that compute/graphics work may occupy, carve SIMD occupancy between graphics and async compute, set `MaxWavesWithLateAllocParameterCache`. PSO-embedded defaults are overridden by later API calls (dev-only override semantics; useful for a/b tuning).
- Queue priority: pipes 0/2 low, pipes 1/3 high. Multiple queues on the same pipe time-slice; different pipes overlap genuinely. ATG: async compute is effectively *mandatory* on Scarlett-class GPUs to absorb idle time in wide GPUs (dispatches too small, fixed-function idle).
- `PresentX` may be issued **from an async compute queue** (PipelinedPostprocess sample) — post-process can overlap next-frame rendering while presenting late.
- XDXR specifics: `DispatchRaysX` is scratch-aware and the only safe form for async compute; `BuildRaytracingAccelerationStructureBatched2X` batches small builds (15–25×).

## 7. Presentation and frame pacing (`PresentX` et al.)

Frame-scheduling-and-presentation.md — there is **no swapchain object**; instead:

### Plane-based present

`PresentX` presents **one or more resources ("planes")** in a single call, each with per-plane parameters:

- Plane targeting: 0 = background plane, 1 = HUD plane (two title-visible hardware planes; a third system plane is reserved). Only one overlay plane per process beyond the background.
- Per-plane params: source rectangle (`D3D12_RECT`, within allocation), destination rectangle in normalized 0..1 coordinates (`D3D12XBOX_VIEW_RECT`), color space, scale filtering, rotation/centering flags. Content must be premultiplied alpha. Scale factor limits: max 4:1 downscale, 1:16 upscale (undefined beyond).
- Omitting a plane from a PresentX call displays it as transparent black.
- Resources must be created with `D3D12_HEAP_FLAG_ALLOW_DISPLAY` (swap-chain-style resources) from the title's own pool — typically 3+ buffers; fixed buffer limit 16 for 1080p-class resources.
- Display hardware composites planes in linear space, applies gamma/color conversion, can auto-tone-map SDR→HDR without title involvement, supports 120 Hz/HDMI 2.1 modes, VRR. R9G9B9E5 planes have banding caveats in linear Rec2020 (ATG 150s slides).
- DCC-compressed presentable resources allowed — display hardware decompresses directly.

### Frame pacing primitives

- `SetFrameIntervalX(frameIntervalType, lengthInMicroseconds, periodInIntervals, immediateThresholdPercent)` — establishes the display frame interval (e.g. 16,666 µs @60 Hz; 8,333 @120 Hz) and **frame period** = how many intervals of runahead the CPU is allowed. Period 2 at 60 Hz = up to 2 frames in flight.
- `ScheduleFrameEventX(frameEventType, frameIntervalType, offsetInMicroseconds)` — frame events: `ORIGIN` (start of frame interval), `VBLANK`, `FLIP` etc., at microsecond offsets within the interval. ATG example offsets origin by 5556 µs (⅓ frame).
- `WaitFrameEventX(frameEventType, &token)` — **the** CPU throttle: blocks until the next scheduled frame event, returns a `D3D12XBOX_FRAME_PIPELINE_TOKEN`. This replaces swapchain-present blocking.
- Tokens flow: `WaitFrameEventX` → passed to `ExecuteCommandLists2X` → passed to `PresentX`. The token chain lets the OS correlate input sampling, CPU frame build, GPU rendering, present, and actual display scanout **across multiple vblank intervals** — `GetFrameStatisticsX` reports per-stage timing keyed by token/frame: frame events, render completion, present processing, display timing. Titles use this for latency analysis and dynamic resolution scaling feedback loops.
- Present flags include immediate/tearing modes: an immediate-threshold percentage defines when a late frame drops vs tears; `DO_NOT_WAIT`-style flags exist for non-blocking present. Present processing: at present time the display pipe snapshots plane params; incorrect token flow can cause presents to be rejected or mis-correlated (validation warnings in debug drivers).
- Frame interval can change at runtime (resolution/refresh switches, 24/50/60/120 Hz modes) — ordering rules for HDMI mode enumeration vs SetFrameIntervalX matter (ATG 155–159: Simple120Hz sample is the reference implementation).

## 8. Ordering guarantees worth pinning down

1. **Same-queue order**: API order. Across different queues/pipes: *no order* except through fences/events. Same-pipe different queue-index: time-sliced, no ordering.
2. **Copy engine serialization**: copies serialized with each other and with rendering *by default*; the DONT_SYNC hint relaxes this — a correctness-relevant driver hint because it changes overlap visibility of copy results (still ordered by GPU memory model, but timing-sensitive bugs in titles may depend on default serialization).
3. **Fence granularity**: a fence writeback happens after pipe drain per its flush flags — *not* merely after the writes you care about. Over-draining is common and cheap-ish; under-draining is a correctness bug titles sometimes ship accidentally (works on hardware by luck/timing — an emulator with different timing can expose it).
4. **Memory model for CPU↔GPU shared memory**: coherent (onion) memory is coherent at CPU-cache granularity; noncoherent GPU reads of CPU-cached memory require the CPU writes to have reached the point of coherence — on real hardware flushing is implicit in cacheline writeback timing or explicit; on an emulator with host-memory mapping, x86-to-x86 this is free, but ARM hosts need memory barrier care.
5. **Discard semantics**: `DiscardResource` on textures with compression metadata resets/invalidates metadata planes — subsequent reads are undefined until write/clear. An emulator that ignores discard entirely is *more* correct than hardware but may diverge from title expectations in edge cases (usually safe).
6. **Present ordering**: frames display in submission order per plane; missing/late presents do not reorder earlier ones. Immediate presents tear mid-scanout by design.

## 9. Translation-oriented summary

| Console mechanism | What an emulator must reproduce |
|---|---|
| PM4 pipe/drain events | nothing directly — reproduce *outcomes*: memory visibility + ordering |
| Fence write+poll semantics | timeline values with correct completion ordering; CPU-visible writes |
| EB sync/access/layout | map to host barriers per-axis; keep compression/layout logical state machine for fast-clear-eliminate side effects |
| No-ECL-boundary sync | do NOT inject extra synchronization at submission boundaries beyond what host API requires (or conversely: don't rely on it — inject barriers per EB rules) |
| Copy serialization default | conservative default ordering; relax only with hint semantics |
| Frame tokens/pacing | implement frame interval clock, event scheduling, token propagation, statistics — games read them for DRS and pacing |
| Plane compositing | composite up to 2 planes with per-plane rects/colorspace in correct linear-space order |
| Execute-before-close | can be ignored initially (treat kickoffs as whole-list submits) as long as fence/event ordering remains correct — but memory visibility of CPU writes into command memory must hold |
