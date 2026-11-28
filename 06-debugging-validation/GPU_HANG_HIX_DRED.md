# GPU Hangs, HIX/XHIT, Live Shader Debugging, Shader Exceptions, and DRED

This document is the negative-requirements specification for the emulator's GPU
emulation: the catalog of ways real titles crash or hang the Xbox GPU, the
artifacts the console produces when that happens, and the debugging surfaces
titles expect. For each console artifact, the document states what a
Windows-host emulator can reproduce and what it cannot.



---

## 1. What happens when the Xbox GPU hangs

Observable sequence on console (native Series X|S title):

1. The D3D graphics driver prints `!!! XBOX UMD FATAL ERROR: GPU has crashed`
   and initializes the "GPU halt investigation library" (`hix_xs.dll`).
2. If shader waves are present at the hang, **live shader debugging** is
   offered (April 2021 GDK+; PIX-hosted since June 2022 GDK). If a VS debugger
   is attached, the driver breaks at `__debugbreak` after printing guidance.
3. After the live-debug session ends (or if no waves present), title-registered
   hang callbacks fire (`ID3D12Device::SetHangCallbacksX` — begin/print/dump
   callbacks; the begin-callback return value decides whether a dump is
   written at all), then the hang dump (`.hix`) is written.
4. Dump creation logs its phases: MMIO register subset (start), SQ dump, GPU
   state, protection-fault scan (GCVM/MMVM/DCN VM/ATC faults, GCEA errors,
   CP UTCL1 errors), graphics command buffers, SDMA, async compute, DDID
   buffers, API objects, SRA history, MMIO (end).
5. The driver **also runs programmatic auto-analysis** at hang time, printing a
   plain-language diagnosis (see §2).
6. Driver breaks at a final `__debugbreak` before terminating the title.
7. PIX's Xbox Connection panel shows "New GPU hang dump detected" → open in
   PIX for postmortem analysis. Files can also go to `hixsupport@microsoft.com`.

File layout: `xd:\HIX\gpuhang-YYYY-MM-DD-hh-mm-ss.hix`, latest 20 kept; newest
also copied to `xd:\gpuhang-latest.hix`. Xbox One era used `.xhit` files with
the same naming scheme on `xd:\`.

**Full memory hang dumps**: `xbconfig fullgpuhangdump=true` makes subsequent
dumps capture *all* title memory (textures, descriptors, indirect argument
buffers, PSO memory). Default dev dumps are smaller; retail dumps are minidumps
(API objects, VGPRs, PSO memory, extra memory all absent).

**Back-compat note**: Xbox One/X titles running back-compat on Series X|S can't
produce a GDK-driver `.hix`; instead the host kernel-mode driver writes one to
`xd:\gpuhang-latest.hix` — possibly *newer* than the installed GDK tools.

`lastshutdownreason` in xbconfig can report `GPU hang` as console shutdown cause.

---

## 2. Programmatic (automatic) hang analysis — the diagnosis grammar

The console's automatic analysis classifies hangs into buckets. Observed
examples of the output grammar:

- **Fence-type wait hang**: "The title command processor ME engine was waiting
  in an infinite loop for a memory location to change value" — reports the
  graphics address, the reference value, the mask, the *current* value, and
  possible causes (fence deadlock, memory corruption,
  `InsertWaitOnMemory`/`Wait64BitValueX`/`Wait32BitValueX` usage, driver bug).
  If fence debug info is available (D3D12 debug/instrumented drivers only), it
  resolves the address to a named `ID3D12Fence` object or custom fence
  location — e.g. the XHIT-era example resolves to an object named
  "Frame Progress Fence". Otherwise it notes that only D3D12 debug/instrumented
  drivers provide fence debug information, and locates the wait "In IB1 at VA
  0x…".
- **Shader infinite loop**: bucket `HwHangBucket_ShaderInfiniteLoop_TitleCsGfx`
  (new June-2024 bucketizer) vs legacy `0x40060000 'Shader Spinning (likely in
  an infinite loop)'`. Reports engine context, executing instruction address,
  shader address+hash, might-be-completed draw/dispatch with PIX bracket names
  (e.g. `3(HangInfiniteLoop::Render)`), last-completed vs first-incomplete
  draw analysis per pipe, and DDID ring state.
- **Bucketization CLI**: `hix.exe -bucketize` with `-newBucketOnly` /
  `-oldBucketOnly` / `-bothBuckets` prints both classification systems.

Hang buckets are the aggregation key in Partner Center (see §10).

**Emulator implication**: the emulator should implement the same *style* of
first-pass automatic diagnosis over its own hang artifacts: which engine
context was active, what the last completed vs first incomplete work items
were, whether any fence wait was outstanding (address, expected vs current
value), and which translated shader waves were mid-flight. The console output
grammar is a good template for log design.

---

## 3. HIX postmortem views (PIX)

Opening a `.hix` in PIX gives auto-analysis plus these views:

| View | Contents |
| --- | --- |
| **Hang Summary** | Auto-identified hang type, engine context, Event/Global IDs implicated, shader hashes+base addresses (Oct 2023+), last-completed (green circle) / first-incomplete (red square) draws/dispatches with PIX brackets, dump type (GameCore vs host side), memory dump type (mini/full), kit type (devkit/retail). |
| **Checklist** (Oct 2023+) | All automated checks with pass/fail and failure causes; multiple checks can fail without either being *the* cause. |
| **Event List** | PIX markers/API/driver events; switchable between graphics, async compute, SDMA engine contexts; events from last-completed to first-incomplete auto-selected. Same as GPU captures. |
| **Event Details** | Parameter values/flags/structures of selected API event. |
| **Command Disassembly** | PM4 packets for selected Global ID: address, offset, opcode, dwords, values, error column. Graphics IB1 disassembled in reverse submission order (newest first), packets in order within each IB1; IB2s follow their parent IB1; async compute/SDMA in file order. Text or full-disassembly modes. |
| **Shader Locations** (renamed/revamped Oct 2021) | Table of all waves at hang time: waveId, SE/SA/WGP/SIMD index, wave index+type, VMID, pipe/context ID, wave32/64, current PC, next instruction, exec mask, SGPR/VGPR counts, current instruction, ERR (fatal error), EXCP (exceptions). PC column sortable, links into shader instructions; Source Location column when PDBs resolved. |
| **GPRs** | SGPRs/VGPRs per wave, all 32/64 lanes by wave mode; filtering by active/inactive lanes, lane ranges `[a:b]`, register ranges `v[x:y]`/`s[x:y]` (March 2023+); **GPR Decoder** (March 2022+) decodes register ranges as buffer/image/sampler descriptors (raw or formatted) — the key tool for descriptor-corruption hangs; addresses jump to Memory View with auto-populated size (Oct 2023+). |
| **Shaders** | Per-stage sources, GPU instructions, compiler options, DXIL — as in GPU captures; wave PCs highlighted as a heat-map; instruction-documentation tooltips (March 2024+); inline source with [src]/[inl] callstack links; full-PDB generation from slim PDBs (June 2024+, auto if matching compiler found, setting under GPU Hang Dumps). |
| **Shader Disassembly** | Legacy fallback for back-compat dumps lacking the Shaders view; "decode as descriptor" on SGPR ranges of VMEM/SMEM instructions (June 2024+). |
| **API Objects** | Fences and other API objects **with names** — see §4. |
| **Memory** | Memory contents at hang time; fence values by address; full-memory dumps (`xbconfig fullgpuhangdump=true`) capture everything including ExecuteIndirect argument buffers. |
| **GPU Block Status** | Hardware block status: title/system graphics pipes, shader engines, async compute, SDMA; wave fatal errors and page faults (Oct 2021+); acronym glossary. |
| **GPU State** | Context registers for all 8 contexts, title SH registers, async compute, system SH, other blocks. Advanced debugging. |
| **SRA History** (Oct 2021+) | LRU list of processes and kickoffs on graphics/compute/SDMA contexts. |
| **Screenshot** (March 2024+, dev dumps only) | Screen image at hang time. |
| **Section Indices** | Lists developer memory blobs (see §5). |

### HIX command-line tool (June 2021+)

`hix.exe [options] file.hix` extracts for offline/automated analysis:
`-bucketize` (+`-new/-old/-bothBuckets`), `-disasm` (one-line per packet),
`-fulldisasm` (full packet fields), `-shaderdisasm`, `-shaderhash` (address +
16-byte hash per shader), `-registers` (context/SH/video), `-fences` (API
objects **and** custom fence locations, with names), `-devblobs` (developer
blobs with metadata), `-summary` (auto-analysis text). Example `-fences` output
shows the naming payoff: API fence objects named e.g. `m_fenceGraphicsToCompute`,
`m_fenceComputeToDma`, `m_fenceDmaToGraphics` plus custom fence memory
locations named `goodFence`/`badFence`.

Example `-shaderdisasm` output facts worth noting for the emulator's shader work:
disassembly shows VGPR/SGPR counts, wave32/64 mode in the header, GFX10-style
instructions (`s_waitcnt vmcnt`, `buffer_load_dword … idxen`,
`s_and_saveexec_b64`, `s_cbranch_execz`, `s_endpgm`, `s_code_end` padding,
`v_nop_xbox_data` watermark instructions carrying embedded data).

---

## 4. Fence and custom-synchronization naming — a hard requirement for debuggability

Fence hangs are a top hang category: circular fence dependencies, writing
fence values to non-GPU-writable memory, waiting on unsignaled fences.

- Name `ID3D12Fence` objects with `ID3D12Object::SetName`.
- Name raw memory used for custom synchronization (e.g. with
  `Wait64BitValueX`) with **`ID3D12Device::RegisterCustomFenceLocationX`**
  (there is a corresponding `UnregisterCustomFenceLocationX`).
- Only D3D12 **debug/instrumented** drivers capture fence debug info into the
  dump.
- Payoff: the hang analysis resolves a waiting address to "the
  `ID3D12Fence` object (0x… "Frame Progress Fence")" instead of a bare VA.

**Emulator implication — direct design requirement**: the emulator implements
`Wait64BitValueX`/`Wait32BitValueX`/`InsertWaitOnMemory`-style primitives and
`ID3D12Fence` semantics itself. It must therefore (a) implement the naming
APIs as first-class, (b) track custom fence locations in its own wait-chain
analysis, and (c) reproduce the console's failure modes faithfully: a wait on
memory that is never signaled must hang the emulated command processor the
same way (not error out early, not spin the host CPU), because titles may
depend on the exact timeout/watchdog behavior. the emulator's own hang artifact
should record the same triple: address, reference value+mask, current value.

---

## 5. Developer memory blobs (June 2021+)

Titles can attach up to **2 MB total** of custom memory blobs (plus unique
metadata per blob) to a hang dump by calling
`ID3D12Device8::AddBlobToGpuHangDumpX` multiple times from the hang-begin
callback. Inspected in PIX's Memory view (first 8 bytes = metadata) or
extracted with `hix.exe -devblobs`. Planned (per docs) to be included in
host-generated retail dumps uploaded to Watson.

**Emulator implication**: trivially supportable and high-value — the emulator can
write blobs into its own crash/hang artifacts. Implement the API; even a
no-op-with-log is better than failing the call.

---

## 6. Shader exceptions — the numeric/memory fault model

### 6.1 Exception types and default behavior

Shader exceptions are **masked by default** on Series X|S — they pass silently
and surface later as rendering corruption or random hangs. Types:

- **Invalid** (NaN-producing): NaN operand, out-of-range float→int conversion,
  `sqrt(-x)`, `0/0`, `INF/INF`, plus instruction-specific cases documented for
  GPU capture detection: `V_FRACT_F32`/`V_SIN`/`V_COS`/`V_MIN`/`V_MAX` of INF,
  `V_LOG*` negative input, `V_RSQ*` negative input, `V_SQRT` negative,
  `V_FREXP*` of INF, `V_CVT_U32/I32_F32` out of range, `V_DIV_FIXUP_F32` 0/0
  and INF/INF. Result is QNaN.
- **Float divide by zero** → ±INF.
- **Integer divide by zero** → undefined result.
- **Overflow** → signed max or INF.
- **Underflow** → subnormal or zero.
- **Memory violations** — writing read-only resource, array index out of
  bounds. Detectable in **live** debugging only, not in GPU-capture offline
  analysis.

**Critical numeric-behavior note**: with exceptions unmasked, NaN clamping
changes — NaNs pass through instead of being clamped to zero, altering
clamp/saturate behavior. Titles that never ran an exception pass may depend on
the masked behavior.

### 6.2 Live debugging on exceptions (March 2023 GDK+)

- Enable in PIX's Live Shader Debug tile (June 2023+, preview) selecting
  exception types and shader stages, or programmatically with
  **`ID3D12Device11::EnableLiveDebuggingX`** taking
  `D3D12XBOX_LIVE_DEBUGGING_GLOBAL_PARAMETERS` (shader stage + flags, e.g.
  `..._SHADER_GLOBAL_FLAGS_NAN`; pass `D3D12XBOX_LIVE_DEBUGGING_NONE` to
  disable). Available only on validated/instrumented driver flavors; allocates
  64 KB tooling memory; no-op unless a CPU debugger is attached or PIX
  connected (returns `E_NOINTERFACE`; `E_NOTIMPL` on retail driver;
  `E_OUTOFMEMORY` if tooling memory unavailable). Since Oct 2023 stays enabled
  after the debug session ends until explicitly disabled.
- On a matching exception the GPU halts; debug server scans existing waves for
  a match, unhalts non-matching waves, and reports
  `WaveID that matches parameters passed to EnableLiveDebuggingX API: 0x…`.
- **The PC points to the instruction *after* the faulting one** — inspect the
  instruction before the PC. Exception bits also land in the `trapsts`
  register.
- The title can keep running after the session (if termination not requested)
  and halt again on later exceptions — same process, no relaunch. This was
  heavily used in production (the DevDays deck credits Bethesda/Starfield;
  memory-violation detection precisely identified buffers/samplers causing
  hangs; another studio caught a silent `CopyTextureRegion` failure writing to
  `PAGE_GRAPHICS_READONLY` memory).

### 6.3 Offline exception detection in GPU captures (June 2023+)

- Shader Exceptions view in GPU capture Tools tab: select exception types +
  shader stages + Global ID range → exception report: Global ID, pipeline
  shader type, shader hash, PC, HLSL function/file/line (if PDBs), exceptions
  hit + hit count; compute entries add group IDs (Oct 2023+).
- "Open in Debugger" launches offline debugging with exceptions unmasked;
  **Run to Exception** button; **backward stepping** (offline only — not
  available live) finds the faulting source.
- Numeric exceptions only — memory violations not supported offline.
- Same NaN-pass-through caveat applies.

### 6.4 Emulator implications — major

the emulator controls shader translation and execution environment, so it can
implement exception detection *better* than console in some ways and must be
careful in others:

1. **Default-masked semantics must be faithfully reproduced**: NaN propagation,
  division-by-zero results, overflow/underflow behavior of the *original* ISA
  must match what masked Xbox hardware produced, or rendering diverges from
  real hardware. Document per-instruction numeric behavior as a shader-
  translation conformance requirement.
2. **the emulator can offer a strict mode** that unmasks exceptions (trap on NaN/
  div-zero/OOB) — invaluable for debugging titles, directly analogous to
  `EnableLiveDebuggingX`.
3. Memory-violation detection (OOB resource indexing, writes to read-only
  memory) is implementable in translation via bounds-checking or host GPU
  validation — expensive but available as a debug mode.

---

## 7. Live shader debugging — hang, on-demand, and the debug server

### 7.1 Mechanics

- Supported on Series X|S with validated/instrumented drivers; PIX-hosted
  (June 2022 GDK+; HLSL-level Oct 2022+). Visual Studio shader-exception live
  debugging was removed in March 2023 GDK — PIX is the only path.
- Requires debug network port 4711 in `MicrosoftGameConfig` (before June 2024
  GDK; not needed after).
- The **live debug server** runs on-console whenever waves are halted (hang,
  exception, or on-demand); titles can query
  `ID3D12Device11::IsLiveDebugServerActiveX` to manage watchdogs.
- Debugger features: breakpoints (incl. conditional with source/asm variable
  expressions), step over/in/out (F10/F11/Shift+F11), run to breakpoint/end,
  HLSL + GPU instructions + DXIL + compiler options views, inline source,
  Autos/Watch with multi-lane tracking (Current/All/Active/Inactive/Whole
  Quad/custom ranges), GPR view + GPR decoder, callstack, variable **editing**
  written back to the GPU (except SQ registers), format specifiers (hex/binary/
  signed/unsigned/float/half/double/intN/uintN lanes-decomposed forms),
  switching waves and lanes in the Invocations view (which also shows per-wave
  exceptions and PC→source mapping).
- Special asm variables: PC, wave ID/type, `exec`/`exec_lo`/`exec_hi`/`execz`,
  `scc`, `vcc`/`vcc_lo`/`vcc_hi`/`vccz` (note: vccz may be out of sync if vcc
  never written), plus SQ registers `gpr_alloc`, `hw_id1`, `hw_id2`, `ib_dbg1`,
  `ib_sts`, `lds_alloc`, `m0`, `mode`, `status`, `trapsts`.
- Combined ES+GS / LS+HS waves are presented from the first part; stepping past
  a stage boundary moves the debugger to the next hardware stage — including
  the driver's internal **fetch shader** for vertex shaders.
- Editing variable values can theoretically un-stick an infinite loop (the docs
  note "it is possible to come out of an infinite shader loop after editing
  correct variables").

### 7.2 On-demand live debugging (outside hangs)

- `ID3D12GraphicsCommandList6::EnableLiveDebuggingX` /
  `ID3D12CommandQueue::EnableLiveDebuggingX` with
  `D3D12XBOX_LIVE_DEBUGGING_PARAMETERS` (shader stage + stage-specific
  parameters, e.g. `VS.VertexID = 2`), called just before the target
  draw/dispatch. Flushes prior waves, launches new waves halted; PC starts at
  shader entry. Exposes `ShaderStage` and stage-specific system variables.
  Zero residual impact after the session (library unloaded).
- Legacy alternative: `__XB_DebugBreak()` intrinsic in shader source emits
  `s_sethalt 1` — the "Shader Assert" case in the GpuHang sample demonstrates
  conditional use. The command-list API is the recommended replacement.
- DevDays guidance: attach a CPU debugger or PIX so automated runs don't
  accidentally enter live debugging; check GPU heartbeat; report halt via PIX
  or API when unresponsive.

### 7.3 Programmatic halt reporting

`ID3D12Device11::ReportGpuHaltX(flags)` — available on all driver flavors,
recommended for retail. Flags include `NO_TERMINATION`, `NO_BREAK` (skips
`__debugbreak`), `NO_LIVE_DEBUG`, `NO_DUMP`, `ALL`. The reference pattern:
create+signal a fence, poll `GetCompletedValue` with a ~5 s timeout, then
report. PIX's Report GPU Halt tile (March 2024+) offers the same without code.

### 7.4 Offline shader debugging limitations (from the shader-debugging documentation)

- **Spilled variables** (scratch memory) not inspectable.
- **Dead code** variables never inspectable; workaround: `__XB_PreserveValue(x)`
  forces preservation.
- **Last-use** variables not guaranteed inspectable after their final
  contribution — compiler aggressively reuses registers even unoptimized.

### 7.5 Emulator implications

the emulator cannot reproduce hardware-halted wave debugging of *native* shaders,
but it doesn't need to: it can implement superior equivalents because
translation is under its control — breakpoints in translated shaders,
instrumented execution, even deterministic re-execution. The required
compatibility surface is much smaller: implement `EnableLiveDebuggingX`
variants, `ReportGpuHaltX`, `IsLiveDebugServerActiveX`, `SetHangCallbacksX`,
`AddBlobToGpuHangDumpX`, `RegisterCustomFenceLocationX` as graceful no-ops or
host-mapped functionality so titles don't crash calling them. Document
per-API whether behavior is full, partial, or no-op.

---

## 8. DRED / device removal surface

### 8.1 What exists in the GDK reference

The GDK mirrors the Windows DRED API family in `d3d12_xs.h`/`d3d12_x.h`
(supported platforms listed as Xbox Series + Xbox One):

- `D3D12_DRED_VERSION` — 1.0 / 1.1.
- `D3D12_DRED_ENABLEMENT` — SYSTEM_CONTROLLED (default as of 1.1; enabled when
  the system turns DRED on, e.g. Feedback Hub repro), FORCED_OFF, FORCED_ON.
- `D3D12_DRED_FLAGS` (deprecated since Windows 1903) — NONE, FORCE_ENABLE,
  DISABLE_AUTOBREADCRUMBS.
- `D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT` — head of a linked list of
  `D3D12_AUTO_BREADCRUMB_NODE` (per-command-list operation breadcrumbs with
  completion status).
- `D3D12_DRED_PAGE_FAULT_OUTPUT` — `PageFaultVA` plus two linked lists of
  `D3D12_DRED_ALLOCATION_NODE`: existing allocations and **recently freed**
  allocations whose VA ranges match the faulting VA. Nodes carry object debug
  name (ANSI) and allocation type — hence `D3D12_DRED_ALLOCATION_TYPE` and the
  value of naming objects.
- `D3D12_DEVICE_REMOVED_EXTENDED_DATA`/`...1` and
  `D3D12_VERSIONED_DEVICE_REMOVED_EXTENDED_DATA` complete the surface.

### 8.2 What remains undocumented (gap, partially closed)

Only API skeletons are documented — no Xbox-specific DRED narrative
documentation, no evidence that Xbox titles see Windows-style DRED data, and
no description of how DRED interacts with the HIX hang pipeline. The console
evidence (HIX §1) shows hangs are handled by `hix_xs.dll` + callbacks + `.hix`
dumps, i.e., a *parallel, richer* mechanism. Meanwhile the DevDays debugging
deck treats validation (`D3D12XBOX_PROCESS_DEBUG_FLAG_VALIDATED`,
`SetDebugErrorFilterX`) plus exception passes plus HIX as the hang workflow,
never mentioning DRED.

Assessment: on Xbox, HIX is the device-loss investigation surface; the DRED
types exist most plausibly for source compatibility with PC code paths. Treat
exact runtime behavior of DRED on console as **unverified** — flagged as a
residual gap.

### 8.3 Host-side reality for the emulator

On Windows, DRED 1.1+ fully works for the emulator's *host* device: auto-breadcrumb
nodes per command list, page-fault VA with existing/recently-freed allocation
nodes, enablement control via `ID3D12DeviceRemovedExtendedDataSettings`.
the emulator should:

1. Enable DRED (forced-on in debug builds) and wire `GetDeviceRemovedReason`
   + DRED decoding into its crash artifacts.
2. Implement its **own** breadcrumb/fault tracking for the *emulated* GPU:
   which translated command buffer was in flight, which original Xbox VA
   faulted (if determinable), which emulated resources were live vs recently
   freed — mirroring the DRED allocation-node model in the emulation layer.
   This is the single highest-value debugging feature for memory-corruption
   class bugs.
3. Never conflate the two layers in logs: host DRED explains host device
   removal (possibly caused by bad translated output); emulated DRED explains
   what the *title* did.

### 8.4 Device removal causes relevant to emulation

In host translation layers, device loss typically traces to: infinite loops in translated shaders
(wave64 barrier/emulation forms), invalid memory references produced by bad
descriptor/VA translation, endless GPU work from mistranslated indirect
arguments, or host TDR triggered by legitimately heavy workloads. The Xbox
hang catalog (§9) is the reference checklist — most console hang causes have a
direct emulation analog.

---

## 9. The hang catalog (GpuHang sample) as a negative-requirements spec

The current GpuHang sample (2026.10 tree) ships these hang scenarios —
effectively Microsoft's own list of ways titles hang the GPU:

| Scenario file | Fault demonstrated |
| --- | --- |
| `HangInfiniteLoop` | Shader spinning forever (never-converging loop) |
| `HangFenceDeadlock` | Circular fence dependency across engines |
| `HangFenceNonWritable` | Fence signal targeting non-GPU-writable memory |
| `HangFenceUnsignaled` | Wait on a fence that is never signaled |
| `HangDescriptorCorruption` | Corrupted/invalid descriptor (e.g. BC-format image used as UAV — BC formats not UAV-supported on Series X|S) |
| `HangSamplerCorruption` | Corrupted sampler descriptor |
| `HangPsoCorruption` | Corrupted pipeline state object memory |
| `HangCommandBufferCorruption` | Corrupted command buffer contents |
| `HangCommandBufferContention` | CPU/GPU command-buffer contention (writing while executing) |
| `HangLargeDirectWorkload` | Dispatch/draw so large it never finishes (e.g. `COMPUTE_DIM_X/Y/Z = 0xFFFFFFFF` from bad args) |
| `HangLargeIndirectWorkload` | Same via corrupted ExecuteIndirect argument buffer |
| `HangMissingScratch` | Shader needs scratch memory but none configured |
| `HangLateAlloc` | Late/invalid allocation use |
| `Hang1DDepth` | Depth-related resource misuse |
| `HangAVWrite` | Write to invalid/readonly (AV = access violation) memory |
| `HangDrawBalancing` | Draw-balancing related hang |
| `HangRootSignatureMismatch` | Root signature vs shader mismatch |
| `HangUnpairedBarrier` | Unpaired/mismatched barrier |
| `HangShaderAssert` | Conditional `__XB_DebugBreak()` assert halting GPU |
| `HangFalsePositive` | Benign case mimicking a hang (watchdog calibration) |
| `HangFloatDivideByZero` | Numeric exception case for EnableLiveDebuggingX demos |

Legacy 2019 Xbox One sample additionally has `HangInsufficientWavesForTg`
(insufficient waves launched for a thread group — notable because it does not
appear in the current tree; presumably architecture-specific). Sample marks
some cases "(~V)" where validation can't be cleanly disabled so the hang won't
reproduce in validated builds.

Each scenario is a candidate emulator conformance test: does the emulator survive,
detect, and correctly report the same fault class? See
`REGRESSION_TEST_STRATEGY.md` §fault-injection.

---

## 10. Retail hangs — Partner Center pipeline

- HIX dumps from retail consoles appear in Partner Center Health Analytics as
  a **GPU Hangs** vertical with trendlines, failure buckets ordered by
  severity, per-failure logs (time, title version, device, OS), and
  downloadable dump packages openable in PIX.
- Retail dumps are minidumps: no API objects, VGPRs, PSO memory, or extended
  memory. Auto-analysis and PIX views work the same.
- Recommended title practices: include `PIXBeginRetailEvent`/`PIXEndRetailEvent`
  brackets (they survive into retail and localize the hang to a frame region)
  and retain retail shader PDBs.
- Host-generated (kernel-mode) `.hix` files exist in some scenarios and were
  planned to carry developer blobs.

## 11. Summary of gaps

| Gap | Status |
| --- | --- |
| Xbox-console runtime behavior of the DRED API family (beyond skeleton presence) | Unverified — no complete narrative documentation; likely compat surface only. |
| Exact `.hix` file format specification | Not documented; only tool-produced/consumed. the emulator cannot parse `.hix`; treat as opaque. |
| Retail Watson upload format for host-generated hangs | Mentioned as upcoming in June-2021-era docs; final state unknown. |
| PM4 packet opcodes beyond examples (`IT_WAIT_REG_MEM64`, `IT_SET_UCONFIG_REG`, `IT_INDIRECT_BUFFER`, `IT_DISPATCH_DIRECT`, `IT_SET_FAST_EOP_BASE_ADDRESS`) | Only examples visible in dumps; no complete opcode table available. |
| `EnableLiveDebuggingX` full flag enumeration values | Struct/enum names known; full member list not mined (version-dependent and must be verified against the exact target SDK). |
