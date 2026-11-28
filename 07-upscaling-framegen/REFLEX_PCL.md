# Reflex and PC Latency (PCL) integration

Primary evidence: `docs/ProgrammingGuideReflex.md`, `docs/ProgrammingGuidePCL.md`, `include/sl_reflex.h`, `include/sl_pcl.h`, and the DLSS-G guide. Exact citations are in [EVIDENCE_MAP.md](EVIDENCE_MAP.md).

## 1. Why Reflex is mandatory with DLSS-G

DLSS Frame Generation delays and sequences real frames so generated frames can be inserted in temporal order. Streamline's DLSS-G guide says Streamline Reflex integration is required and that a separate, non-Streamline Reflex SDK integration cannot be used with DLSS-G. If Reflex activity is absent, `DLSSGStatus::eFailReflexNotDetectedAtRuntime` can be reported.

Reflex and PCL are related but distinct:

- **Reflex low latency** is NVIDIA-hardware/driver dependent and controlled by `ReflexOptions::mode`.
- **PCL Stats** is hardware/vendor independent and uses markers to measure PC latency.

The host should call `slReflexSleep` and `slPCLSetMarker` consistently even when Reflex low-latency mode is off, as long as the features are supported. Do not skip markers merely because the user disabled low-latency mode.

## 2. Configuration

Call `slReflexSetOptions` at least once after feature initialization, even when using `eOff`:

- `ReflexMode::eOff` — low-latency mode off;
- `ReflexMode::eLowLatency` — on;
- `ReflexMode::eLowLatencyWithBoost` — on plus boost;
- `ReflexOptions::frameLimitUs` — frame cap in microseconds, independent of mode; zero disables the cap;
- `useMarkersToOptimize` — leave false unless specifically advised by NVIDIA;
- `virtualKey`/`idThread` — special PCL message configuration; most integrations should use defaults.

Use `slReflexGetState` for UI and diagnostics. `lowLatencyAvailable` controls whether the Reflex UI should be exposed; it does **not** mean the application should skip sleep/marker calls.

## 3. Frame identity rules

Every marker and sleep call takes a `sl::FrameToken`. The token must identify the frame being simulated/rendered/presented. Streamline's general frame-tracking guide places token acquisition at the same point as simulation start.

For DLSS-G, the frame index represented by the present-start and present-end markers must match the frame whose constants were set and whose resources are being presented. A common DLSS-G diagnostic is “common constants cannot be found for frame N”; the guide says this means present markers and constants are out of sync.

Emulator-specific caution: do not use the guest's raw emulated frame counter if host compositing, frame skip, asynchronous rendering, or multi-threaded presentation changes the frame domain. Create a monotonic host presentation frame ID and carry it with the frame object.

## 4. Canonical per-frame ordering

A normal single-threaded or tightly synchronized frame should look like this:

```text
obtain FrameToken for host frame N
slReflexSleep(N)                       ; once per frame, before simulation/input sampling where architecture permits
PCL eSimulationStart(N)
handle input / game or guest-system simulation
PCL eSimulationEnd(N)

PCL eRenderSubmitStart(N)
record/submit rendering work for frame N
set SL constants, tags, SR evaluate as appropriate
PCL eRenderSubmitEnd(N)

PCL ePresentStart(N)
call proxied swap-chain Present for frame N
PCL ePresentEnd(N)
```

The exact CPU thread may vary. In a decoupled emulator, markers must travel with the frame object across threads. The underlying Reflex guidance places sleep immediately before simulation/input sampling so input is sampled as late as practical; the Streamline guide intentionally leaves the precise insertion point application-specific, but its example obtains the frame token at new-frame start and then calls sleep. Call sleep **at most once per frame**; if the emulator restarts a frame after sleeping, do not sleep again for the restarted attempt. Do not compress all markers into a single pre-present block except as a temporary diagnostic; that destroys the latency phase information PCL is meant to measure and weakens validation.

## 5. PCL marker inventory

Important `sl::PCLMarker` values in `sl_pcl.h`:

| Marker | Meaning / placement |
|---|---|
| `eSimulationStart` | beginning of frame simulation/input processing |
| `eSimulationEnd` | end of frame simulation |
| `eRenderSubmitStart` | start of render command generation/submission phase |
| `eRenderSubmitEnd` | end of render submission phase |
| `ePresentStart` | immediately before present |
| `ePresentEnd` | immediately after present call returns/queues |
| `eTriggerFlash` | trigger Reflex flash indicator, normally input-click driven |
| `ePCLatencyPing` | response marker for PCL synthetic input ping |
| `eOutOfBand*` | markers for asynchronous/out-of-band render or present paths |
| `eControllerInputSample` | controller sampling event |
| `eCameraConstructed` | camera data constructed for frame |
| latewarp/vendor/batch markers | specialized paths; do not use unless implementing those paths |

`eInputSample` is removed/deprecated in this Streamline generation.

## 6. PCL ping messages

PCL periodically posts a Windows message whose ID is exposed as `PCLState::statsWindowMessage` (and is also represented in Reflex state in older integration patterns). When the application message pump sees it:

1. call `slPCLSetMarker(ePCLatencyPing, frame)` immediately if the current frame is known; or
2. queue/set a flag so the next simulation sends the ping marker; or
3. if the ping arrives before simulation start, obtain a token for `currentFrame + 1` and mark that next frame.

The exact CPU timestamp of the marker call is less important than selecting the frame that actually consumes the synthetic input. Emulator input paths often translate host input into guest input asynchronously; annotate the host frame on which the input becomes visible to emulation, not merely the interrupt/message time.

## 7. `slReflexSleep` and frame limiting

`slReflexSleep(frame)` blocks until the driver-computed appropriate frame-start time. It should be called for every frame when the feature is supported, including when low-latency mode is off. This is also the preferred frame-start pacing mechanism with DLSS-G.

`frameLimitUs` can implement a fixed frame-rate cap through the driver. It is independent of low-latency mode. Interaction rules to validate:

- Using both driver-aware frame limiting and DLSS-G pacing can be legitimate when documented, but third-party or ad hoc CPU limiters can interfere.
- Dynamic MFG public app behavior is documented as incompatible with frame limiters/VSync in the NVIDIA-app override context. Do not assume compatibility; probe and validate.
- If the host owns the DXGI frame-latency waitable object by explicit swap-chain flag request, it is responsible for frame latency. Otherwise do not compete with the SL pacer for that waitable object.

## 8. Reflex camera data

Streamline 2.14.16 exposes:

- `slReflexSetCameraData(viewport, frame, ReflexCameraData)` — current and previous world/view/clip matrices;
- `slReflexGetPredictedCameraData(viewport, frame, ReflexPredictedCameraData)` — predicted upcoming camera data.

These APIs are relevant to latency-sensitive rendering and late-stage camera correction, but they are not a substitute for correct SL common constants or motion vectors. An emulator with approximate/synthetic camera matrices should not pretend predicted camera correction is validated.

## 9. Verification expectations

NVIDIA's Reflex QA guide expects, among other things:

- Reflex low-latency default state is On when available;
- Off/On/On+Boost modes function;
- PCL latency is non-zero;
- sleep is still called when low latency is off;
- markers/timestamps continue updating in all modes;
- Reflex test passes with FG and with Reflex modes;
- flash indicator responds to left mouse input where driver-controlled flash is active;
- non-NVIDIA hardware can still produce non-zero PCL even though Reflex low-latency UI is hidden.

The verification HUD fields include simulation interval/end, render start/end, present start/end, driver start/end, OS queue start/end, and GPU start/end. All should be non-zero and ordered start < end. Emulator validation should additionally compare these timings with host frame-span logs to detect reused or out-of-order frame IDs.

## 10. Emulator integration recommendations

1. Put marker emission in the host frame scheduler, not in a guest HLE hook where frame identity is ambiguous.
2. Store token, simulation timestamps, render-submit timestamps, and present timestamps in one immutable frame record.
3. If simulation and rendering are decoupled, use a bounded queue: exactly one simulation start/end pair, one render-submit start/end pair, and one present start/end pair per host frame. Do not reuse IDs when render runs ahead.
4. Use out-of-band markers only for genuinely separate asynchronous present/render paths and document the mapping.
5. Do not treat `slReflexSleep` as optional performance tuning. With FG, it is part of the correct presentation contract.
6. Validate latency mechanically using Reflex tools or FrameView when available; visually smooth output is not evidence of correct latency integration.
