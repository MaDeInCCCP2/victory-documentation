# DLSS Frame Generation and Multi Frame Generation

## 1. Execution semantics

DLSS Frame Generation (DLSS-G/FG) is an interpolation and presentation subsystem. It is not invoked with `slEvaluateFeature` in the way DLSS SR is. The normal sequence is:

1. The host renders a real application frame into the swap-chain image visible through the Streamline proxy.
2. Before present, the host tags depth, motion vectors, HUDless color, and optional UI/distortion resources for that frame.
3. The host calls the proxied swap-chain `Present`/`Present1` method.
4. `sl.dlss_g` intercepts present, queues generation work, and asynchronously sequences real and generated frames through the Streamline pacer.
5. Real frames are always intended to be presented. Generated/interpolated frames may be dropped if timing falls out of sync.

Because present becomes asynchronous when FG is active, host-observed present return time is not a complete measure of GPU or display completion. CPU-bound applications can even appear to scale by more than the nominal multiplier because blocking present time is removed.

## 2. Fixed MFG numbering: x2 through x6

`DLSSGOptions::numFramesToGenerate` is the number of **generated** frames inserted per real rendered frame, not the total output multiplier:

| User-facing total multiplier | Real frames | Generated frames | `numFramesToGenerate` |
|---:|---:|---:|---:|
| x2 | 1 | 1 | 1 |
| x3 | 1 | 2 | 2 |
| x4 | 1 | 3 | 3 |
| x5 | 1 | 4 | 4 |
| x6 | 1 | 5 | 5 |

`DLSSGMode` values:

- `eOff` — interpolation disabled;
- `eOn` — fixed multiplier using `numFramesToGenerate`;
- `eDynamic` — Dynamic MFG, adjusts generated count toward a target;
- `eAuto` — legacy behavior: uses the fixed multiplier but can disable interpolation when the feature would reduce performance.

`slDLSSGSetOptions` takes effect at a later present. If called off the presenting thread, ordering relative to the next present is not deterministic; the host must synchronize or call it on the presenting thread.

## 3. Capability probing — never hard-code xN

Probe in this order:

1. Request `sl::kFeatureDLSS_G` in `slInit`.
2. Use `slIsFeatureSupported` while selecting the adapter.
3. Use `slGetFeatureRequirements` and check OS, driver, rendering API, HWS, viewport count, and required tags.
4. After device setup and a valid swap chain/present path, call `slDLSSGGetState`.
5. Use `state.numFramesToGenerateMax` as the maximum generated-frame count. If it is `1`, only x2 is supported.
6. Use `state.bIsDynamicMFGSupported == eTrue` before exposing `eDynamic`.
7. Re-check `state.status`; if non-zero, disable FG and inspect logs.
8. Check `state.minWidthOrHeight` before allowing very small windows.
9. Check `state.bIsVsyncSupportAvailable` before exposing a VSync-with-FG toggle.

Do not send an initial fixed x4-x6 request before the runtime maximum is known. If the request exceeds the maximum, clamp or fail closed and log the correction. For audit trails, record both the user-facing total multiplier and the internal generated-frame count.

## 4. Stock RTX 4070 SUPER versus unlocker behavior

### 4.1 Stock NVIDIA expectation

The bundled NGX DLSS-FG guide says DLSS Frame Generation requires RTX 40-series or higher, while DLSS Multi Frame Generation requires RTX 50-series or equivalent. NVIDIA public product/support material likewise associates Dynamic MFG and x5/x6 with RTX 50-series. Therefore, for a stock RTX 4070 SUPER:

- DLSS FG x2 is the expected supported mode;
- fixed MFG x3-x6 and Dynamic MFG are not stock-supported capabilities;
- a correctly functioning unmodified runtime should report `numFramesToGenerateMax == 1` for that adapter/driver configuration;
- do not claim x6 support merely because the Streamline 2.14.16 headers can represent it.

Independent public evidence does establish that DLSS 4.5 x6 exists on GeForce RTX 50-series systems, with five generated frames per real frame. That evidence does not transfer to the RTX 4070 SUPER.

### 4.2 Unlocker behavior

Acceptable wording:

- “The configured multiplier is active in the integration logs.”
- “The presentation pipeline reports N presented frames per real frame.”

Unacceptable wording without independent evidence:

- “The GPU supports the mode in stock drivers.”
- “The user-visible frame rate is truly N× native rendering.”

Independent proof requires at least FrameView/display-change timing and preferably high-speed camera/photo-diode or frame-content evidence showing the intended real/generated cadence. See [VALIDATION_MATRIX.md](VALIDATION_MATRIX.md).

## 5. Required frame-generation inputs

FG requires the final color backbuffer, depth, and motion vectors. The backbuffer is intercepted through the swap-chain proxy; depth and MVs must be tagged. In practice HUDless/UI data are quality-critical even if the plugin can run without them.

| Input | Requirement for correct operation |
|---|---|
| Final color/backbuffer | Intercepted automatically. Optionally tag `kBufferTypeBackbuffer` only to communicate a subrect; resource pointer may be null because SL knows the presented backbuffer. |
| Depth | Same depth basis as DLSS SR and motion generation. Correct inversion and matrix compatibility required. |
| Motion vectors | Dense vectors including camera and dynamic-object motion. Same underlying requirements as SR, but errors are often more visible in interpolation. |
| HUDless color | Full scene before UI/HUD, same color space/post-processing as final backbuffer. Size/extent should exactly match backbuffer or active subrect. |
| UI alpha or UI color+alpha | Alpha is zero where no UI exists and non-zero over UI. Prefer alpha-only for performance. If both are tagged, alpha-only is used. |
| Bidirectional distortion field | Optional, only when strong lens/post distortion means distorted color and undistorted depth/MV must be reconciled. |
| Camera/common constants | Correct once per frame, matched to presented frame identity. |
| Reflex/PCL markers | Required for frame identity and latency integration. |

Lifecycle guidance: first tag FG inputs `eValidUntilPresent`. If testing proves contents are overwritten before present, use `eOnlyValidNow` or `eValidUntilEvaluate` selectively. Excess volatile tagging makes Streamline copy resources and wastes VRAM.

When input validity cannot be guaranteed — loading, pause, full-screen menu, cutscene, resolution transition, emulator reset, missing HUDless copy, stale guest velocity — set affected tags to null rather than presenting stale data. In ambiguous cases disable FG.

## 6. HUDless/UI composition rules

HUDless and UI inputs must obey a compositing relationship. The guide expresses it as:

`FinalColor.RGB = UI.RGB + (1 - UI.Alpha) * Hudless.RGB`

Thus UI color must be premultiplied by alpha when color+alpha is supplied. UI alpha must be single-channel 0-1. The UI/HUD resources should match the backbuffer extent/resolution. Do not use a low-precision alpha format such as R10G10B10A2 for color+alpha.

If both HUDless and UI alpha are valid, `DLSSGOptions::enableUserInterfaceRecomposition = eTrue` lets FG interpolate scene and UI separately before compositing, improving static UI clarity at some memory/performance cost.

FG can attempt automatic full-screen menu detection if `kBufferTypeUIColorAndAlpha` is supplied and `eEnableFullscreenMenuDetection` is set, but this is heuristic. The application should still explicitly set `eOff` in pause/settings/loading states.

## 7. Distortion, dynamic resolution, HDR

### 7.1 Bidirectional distortion

Use only for strong distortion effects. Requirements include four channels, signed equal-precision channels, recommended half-resolution, RG undistorted displacement and BA distorted displacement in normalized pixel space consistent with MV scale. Supply `PrecisionInfo` when using low precision. If this tag is present, depth/MVs must be undistorted while final color is distorted, and HUDless/UI blending must still match final color.

### 7.2 Dynamic resolution

FG supports varying depth/MV extents when `eDynamicResolutionEnabled` is set. The final color buffer or active subrect must remain fixed in size. `dynamicResWidth/Height` choose the fixed processing resolution and must not change every frame. If zero, the guide says FG defaults to half of final color/subrect resolution. Clear the flag when dynamic resolution is not active.

### 7.3 HDR

For HDR, the guide recommends UINT10/RGB10 with HDR10/BT.2100. FP16/scRGB is documented as unsupported for FG because of compute/bandwidth cost. `DLSSGStatus::eFailHDRFormatNotSupported` indicates violation.

## 8. Swap-chain and presentation requirements

When `sl.dlss_g` is loaded:

- the application receives a proxy swap chain while Streamline owns an internal real swap chain;
- the host renders off-screen rather than directly owning final swap-chain buffers;
- Streamline creates an additional graphics queue and presents asynchronously;
- D3D integrations must call `GetCurrentBackBufferIndex` through the hooked path, or status bit `eFailGetCurrentBackBufferIndexNotCalled` can appear;
- multiple independent swap chains are not supported for DLSS-G. All FG viewports must write to the same backbuffer.

### 8.1 Frame-latency waitable object

The internal swap chain is created with `DXGI_SWAP_CHAIN_FLAG_FRAME_LATENCY_WAITABLE_OBJECT`. Ownership depends on whether the host requested that flag:

- **Host did not request it (recommended):** Streamline's pacer owns the waitable object. The host must not call `GetFrameLatencyWaitableObject` or `SetMaximumFrameLatency`; doing so competes for the same signals even if a non-null handle is returned.
- **Host requested it:** host owns pacing and must manage frame latency itself. Streamline initially raises the limit to its internal backbuffer count; the host's later `SetMaximumFrameLatency` wins.

Preferred pacing is `slReflexSleep`; use `ReflexOptions::frameLimitUs` when a fixed cap is required.

### 8.2 Resize, mode transitions, and toggling

Set `DLSSGMode::eOff` before resize, maximize/minimize, fullscreen transitions, output changes, or any operation that can deadlock `Present`. NVIDIA recommends recreating the swap chain every time FG is switched on or off because leaving the plugin loaded while off still pays off-screen/copy/queue synchronization overhead. The guide pseudocode waits for GPU idle, releases backbuffers and swap chain, changes feature-loaded state, then recreates the chain and obtains either proxy or native buffers.

For live emulator menus, treat “live switching without recreation” as a deviation requiring explicit validation, not as stock-correct behavior.

## 9. Pacing and frame-time interpretation

The Streamline pacer schedules both real and generated frames. For quality measurement:

- `MsBetweenPresents` records internal present calls and does not include hardware display-delay control;
- `MsBetweenDisplayChange` is the preferred FrameView metric for actual visible pacing;
- a nominal xN multiplier is not a guarantee of evenly spaced scanout;
- generated frames can be dropped;
- high multipliers at low refresh rates can increase latency because output outpaces display scanout.

The 2.14.16 guide says the maximum multiplier is x6 and warns that with VSync at 60 Hz, above x4 is a high-latency regime; at 75 Hz, above x5 is high latency. Treat those as latency guidance, not proof of support on a given GPU.

## 10. VSync and display mode

When supported, application-controlled VSync uses ordinary present `SyncInterval` values 0 or 1. Intervals greater than 1 are clamped with a warning. VSync with FG is D3D12-only in the documented limitations and not supported on GeForce NOW. NVIDIA Control Panel force-on/force-off overrides application choice.

Low-latency VSync requires Independent Flip (IFLIP). If FrameView `PresentMode` is composed rather than `Hardware: Independent Flip`, high latency is expected. Overlays, resolution mismatch, or forced DWM composition can prevent IFLIP.

Dynamic MFG target handling needs care: the SDK says `dynamicTargetFrameRate` is ignored when VSync is enabled, while NVIDIA's public app documentation describes Dynamic mode as not compatible with frame limiters and VSync in the app override context. Do not design a host feature that depends on combining them without runtime validation.

## 11. Dynamic MFG

`DLSSGMode::eDynamic` lets Streamline adjust the number of generated frames toward a target. Rules in SDK 2.14.16:

- probe `bIsDynamicMFGSupported` before exposing it;
- `numFramesToGenerate` is ignored in dynamic mode;
- `dynamicTargetFrameRate = 0` auto-detects the current monitor refresh rate;
- a positive value is a custom FPS target;
- support is currently documented as D3D12-only;
- the local guide names driver version 595.41 as a minimum for support. NVIDIA's public DLSS 4.5 app rollout separately says 595.97 or newer is needed for the complete public app feature set. Always trust runtime probing over either documentation number.

For emulator UI, label Dynamic MFG separately from fixed xN. Do not display a fixed multiplier while dynamic mode is active unless also displaying the current measured/generated count.

## 12. Runtime status and failure handling

`DLSSGStatus` bits:

- `eOk` — normal;
- `eFailResolutionTooLow` — output below minimum dimension;
- `eFailReflexNotDetectedAtRuntime` — Reflex markers/activity missing;
- `eFailHDRFormatNotSupported` — unsupported HDR format;
- `eFailCommonConstantsInvalid` — invalid/missing camera/common constants;
- `eFailGetCurrentBackBufferIndexNotCalled` — D3D integration did not use the required hooked backbuffer-index call.

A non-ok status is not cosmetic. Disable FG, null questionable tags, inspect logs, fix integration, and only then re-enable. Development builds may show pink overlay or warnings; production behavior must not depend on on-screen debug indicators.

Use `slDLSSGGetState` sparingly for pacing counts. Do not set `eRequestVRAMEstimate` per frame; it is expensive. When estimating VRAM, fill resolution/format/backbuffer fields in `DLSSGOptions` and treat the returned number as approximate.

## 13. Emulator integration checklist

Minimum correct sequence per host presented frame:

1. Establish host frame token.
2. Mark Reflex/PCL simulation/render/present phases with the same frame identity.
3. Set constants once; do not rewrite camera matrices multiple times for one frame.
4. Finish/ordered-submit work producing depth, MVs, HUDless, UI, and final color before tagging.
5. Tag resources with correct D3D12 states and lifecycles.
6. Ensure proxied `GetCurrentBackBufferIndex` and proxied `Present` are used.
7. Call `slDLSSGSetOptions` on the presenting thread or synchronize it with present.
8. Query state/status at controlled intervals, not as a substitute for independent pacing validation.
9. On pause/loading/menu/cutscene or invalid input, null tags and usually set mode off.
10. On resize/mode switch, disable FG and preferably recreate the swap chain.
11. On shutdown, disable FG, release presenter/resources in correct order, flush GPU, and call `slShutdown` before destroying device objects.

## 14. What not to infer

- Do not infer real frame output from FPS alone.
- Do not infer correct interpolation from `numFramesActuallyPresented` alone when an unlocker is present.
- Do not infer x6 support from SDK headers, a menu option, or `numFramesToGenerate=5` being accepted.
- Do not infer correct visual quality from absence of crashes.
- Do not use FG frames as evidence that base emulation or SR inputs are correct; validate base rendering and SR with FG off.
