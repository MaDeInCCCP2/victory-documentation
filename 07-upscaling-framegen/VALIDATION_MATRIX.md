# Validation matrix for Streamline, DLSS SR, DLSS-G/MFG, Reflex/PCL, lifecycle, and provenance

This matrix separates **mechanical integration correctness**, **runtime capability**, **visual quality**, and **independent output evidence**. Passing a smoke test only proves that code executed; it does not prove correct reconstruction, correct interpolation, low latency, or stock hardware support.

Evidence locations for each requirement are catalogued in [EVIDENCE_MAP.md](EVIDENCE_MAP.md).

## 1. Evidence hierarchy

Use this hierarchy when results conflict:

1. **Independent physical/display evidence** — high-speed camera, photo-diode/click-to-photon, hardware capture, scanout-visible frame cadence.
2. **Independent software instrumentation** — NVIDIA FrameView `MsBetweenDisplayChange`, ETW/DXGI present data, debug visualization that is not patched by a third party.
3. **NVIDIA runtime diagnostics** — SL logs, `slDLSSGGetState`, Reflex/PCL diagnostics, SL ImGUI/overlay.
4. **Host logs** — accepted options, tokens, tags, fences, cleanup order.
5. **Third-party unlocker logs or menu state** — useful only for describing the unlocker configuration; not independent proof of real output or stock capability.

If an unlocker intercepts the same APIs used for measurement, categories 3-5 may all be poisoned. A no-unlocker control is mandatory for stock capability claims.

## 2. Test labels

- **M** mechanical/API correctness
- **V** visual/image quality
- **P** performance/pacing
- **L** latency
- **S** security/provenance
- **X** lifecycle/shutdown
- **C** capability/support probing

| ID | Class | Test | Method / instrumentation | Pass criteria | Required artifacts |
|---|---|---|---|---|---|
| CORE-01 | M/S | Signed interposer startup | Full-path Authenticode + NVIDIA nested signature verification before load | Stock path refuses unsigned/invalid interposer; loaded path/version/hash logged | startup manifest, log excerpt |
| CORE-02 | M | Feature negotiation | `slInit` with explicit feature list; `slIsFeatureSupported` per adapter LUID | Requested DLSS/Reflex/PCL/FG features resolve only after correct device setup; unsupported cases fail closed | support table, SL log |
| CORE-03 | M | Structure ABI | Compile-time/static assertions for `Preferences`, `Constants`, `DLSSOptions`, `DLSSGOptions`, `DLSSGState` versions and sizes | No stale fields such as removed `renderingGameFrames`; exact packing/alignment verified | ABI unit-test output |
| CORE-04 | M | Manual hook coverage | Hook table audit plus call logging | Required device/factory/swap-chain methods go through proxies; unrelated calls use native interfaces | hook trace, pointer map |
| CORE-05 | M | Native-interface isolation | Third-party/NVAPI/emulator subsystems receive native COM interfaces | No accidental proxy retention; no leaked proxy ownership | interface ownership audit |
| CORE-06 | M | Frame-token consistency | Trace token through constants, tags, PCL markers, evaluate, present | Exactly one host frame identity per present; no reuse/out-of-order mismatch | token trace |
| CORE-07 | M | `presentCommon` execution | Manual-hooking present path audit | Common per-frame bookkeeping executes once per presented frame; resize does not grow memory unboundedly | memory/present trace |

## 3. DLSS SR validation

| ID | Class | Test | Method / instrumentation | Pass criteria | Required artifacts |
|---|---|---|---|---|---|
| SR-01 | M | Input presence | SL ImGUI/verbose log/input validator | Color input/output, depth, MV present each evaluated frame; no missing-input errors | input dump/screenshot/log |
| SR-02 | M | Dimensions and extents | Compare render resolution, output resolution, resource extents | Input/MV/depth extents match active internal render size; output extent matches target; dynamic-res changes are intentional | resolution table |
| SR-03 | M | Formats/states | D3D12 debug layer plus resource metadata | MV `RG16F/RG32F`; valid depth; output UAV-capable; states correctly reported and no validation errors | debug-layer output |
| SR-04 | M/V | Jitter correctness | Static high-frequency test pattern; inspect matrices and jitter offsets | Projection matrices exclude jitter; jitter in pixel units; stable accumulation without crawl/ringing | matrix log, still captures |
| SR-05 | V | Static detail reconstruction | FG off; compare native, host fallback, DLSS SR | Improved or at least non-regressed fine detail; no moiré amplification, NaNs, or color shift | labeled captures |
| SR-06 | V | Camera motion | Pan/orbit test with continuous camera | No systematic trailing ghosting or double image; motion-vector direction correct | video/capture |
| SR-07 | V | Dynamic object motion | Moving objects over contrasting background | Object edges stable; no persistent background copy-through; holes do not track incorrectly | capture + MV visualization |
| SR-08 | M/V | Depth inversion | Run inverted-depth control or inspect reconstructed occlusion | `depthInverted` correct; near/far reconstruction stable | constants log, visual capture |
| SR-09 | M/V | Motion-vector scale | Apply deliberate scale/sign controls in a debug build | `{1/renderW,1/renderH}` for pixel vectors and `{1,1}` for normalized vectors produce correct results; wrong controls visibly fail, proving sensitivity | experiment log |
| SR-10 | V | Exposure behavior | HDR exposure sweep; optional exposure texture on/off where preset permits | No banding, sudden luminance pumping, or tone artifacts; behavior logged per preset | capture series |
| SR-11 | V | Scene transition reset | Camera cut/teleport/map load | `reset` set on first discontinuous frame; no multi-frame ghost trail | frame log + video |
| SR-12 | V | Translucency/particles | Scenes with particles, glass, alpha-tested foliage | Baseline artifacts documented; optional particle/transparency hints only enabled if measurably better | before/after captures |
| SR-13 | M | Command-list state restore | Run pass after evaluate with debug layer and state assertions | Descriptor heaps/root signatures/pipeline/stream-out state restored; no corruption in following pass | debug log |
| SR-14 | P | Cost/preset regression | Fixed scene, fixed GPU clocks as feasible | Frame time/VRAM recorded per mode/preset; no unexplained dynamic-resolution reallocation spikes | timing table |
| SR-15 | V | LDR/post-tonemap limitation | If emulator supplies post-tonemap input, compare against fallback | Document quality limitation; expose experimental status if artifacts are material | comparison captures |

SR tests must run with DLSS-G off. Never use generated frames to validate SR image quality.

## 4. DLSS-G fixed-mode validation

| ID | Class | Test | Method / instrumentation | Pass criteria | Required artifacts |
|---|---|---|---|---|---|
| FG-01 | C | Runtime capability probe | Clean no-unlocker run, `slDLSSGGetState` after valid swap chain | RTX 4070 SUPER stock expected `numFramesToGenerateMax=1`; result logged with driver/DLL versions | probe log |
| FG-02 | M | Options clamping | Request off/x2 and intentionally above max in test build | Host never silently assumes unsupported xN; request is clamped or rejected before/at enable | options trace |
| FG-03 | M | Required inputs | Tag audit + SL ImGUI | Depth/MV/backbuffer valid; HUDless/UI behavior explicitly correct or null; states correct at present | input log |
| FG-04 | M | Present hook path | Hook trace | Proxied `GetCurrentBackBufferIndex` and `Present` used; no direct native bypass in enabled path | hook trace |
| FG-05 | P | x2 mechanical cadence | FrameView `MsBetweenDisplayChange`; host present IDs | Visible cadence consistent with one generated frame between real frames; generated drops explained | CSV + analysis |
| FG-06 | P | Real-frame ordering | Instrument unique frame counter/color pattern at scanout where possible | Real frames remain ordered and presented; generated frames never replace/reorder real frames | capture/instrumentation |
| FG-07 | V | Interpolation quality | Moving camera/object tests, FG on | No severe warping, halos, particle smearing, or UI corruption beyond documented FG limitations | video captures |
| FG-08 | V | HUDless correctness | Toggle HUDless source intentionally missing/stale in debug | Missing/stale HUDless produces detectable UI degradation; production path supplies correct full-scene HUDless | comparison capture |
| FG-09 | V | UI recomposition | Static and animated UI over moving scene, recomposition on/off | Alpha compositing relationship correct; no doubled/offset UI; premultiplication validated | captures |
| FG-10 | M | Null-tag invalidation | Pause/loading/menu/cutscene/extent transition | Invalid inputs null-tagged or FG off; no stale resource use after free | tag lifecycle log |
| FG-11 | M/P | Mode toggle | Toggle FG off/on in controlled test | No deadlock; preferably swap chain recreated; overhead when off is measured and documented | toggle log, timings |
| FG-12 | M/X | Resize/fullscreen transition | Resize/maximize/minimize/fullscreen with FG active then disabled correctly | FG disabled before manipulation; no present deadlock; resources revalidated | lifecycle log |
| FG-13 | L | Latency x2 | LDAT/photo-diode or FrameView plus Reflex diagnostics where available | Latency impact documented; not inferred from FPS alone | latency report |
| FG-14 | P | CPU-bound presentation behavior | CPU-limited synthetic scene | Any apparent scaling above nominal x2 is attributed correctly to reduced present blocking | frame-time analysis |

## 5. MFG x3-x6 and Dynamic MFG validation

| ID | Class | Test | Method / instrumentation | Pass criteria | Required artifacts |
|---|---|---|---|---|---|
| MFG-01 | C/S | Configuration label | Every MFG run records stock/unlocker, exact DLL hash/version, GPU, driver, SL/NGX versions | No report mixes configurations; unlocker active is prominent in UI/logs | manifest + log |
| MFG-02 | C | Stock RTX 4070 SUPER control | No unlocker; same emulator build and scene | Runtime max expected 1 generated frame (x2 total); x3+ unavailable or safely rejected | clean control log |
| MFG-03 | C | Unlocker state observation | Opt-in unlocker run | May report/generated >1, but result labeled unofficial and non-independent | unlocker log |
| MFG-04 | P | Independent fixed xN cadence | FrameView `MsBetweenDisplayChange` plus unique visible frame pattern; preferably high-speed camera/capture | Number and ordering of distinct generated intervals match requested xN within timing tolerance; drops explained | CSV/video/photo evidence |
| MFG-05 | V | Fixed xN visual quality | Evaluate x3/x4/x5/x6 only if independently active | Document artifact escalation, input responsiveness, and minimum real FPS; no claim from menu acceptance alone | capture matrix |
| MFG-06 | L | Fixed xN latency | Hardware latency measurement preferred | Latency reported per multiplier and refresh rate; low-refresh/high-multiplier regimes identified | latency table |
| MFG-07 | C/P | Dynamic MFG support | Clean supported RTX 50-class/configured system if available | `bIsDynamicMFGSupported=true`; multiplier changes with load/target; unsupported systems hide option | state log + pacing CSV |
| MFG-08 | P | Dynamic target behavior | Target 0/auto and explicit target; vary load | Output tracks target/refresh without sustained overshoot; target behavior under VSync documented rather than assumed | FrameView CSV |
| MFG-09 | C | Driver/version matrix | Record SL guide minimum, public app minimum, actual driver | Claims cite exact context: native integration versus NVIDIA app override | version table |
| MFG-10 | P | 60/75 Hz high-multiplier latency regime | x4/x5/x6 at low refresh only where supported | Guide latency warning confirmed or contradicted with independent data; no default recommendation in high-latency regime | latency/pacing report |

**x6 acceptance rule:** x6 may be described as confirmed only when (a) the configuration is explicitly identified as stock RTX 50 or unlocker-modified RTX 40, and (b) independent pacing/visual evidence shows five generated frames per real frame or explains drops. `numFramesToGenerateMax=5` alone is insufficient.

## 6. Reflex/PCL validation

| ID | Class | Test | Method / instrumentation | Pass criteria | Required artifacts |
|---|---|---|---|---|---|
| RFLX-01 | M | Options initialization | State/log audit | `slReflexSetOptions` called at least once; mode/frameLimit values correct | init log |
| RFLX-02 | M | Sleep every frame | Host trace | `slReflexSleep` called even in off mode when feature supported; correct token | call trace |
| RFLX-03 | M | Marker ordering | Reflex verification HUD/PCL data plus host timestamps | simulation/render/present start<end; no reused IDs; exactly one pair per phase per frame | diagnostic capture |
| RFLX-04 | M | Present/FG identity | Correlate PCL present markers, constants frame, DLSS-G state | No “constants cannot be found”; `eFailReflexNotDetectedAtRuntime` absent | joint trace |
| RFLX-05 | L | Mode comparison | Off/On/On+Boost with fixed workload | Latency ordering sensible; no crash/artifact regression | latency table |
| RFLX-06 | M | PCL ping handling | Observe PCL message and marker response | `ePCLatencyPing` emitted for correct frame; PC latency non-zero | message/marker log |
| RFLX-07 | L | Flash/input path | Reflex flash indicator or approved latency tool | Click/input maps to correct displayed frame; emulator input translation does not distort measurement | capture |
| RFLX-08 | M | Decoupled pipeline stress | Render ahead/frameskip/test harness | IDs remain monotonic; dropped guest frames do not create duplicate host marker pairs | stress trace |

## 7. Lifecycle and failure-injection matrix

| ID | Class | Test | Pass criteria |
|---|---|---|---|
| LIFE-01 | X | Clean shutdown, all features off | `slShutdown` before device destruction; exit code 0; no DLL unload hang |
| LIFE-02 | X | Shutdown with FG active | FG disabled/presenter quiesced/tags cleared before shutdown; exit code 0 |
| LIFE-03 | X | Shutdown during/after resize | No deadlock or fail-fast; partial state recovered or controlled failure logged |
| LIFE-04 | X | Feature unload | `slSetFeatureLoaded` not concurrent with graphics calls; hooks removed; fallback path works |
| LIFE-05 | X | Resource free with pending evaluate | Command list flushed before `slFreeResources`; no use-after-free/debug errors |
| LIFE-06 | X | Missing/corrupt input failure injection | Host nulls tags or disables feature; no stale resource reuse |
| LIFE-07 | X | Present API error | Error callback/log captured; host enters fallback rather than continuing corrupted presentation |
| LIFE-08 | X | Unlocker absent/corrupt/wrong hash | Opt-in mode fails closed before Streamline load; stock path unaffected |
| LIFE-09 | X | Adversarial rapid toggles | Repeated FG xN/on/off and resolution changes do not leak or deadlock; memory returns toward baseline |
| LIFE-10 | X | Menu restart path | If implementation uses process termination, it is explicitly labeled a workaround; normal user exit still has a correct non-forced path |

## 8. Visual review checklist

For every visual capture, disable overlays unless the overlay itself is under test. Record GPU, driver, SL/NGX versions, mode/preset, internal and output resolution, FG state, unlocker state, VSync/IFLIP state, and refresh rate.

Review at native resolution, frame-by-frame and in motion:

- fine geometry aliasing/moiré;
- particle/transparency reconstruction;
- disocclusion trails;
- moving-object edge halos;
- camera-cut ghosting;
- UI sharpness/offset;
- HUDless contamination;
- exposure flicker/pumping;
- depth-of-field/motion-blur interaction;
- resize/aspect artifacts.

A still screenshot alone is insufficient. Temporal artifacts often appear only in motion or across generated frames.

## 9. Reporting template

Each validation report should contain:

```text
Build/commit:
OS / GPU / driver:
Streamline SDK version / plugin versions / NGX versions:
Module manifest hashes:
Stock or unlocker configuration:
SR mode/preset/render size/output size:
FG/MFG mode/generated count/user-facing multiplier:
VSync / refresh / IFLIP or PresentMode:
Frame token/marker anomalies:
Independent measurement method:
Result:
Evidence paths:
Conclusion wording allowed:
```

The final field is important. Example: “unlocker x6 appears active in logs” is not interchangeable with “stock RTX 4070 SUPER supports x6”.
