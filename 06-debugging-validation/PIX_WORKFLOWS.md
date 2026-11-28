# PIX Workflows — Console Reference and Emulator Implications

PIX-on-Xbox is the performance tuning and debugging tool for DirectX 12 titles
on Xbox consoles (a separate PIX-on-Windows exists for PC). This document explains console PIX capabilities and maps each capability to what a Windows-host emulator can use or
must replace.



---

## 1. Capture types — choosing the right tool

| Capture type | Data | Overhead | Duration limit | Needs devkit to analyze? |
| --- | --- | --- | --- | --- |
| **Timing Capture** | CPU/GPU event timing, context switches, samples, file IO, memory, input, counters | Low–moderate | Streaming: disk-limited (10 GB+ files common); Local: tooling-memory-limited | No |
| **GPU Capture** (.xpix) | Full record of GPU inputs/commands, replayable for experiments | High (single/few frames) | A few frames | Yes — most analysis replays on console |
| **GPU Trace Capture** (.xpix) | Lightweight SQTT + SPM streaming counters across many frames | Low | Duration-proportional | **No** — self-contained, key advantage |
| **Instruction Trace Capture** | Every CPU instruction + cache simulation | Very high | Instruction-count-limited per thread | No |
| **System Monitor** | Live counter streaming | Low | Continuous | n/a (live) |

Emulator relevance: the *separation of concerns* is the lesson. the emulator should
implement its own equivalents of (a) a cheap always-on event/timing trace,
(b) a heavyweight deterministic record/replay capture, and (c) a counters
stream — rather than one monolithic capture system.

---

## 2. Timing Captures

### 2.1 Capture modes

- **Local mode**: data buffered in console tooling memory. Two sub-modes:
  - **Sequential**: fill memory, then stop.
  - **Circular** (Oct 2023 GDK+ Game OS): ring buffer; oldest data aged out;
    designed for extended capture.
  Local captures require a final analysis pass when opened; System Monitor
  counters (other than CPU) are not shown live during capture but are collected
  and visible in the Metrics View afterward.
- **Streaming mode**: data offloaded to the PC in real time; duration limited
  only by PC disk; larger runtime impact on the title; opens faster because
  analysis happens during collection.
- Capture duration controlled manually (Start/Stop) or with a **Stop After**
  seconds field. Programmatic captures via `PIXBeginCapture` are always Local
  mode (Circular or Sequential selectable).
- Capture output directory configurable; SSD recommended; 10 GB+ capture files
  are normal for long captures.

### 2.2 Optional data types

Beyond title-authored PIX events/markers (`PIXBeginEvent`, `PIXSetMarker`),
a capture can collect: CPU samples (sampling interval and/or PMC counts),
context-switch callstacks, Win32 and DirectStorage file accesses, GPU timings,
memory allocations, input readings/Dynamic Latency Input, and video frames.

### 2.3 Timeline lanes

| Lane | Shows |
| --- | --- |
| Core lanes (one per CPU) | Which thread runs on each core, context switches (red vertical lines), PIX events/markers, CPU samples, API markers for GPU command population. White = no title code; cross-hatched white = title code outside PIX events; black cross-hatch = other processes. |
| Thread lanes | Per-thread execution, core indicator color-matched to core lanes, unscheduled time (begins/ends with context switch), affinity/priority in Element Details. Threads sortable; named via `SetThreadDescription`. |
| API Queue lanes (one per D3D12 command queue) | Three layers: PIX GPU events (context-scoped), command-list executions, and actual GPU work. Selecting an element draws a **correlation arrow** to the originating API marker on a thread lane. |
| GPU Frames lane (one per capture) | GPU scheduler view: VSyncs, flips, system GPU use. Markers color-coded by presentation token (members of `D3D12XBOX_PRESENT_STATISTICS`). Driver events include `WaitFrameEventX`, `WaitOnSwapChainSurface`, `BlockOnFence_SwapThrottle` (non-zero duration of the latter two indicates swap-chain buffer starvation). |
| DirectStorage queue lanes | DS events. |
| Win32 file access lanes | File IO events. |
| Input lanes | Controller input, DLI. |
| Title memory usage | Allocations. |
| Video frames lane | Actual frame images over time (requires HDMI connected; disabled if video server disabled via `xbconfig videoserver`). Frames can be copied/saved as .bmp. |
| Critical Path lane | See §2.6. |

Lane display is customizable via **Configurations** (groupings of lane settings;
three built-ins: *Cores pinned and flattened*, *Cores expanded*, *API Queues
pinned*); configurations can be created, exported, and imported.

### 2.4 Views

- **Summary view**: capture statistics plus auto-highlighted candidates
  (longest PIX events, longest GPU frames).
- **Checklist view**: requirement/best-practice violations with recommended
  follow-ups.
- **Range Details**: tabular data for a selected time range; sortable
  (multi-column with Ctrl); type selector (PIX CPU events, GPU work, DS events,
  file IO, allocations, input); per-lane filtering in the Selector pane; copyable
  to Excel; data-volume limited.
- **Element Details**: full detail of selected element (e.g., full call stack
  of a CPU sample), jump-to-timeline and graph-in-metrics buttons.
- **Metrics view**: graph event durations and counter values to spot
  correlations/outliers; supports statistical comparison of two time ranges.

### 2.5 Symbol processing in timing captures

- PIX requires the title's PDBs; processing happens when a capture opens and a
  progress bar shows in the Timeline view. "unknown" function names usually
  mean PDBs are missing or still processing.
- **Manage Symbols** menu appears after processing completes; **Reload
  Symbols** re-processes after path changes.
- Symbol data needed to display the capture is **saved inside the capture
  file**, making captures portable across machines with different symbol paths.
- Portions of a capture can be extracted (**Save Selected Range**) for sharing.

### 2.6 Critical path analysis

PIX computes the critical path for a selected PIX event from context-switch
data: the chain of events/dependencies that, if shortened, would reduce the
event's duration. The critical-path lane fills stalled time with what actually
ran (events, threads, cores), with context-switch and readying-event
correlation arrows showing *why* each fragment ran and *why* ordering was
serialized (e.g., core contention — two same-priority threads on the same
core). This is the console's answer to "why is my frame time long despite low
CPU usage."

**Emulator implication**: the emulator's scheduler (emulated CPU threads feeding a
host GPU submission pipeline) needs the same three correlations:
(1) emulated-thread → host-thread mapping, (2) host-thread → GPU-submission
markers, (3) GPU completion → fence wake-ups. Implementing capture-time
correlation IDs (analogous to API markers) is cheap and high-value.

---

## 3. GPU Captures (.xpix)

### 3.1 What they are

GPU Captures record all inputs and commands sent to the GPU for replay-based
analysis and experimentation. Extension is `.xpix` (changed from `.pix3`).
Two creation paths: PIX UI (camera button, Ctrl+N) or programmatic
(`ID3D12CommandQueue::PIXGpuBeginCapture`/`PIXGpuEndCapture`/
`PIXGpuCaptureNextFrame`, written to a file on console and copied off with
`xbcp`).

### 3.2 Capture options

- **Capture frame count** — more frames = larger/harder to navigate.
- **Include local timing capture** — short timing capture alongside, to compare
  runtime timing vs capture-replay timing.
- **Capture All GPU Mapped Memory** — Series X|S default is GPU-accessed memory
  only; this option captures everything (much larger).
- **Capture Entire GPU Accessed Textures and Buffers** — capture full resources
  even if partially accessed (unaccessed mips, partially traversed DXR
  acceleration structures).
- **Enable instant analysis** — analysis runs in the context of the running
  title with all title threads suspended; resume by ending analysis.

### 3.3 Analysis features in a GPU capture

- **Events/Event Details**: API calls with parameters, flags, structures.
- **Timeline tab**: per-event durations (EOP/EOP, TOP/EOP — see §3.5), CPU
  Updates (CPU modifying a buffer the GPU uses this frame — ideally empty,
  indicates a sync bug), Graphics EOP, Context Rolls, Execution Duration,
  Occupancy (wave/thread/VGPR/LDS), ESRAM map (Xbox One only), Bottlenecks,
  counters, decompression, kickoffs, flushes, idle shader engines.
- **Pipeline view**: full graphics pipeline state per event; shader inspection;
  mesh/texture viewers; BVH viewer for DXR; pixel history; debug pixel/vertex.
- **Shader debugger**: offline debugging of VS/PS/CS from captures — see
  `GPU_HANG_HIX_DRED.md` §7.
- **Dr. PIX experiments**: per-event experiments varying/disabling hardware
  features (clock speed, ESRAM, CU usage, Hi-Z, texture filtering, bandwidth,
  cache) to isolate bottlenecks, with text reports.
- **Edit-and-Continue**: modify HLSL, GPU instructions, or compiler options and
  re-run playback; PIX updates disassembly, timings, render output.
- **Counters view**: software counters (`PIXReportCounter` name/float pairs)
  and hundreds of hardware counters addable as event-list columns; counter sets
  (Bottlenecks, Vertex, Texture, Shader, Pixels) and per-block sets.
- **API Objects view**: fences, resources, pipelines with names.
- **Texture MIP Statistics, PSO view, Edits view, Shader Symbols view** (2024 additions).
- **Shader Exceptions view**: offline numeric-exception detection (June 2023
  GDK+) — details in `GPU_HANG_HIX_DRED.md` §6.

### 3.4 pixcache files

PIX caches analysis artifacts (`.pixcache`) on console
(`XD:\DRIVES\DEVELOPMENT\PIX\<GUID>`) and PC (`%TMP%\PIX\<GUID>`):
`pagefile.pixcache` (backing store reducing working set),
`resources.pixcache` (collected resources; not available when ExecuteIndirect
is used), `sqtt.pixcache` (timeline/SQTT after analysis), `bottlenecks.pixcache`
(Xbox One Series only). Clearable via "Clear pixcache files before open"; disk
low-space warnings configurable.

### 3.5 Timing counters in GPU captures

| Counter | Meaning |
| --- | --- |
| EOP to EOP Duration | Previous item's end-of-pipe to this item's end-of-pipe; parallel work appears *shorter* than isolated. |
| TOP to EOP Duration | This item's top-of-pipe to end-of-pipe; parallel work appears *longer* due to contention. |
| EOP Start Time / Execution Start Time | Raw timestamps. |

Timing is collected when analysis starts; occupancy collection adds profiling
overhead, so Series X|S captures offer two modes: with occupancy (overhead
reported in Events view) or without (most accurate timing). Dr. PIX/Shader
Trace replays perturb timing slightly run-to-run.

**Emulator implication**: the EOP/TOP distinction is exactly what an emulator
needs for translated command streams — end-to-end latency vs execution
occupancy. the emulator's own capture format should record both submission and
completion timestamps per emulated draw/dispatch so that host-side parallelism
doesn't hide serialization bugs.

---

## 4. GPU Trace (SQTT/SPM) — Series X|S only

### 4.1 Nature and advantages

GPU Trace Captures are lightweight multi-frame GPU profiling captures. All data
is stored in the file — **no devkit needed for analysis** (contrast with GPU
Captures). Two data sources:

- **SQTT** (Shader seQuencer Thread Trace): low-level trace of shader-engine
  activity and detailed single-SIMD activity: wave begin/end, register writes,
  instruction issue/execution.
- **SPM** (Streaming Performance Monitors): hardware counter sampling over time.

Capture options: duration, counter rate (sample frequency), capture occupancy
(SQTT for occupancy/contexts timelines), GPU counters per block (each block has
a max simultaneous counters, shown in UI — use multiple captures with different
sets when needed). Keyboard: Ctrl+G capture, Ctrl+Shift+G options. Shader hash
correlation requires PSOs created/serialized with Oct 2022+ GDK.

### 4.2 Occupancy model (critical for shader validation)

Occupancy = utilization of hardware resources, expressed as % of max or waves
per SIMD (X waves out of 20 max per SIMD on Series X|S, 10 on Xbox One). GPU
organization on Series X|S: Shader Engines (2 on X, 1 on S) → Shader Arrays →
Work Group Processors (WGP = 2 CUs) → Compute Units (CU = 2 SIMDs) → SIMD (up
to 20 waves each).

Occupancy limiters, each with its own PIX lane:

1. **Waves** — 32 or 64 threads per wave; up to 20 waves/SIMD regardless of
   wave mode. Wave32 is the *native* mode on Series X|S; wave64 runs as two
   lockstep wave32s, issuing vector instructions twice (once per half; skipped
   if that half's exec mask is zero) and scalar instructions once.
   `__XBOX_ENABLE_WAVE32` compiler define switches modes; optimal choice is
   workload-dependent.
2. **Threads** — total thread utilization (why thread occupancy matters in
   addition to wave occupancy on wave32/64-capable hardware).
3. **VGPRs** — max 256 VGPRs per wave encodable in the ISA. Per-SIMD budget:
   1024 VGPRs in wave32 mode (allocated in blocks of 8), 512 in wave64 mode
   (blocks of 4, two lockstep wave32s). VGPR count → theoretical occupancy only
   when a single shader runs at a time; concurrent stages complicate the
   picture.
4. **LDS** — on-chip local memory per thread group. CU mode (default): LDS
   split per CU, all waves of a thread group must run on same CU. WGP mode:
   shared across all four SIMDs of the WGP.
5. **Scratch memory** — slow; avoid except DXR traversal state. Spills happen
   when a shader exceeds 256 VGPRs or a local array exceeds 64 elements.
   `__XBOX_PER_THREAD_SCRATCH_SIZE_LIMIT_IN_BYTES=0` makes compilation fail if
   scratch is needed; `__XBOX_ENABLE_SPILL_TO_LDS` spills to LDS instead.

### 4.3 Context rolls

The Series X|S GPU has 8 graphics contexts for graphics context state; one is
reserved for the system, 7 available to the title. A draw that can't reuse an
existing context allocates a new one — a *context roll*. Rolls are cheap-ish in
isolation but a *stall* happens when no context is free and the draw must wait.
The most common cause is differing interpolant configuration (PSOs too
different / geometry not batched). Mitigation: sort draws by PSO state before
multithreaded submission. The GPU Contexts timeline shows high context usage.

**Emulator implication**: if the emulator emulates context-dependent state
incorrectly (e.g., merging state that real hardware keys by context), behavior
diverges. Conversely the emulator doesn't have hardware contexts at all — but
titles may have been *tuned* around 7-context behavior, so performance-sensitive
emulation of submission order still matters.

### 4.4 GPU Trace UI lanes and coloring

- **GPU Work** — all work on graphics/compute pipes; selectable with timing in
  Element Details; highlights associated waves in occupancy lane. Collapsible
  (pipelined) or expanded (full duration) display.
- **GPU Occupancy** — wave occupancy across a Shader Engine; hierarchical
  expansion of hardware blocks; coloring modes: Hardware Stage (VS/PS/ES/GS/
  LS/HS/CS — note combined stages: ES+GS run as HW GS; LS+HS as HW HS; mesh
  shaders run as GS waves in NGG pipeline), API Stage (VS/PS/GS/HS/DS/MS/AS/
  Passthrough/CS), GPU Work, Wave Mode (wave32/wave64), Active Threads (at
  launch time — exec mask can change later).
- **GPU Counters** — one graph per counter; values accumulated per sample
  interval and reset, so raw values scale with the counter rate; normalization
  to rate available per-graph or globally; min/max ranges; combine counters in
  one graph; average over selected time range.

### 4.5 Hardware counter catalog (SPM) — the parts that matter for emulation validation

The doc the GPU Trace overview contains scenario tables (caching, geometry,
latency, memory, pixels, shaders, textures). Key counters for understanding
what titles measure:

- **Cache hierarchy**: `TCP_PERF_SEL_REQ_MISS` (L0/TCP), `GL1C_PERF_SEL_REQ_MISS`
  (L1), `GL2C_PERF_SEL_MISS` (L2/TCC), `GL2C_PERF_SEL_MDC_SECTOR_HIT/MISS`
  (metadata cache — DCC keys/HTile). Latency counters are in-flight levels to
  divide by request counts.
- **Shader core**: `SQ_PERF_SEL_WAVES`, `_ITEMS` (threads), `_QUADS`,
  `SQ_PERF_SEL_INSTS_EXP/LDS/GDS`; stall waits: `SQ_PERF_SEL_WAIT_EXP_ALLOC`,
  `WAIT_INST_EXP_GDS`, `WAIT_CNT_EXP`, `WAIT_INST_LDS`, `WAIT_INST_SCA`,
  `WAIT_CNT_LGKM`, `WAIT_INST_VMEM`, `WAIT_CNT_VMVS` — i.e., export/LDS/
  scalar-memory/vector-memory issue and completion waits.
  `SQC_PERF_SEL_ICACHE_*`/`DCACHE_*` (instruction/scalar-data cache),
  `SQC_PERF_SEL_LDS_BANK_CONFLICT`.
- **Geometry**: `PERF_PAPC_*` family (clip/cull/input/output primitives at PA/
  SU/VTE, back/front-face culling, small-primitive filter, zero-area culling),
  `GE_PERFCOUNT_SEL_SPI_VSVERT_SEND`, `_REUSED_VS_INDICES` (post-transform
  cache hits), stall counters `SPI_PERF_VS_POS[0,1]_STALL`,
  `GE_PERFCOUNT_SEL_PC_SPACE_ZERO` (parameter cache full).
- **Pixels/Z**: `CB_PERF_SEL_DRAWN_QUAD_FRAGMENT/DRAWN_PIXEL`,
  `SX_PERF_SEL_DB[0-3]_PIXELS`, Early-Z/late-Z pass/fail families
  (`DB_PERF_SEL_PreZ_*`/`PostZ_*`), Hi-Z accept/reject families
  (`DB_PERF_SEL_DB_SC_tile_tile_rate`, `_hier_kill`, `z_tile_rate`,
  `hiz_tile_culled`, `depth_bounds_tile_culled`, `his_tile_culled`), VRS coarse
  quad rates (`DB_PERF_SEL_DB_CB_lquad_quads_vrs_rate_1x1/1x2/2x1`).
- **Color/depth memory**: CB cache families for color/CMask/FMask/DCC
  (`CB_PERF_SEL_CC/CM/FC_*`), DB depth/stencil/HTile/PMask/stencil/separate-Z
  cache hit/miss families, DRAM read/write 32-byte request counters
  (`GL2C_PERF_SEL_EA_RDREQ_DRAM_32B`/`WRREQ` — multiply by 32 for bytes).
- **Textures**: `TA_PERF_SEL_ta_busy`, `TCP_PERF_SEL_TCP_TA_REQ_STALL`,
  `GL2C_PERF_SEL_COMPRESSED_READ_REQ` / `_0_REQ` (DCC/HTile compressed or
  fast-clear reads).

Full block glossary (from the PIX counter documentation and the GPU Trace glossary): CB
(color), DB (depth/stencil), CP (command processor), GE (geometry engine),
GL1C/GL2C (L1/L2 caches; GL2C = TCC), GRBM, IA (input assembler), MC (memory
controller), MDC (metadata cache), PA (primitive assembler), SC (scan
converter), SE (shader engine), SQ (sequencer), SQC (sequencer caches), SU
(setup), SX (shader export), TA/TD/TCP/TCA/TCC (texture pipe blocks), VGT
(vertex grouper/tessellator), GDS (global data share), EA (efficiency arbiter).

**Emulator implication**: none of these counters exist for emulated content —
they describe the *original* hardware. Their value to the emulator is twofold:
(1) they document microarchitectural behavior titles were tuned against
(e.g., compressed texture reads, Hi-Z fast clears, parameter-cache pressure);
(2) they define a naming/modeling vocabulary for the emulator's own counters.
the emulator should implement counters for *emulated* bottlenecks: detile bytes,
shader translation cache hits, descriptor remapping cost, fence wait
frequencies, host GPU idle gaps.

---

## 5. CPU performance tooling

- **Sampling profiler** — interval/PMC-based CPU sample collection in timing
  captures.
- **Context-switch analysis** — callstacks for switches; stall reconstruction.
- **Instruction Trace Captures** — record every CPU instruction per thread for
  a specified count; memory loads/stores run through a **cache simulation**;
  outputs: per-function cache misses (L1/L2; L3 on Series X devkit/S testkit),
  per-core cache statistics (hits/misses/avg reads per cache line), cache-line
  utilization analysis in bytes/percent (which bytes touched by which code),
  data-type tracking optional, warnings for write-combined-memory reads and
  cross-thread stack access. Layouts: Summary, Instruction Table, Source,
  Callgraph (with butterfly view), Memory Regions, Memory Region Details.
- **Memory analysis** — allocation events, custom allocator support, live
  memory pies, virtual-memory views.
- **File IO analysis** — Win32 (the Win32 file-I/O analysis documentation) and DirectStorage
  (the DirectStorage analysis documentation) lanes; NVMe write-monitor for the write-limits
  policy; xbcompress-related decompression events.
- **Input analysis** — input readings and Dynamic Latency Input events.

---

## 6. Symbols and PDBs

### 6.1 CPU symbols

- PIX requires **`/DEBUG:FULL`** linker PDBs; `/DEBUG:FASTLINK` is
  insufficient and produces "unknown" function names. Note `/DEBUG` without
  qualification may default to FASTLINK depending on VS version.
- Symbol resolution order: embedded PDB path in the binary, `_NT_SYMBOL_PATH`
  (with checkbox) or PIX **PDB Search Paths** setting.
- Game OS symbols: some installed with the GDK at
  `C:\Program Files (x86)\Microsoft GDK\<edition>\GXDK\gameKit\symbols`,
  others on Microsoft public symbol servers — both belong in the path for
  complete callstacks.

### 6.2 Shader PDBs

- PIX loads shader PDBs for GPU captures/HIX/live debugging using one shared
  resolution mechanism; unresolved PDBs prompt for search paths; resolvable
  per-shader via the Commands panel.
- **Best practices for large shader counts** (10k–100k+ permutations):
  1. Name PDBs with the **shader hash** — with dxc, use `/Zi /Fd <dir>\`
     (no filename) and the hash becomes the filename automatically.
  2. Use `.zip` archives for 10k+ PDBs; PDB-only zips; hash-named entries.
  3. For 100k+, split into multiple zips by build frequency (roughly 5k–50k
     PDBs per zip) so unchanged zips are skipped on rescan.
- **No Zip64** — PIX's ZipArchive doesn't support the Zip64 extension.
- **PDB shader hash vs GUID**: same 16-byte value, but byte-order differs
  between the byte[] representation and GUID formatting (little-endian first
  8 bytes) — care needed when manually naming.
- **Slim PDBs** (`/Zs`): contain only source files and compilation args —
  source viewing works, but debugging/inline HLSL disabled. PIX can regenerate
  a **full PDB** from a slim PDB if the matching compiler is found (June 2024+
  automatic generation); a compiler-version mismatch produces different IL/GPU
  instructions and PIX warns. PIX's compiler can be overridden by replacing
  compiler DLLs in `C:\Program Files (x86)\Microsoft GDK\bin\Scarlett\pixsc`
  (Series X|S) or `...\XboxOne\pixsc` (Xbox One).
- **Embedding in captures**: resolved shader PDBs are embedded in the `.xpix`
  on save — capture becomes self-contained; save when prompted.
- **Rescan PDBs** button forces re-scanning paths (newly built PDBs aren't
  picked up until rescan/restart).
- **DXR shader-library PDBs**: `-T lib_6_x -Zs -Fd` supported; multiple PDBs
  per shader from individual libraries plus the raytracing state object
  (via `ID3D12Device8::SetCompileTimeShaderPdbPathX`).

### 6.3 HLSL Symbols sample

The "HLSL Symbols" GXDK sample demonstrates saving PDBs to disk for PIX — the
canonical reference for how titles are expected to organize shader symbols.

---

## 7. PIX instrumentation API surface (what titles bake in)

- `PIXBeginEvent`/`PIXEndEvent` — CPU events; with a context pointer, GPU events.
- `PIXSetMarker` — instantaneous markers.
- `PIXReportCounter` — software counters (name/float).
- `PIXBeginCapture` — programmatic timing capture (local mode only).
- `PIXGpuBeginCapture`/`PIXGpuEndCapture`/`PIXGpuCaptureNextFrame` on
  `ID3D12CommandQueue` — programmatic GPU captures.
- `PIXBeginRetailEvent`/`PIXEndRetailEvent` — retail events that survive into
  retail builds; recommended because retail HIX dumps use PIX brackets to
  localize hangs.

**Emulator implication**: the emulator must implement the PIX3 API surface for
compatibility. Two design options: (a) no-op everything (fast, but loses the
bracketing information titles provide — information that is *exactly* what an
emulator needs for its own diagnostics); or (b) implement PIX event capture
into the emulator's own tracing. Recommendation: implement (b) — the events are
free semantic metadata (frame structure, pass names) provided by the title.

---

## 8. Host-side usage matrix

| Task | Console tool | Windows-host emulator equivalent |
| --- | --- | --- |
| Frame timing/dependency analysis | Timing Captures | the emulator internal trace + PIX-on-Windows timing capture of the host-emulator process; ETW. |
| Per-draw GPU state inspection | GPU Captures on devkit | PIX-on-Windows GPU capture of the emulator's host D3D12 work — valid for *translated* output, not original input. |
| Multi-frame GPU counter trends | GPU Trace (SQTT/SPM) | Host vendor tools (Nsight/RGP) measure host GPU; the emulator counters measure emulation layer. |
| Shader perf analysis (register pressure, issue cost) | Shader Explorer | Host-side shader analysis of *translated* shaders is only meaningful for host output. Original Xbox ISA analysis requires the emulator's own static analysis of captured shader binaries. |
| CPU cache optimization | Instruction Trace Captures | Host profilers (VTune/AMD uProf/PIX-on-Windows sampling) for the emulator itself — emulated title code never executes natively. |
| Input latency | DLI lanes | the emulator input pipeline instrumentation. |

Key divergence warning: **PIX-on-Windows analysis of the emulator measures the
host-side translation output, not the original Xbox workload.** A bottleneck in
the host capture may be an artifact of translation (extra barriers, detile
copies, shader translation overhead) rather than anything the title did.
Always pair host captures with the emulator's own emulated-work counters before
drawing conclusions.
