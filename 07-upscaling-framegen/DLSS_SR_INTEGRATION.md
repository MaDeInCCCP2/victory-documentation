# DLSS Super Resolution integration for emulator rendering pipelines

Primary evidence: `docs/ProgrammingGuideDLSS.md`, `include/sl_dlss.h`, `docs/DLSS Programming Guide.pdf` version 310.6.0, `source/plugins/sl.dlss/dlssEntry.cpp`, and common constants/resource definitions in `include/sl_consts.h` / `include/sl_core_types.h`. Exact citations are in [EVIDENCE_MAP.md](EVIDENCE_MAP.md).

## 1. What DLSS SR replaces

DLSS Super Resolution replaces the emulator's primary upscale/anti-alias reconstruction pass for the main scene. It is not a generic sharpen filter and must not be applied independently to secondary outputs such as shadows, reflections, capture thumbnails, or intermediate guest surfaces.

The underlying DLSS guide places evaluation in post-processing, before tone mapping and as early as practical. In an emulator, that ideal may conflict with the host compositor design: the guest may produce an already post-processed or tone-mapped image. Treat this as a pipeline-quality limitation, not as a fatal API error. If only LDR/post-tonemap input is available, validate color banding, ghosting, and exposure behavior explicitly and consider exposing the mode as experimental.

## 2. Required and optional inputs

### 2.1 Strictly required Streamline tags

`source/plugins/sl.dlss/dlssEntry.cpp` treats these four resources as mandatory and returns a missing-input error if absent:

| Streamline tag | Meaning | Dimensionality |
|---|---|---|
| `kBufferTypeScalingInputColor` | jittered, render-resolution scene color input | input/render resolution or dynamic subrect |
| `kBufferTypeScalingOutputColor` | full-resolution reconstructed output | final/output resolution or output subrect |
| `kBufferTypeDepth` | depth compatible with `clipToPrevClip` reconstruction | normally input/render resolution |
| `kBufferTypeMotionVectors` | per-pixel screen-space velocity | normally input/render resolution; high-resolution path exists |

The Streamline markdown says the same: depth, motion vectors, render-resolution input color, and final-resolution output color are required.

### 2.2 Optional inputs consumed by the local `sl.dlss` plugin source

The local source explicitly attempts to read these optional tags:

- `kBufferTypeExposure` — 1x1 exposure texture;
- `kBufferTypeTransparencyHint` — transparency/translucency hint;
- `kBufferTypeAnimatedTextureHint` — animated texture hint;
- `kBufferTypeReflectionMotionVectors` — reflection motion vectors;
- `kBufferTypeRaytracingDistance` — ray-hit distance;
- `kBufferTypeBiasCurrentColorHint` — bias-current-color mask;
- `kBufferTypeParticleHint` — particle mask.

Do not infer that every mask improves output. The DLSS 310.6 guide says the bias-current-color buffer has not been introduced for use with the latest models and should not be used, even though the Streamline source still forwards it to NGX. Use masks only after the base integration is clean and only for measurable artifacts.

### 2.3 Reactive/responsivity mask warning

`sl_core_types.h` defines `kBufferTypeReactiveMaskHint`, `kBufferTypeTransparencyAndCompositionMaskHint`, and `kBufferTypeResponsivityMask`, but the local `sl.dlss` plugin source does **not** consume those tags. `ResponsivityMask` is consumed in the DLSS-D/Ray Reconstruction plugin, not DLSS SR. NGX parameter constants for a DLSS responsivity mask exist, but the ordinary D3D/Vulkan DLSS eval helper structures in this SDK do not expose it.

Therefore:

- Do not claim that tagging `kBufferTypeReactiveMaskHint` affects DLSS SR in Streamline 2.14.16.
- Do not list a reactive mask as a required SR input.
- If the emulator can produce translucency/reactivity information, first test the tags actually consumed by the local plugin (`TransparencyHint`, `ParticleHint`, `AnimatedTextureHint`) and validate with before/after evidence.
- Treat any externally documented Unreal/NGX "reactive mask" behavior as engine/version-specific until proven in this exact SDK runtime.

## 3. Formats, precision, and usage flags

From the DLSS programming guide:

| Resource | Expected format/properties |
|---|---|
| Input color | any API-supported color format; semantic range matters more than container |
| Motion vectors | `RG32_FLOAT` or `RG16_FLOAT`; X/Y in R/G channels |
| Depth | one-channel or depth-stencil format such as `R32_FLOAT`, `D32_FLOAT`, `D24S8` |
| Output color | API-supported format, must be UAV-capable |
| Optional previous output | if supplied directly at NGX level, `RGBA16F` |
| Exposure | 1x1 texture; first channel sampled; `R16_FLOAT`-like precision preferred |
| Bias/masks | same resolution as relevant input; at least one usable R channel; binary 0/1 unless feature documentation says otherwise |

For host-allocated textures used by Streamline callbacks or internal copies, the general guide says textures need pixel-shader-resource and unordered-access capability. In D3D12 terms, plan for SRV-read and UAV-write usage even if a particular input is logically read-only.

## 4. Resource states at evaluation

The underlying DLSS guide expects:

- input color, depth, motion vectors, exposure/history/masks in shader-resource read state — for D3D12 effectively `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE` because DLSS uses compute;
- output color in UAV state — `D3D12_RESOURCE_STATE_UNORDERED_ACCESS`, with `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` at creation.

Streamline's plugin internally transitions resources to these states and then transitions them back to the states declared in their tags. Consequently, the host should **not** perform extra transitions solely for Streamline, but it **must** provide accurate current/future states in `sl::Resource`. This distinction is crucial in manual hooking:

- For resources used at evaluate time, the state must be correct on the command list at evaluate.
- For resources used later at present (notably FG inputs), the immutable state must be correct when present-time consumption occurs.
- If the same resource is used in different states at evaluate and present, tag it separately with the correct state for each consumption point.

Incorrect states may not crash immediately; they often appear as D3D12 debug-layer errors, corrupted reconstruction, or intermittent race artifacts.

## 5. Motion vectors

### 5.1 Semantics

Motion vectors map a pixel in the current frame back to its position in the previous frame. They are screen-space displacement values, signed, potentially fractional, and normally expressed in pixels at render resolution. DLSS expects dense motion information: camera motion plus moving object motion. For DLSS-G this is even more important because interpolation needs dynamic-object motion rather than camera-only reprojection.

The preferred underlying format is `RG32_FLOAT` or `RG16_FLOAT`. Do not feed packed/guest-specific velocity encodings directly; decode them into a supported floating-point texture first.

### 5.2 Scale and coordinate conversion

Streamline common constants define `mvecScale` as the factor that normalizes input motion vectors into approximately `[-1,1]` space. The Streamline plugin then converts that normalized representation back to pixel units for NGX using render width/height. Practical rules:

- If guest vectors are already pixel units at render resolution: `mvecScale = { 1.0 / renderWidth, 1.0 / renderHeight }`.
- If vectors are already normalized `[-1,1]`: `mvecScale = { 1, 1 }`.
- If vectors are UV-space `[0,1]` displacement or reversed direction, convert in the resolve shader rather than hiding sign errors in scale alone.

The Streamline constants also expose:

- `cameraMotionIncluded` — whether camera motion is already in the MV buffer;
- `motionVectors3D` — whether vectors are 3D;
- `motionVectorsDilated` — whether dilation has already been applied;
- `motionVectorsJittered` — whether vectors include subpixel jitter;
- `motionVectorsInvalidValue` — invalid sentinel if Streamline must compute camera motion.

If camera motion is absent, `sl.dlss` can run a compute pass using depth and `clipToPrevClip` to generate camera motion, but this is a fallback. An emulator that can reconstruct dense guest object velocities should provide complete vectors directly.

### 5.3 Thin geometry and missing velocity

Thin geometry that fails conservative raster coverage can leave holes or wrongly associate background motion with foreground reconstruction. Where the emulator knows the guest used alpha-tested wires, particles, or geometry shaders, consider conservative-raster motion-vector rendering or a resolve pass. Objects with no valid velocity are prime candidates for validated hint masks, not silent zero-motion assumptions.

## 6. Depth and camera constants

Depth is used for tracking/occlusion and, when required, camera-motion generation. The default interpretation is near=0/far=1 unless inverted depth is declared. Set `Constants::depthInverted` correctly. The depth buffer must be the same depth used to produce or validate motion vectors and must be suitable for `clipToPrevClip` reconstruction.

`sl::Constants` must be supplied once per frame, as early as possible, with matching frame token and viewport. Important fields:

- `cameraViewToClip`, `clipToCameraView`, `clipToPrevClip`, `prevClipToClip` — row-major matrices, without temporal jitter baked in;
- `jitterOffset` — pixel-space jitter at render resolution;
- `mvecScale` — normalization scale described above;
- `cameraPos`, `cameraUp`, `cameraRight`, `cameraFwd` — world-space camera data; FG's scene-change detection expects the rotation basis to be orthonormal;
- `cameraNear`, `cameraFar`, `cameraFOV`, `cameraAspectRatio`;
- `depthInverted`, `cameraMotionIncluded`, `motionVectors3D`, `reset`, `motionVectorsDilated`, `motionVectorsJittered`;
- `minRelativeLinearDepthObjectSeparation` — Constants version-2 optional heuristic, default 40.

Do not include jitter in projection matrices; pass it separately. Use the display/output aspect ratio for reconstruction correctness when internal render aspect differs dynamically.

**SDK documentation mismatch:** markdown copies of `Constants` still show `renderingGameFrames`, but `include/sl_consts.h` in this SDK does not contain that field. `APIChangesAndImprovements.md` says the "not rendering game frames" flag was removed. Do not compile against it. For menus/loading/cutscenes, disable FG or null invalid tags instead.

## 7. Jitter and temporal reset

DLSS relies on temporal subpixel sampling. NVIDIA recommends a Halton-style jitter sequence and enough phases to cover output pixels. The guide's starting formula is:

`totalPhases = basePhaseCount * (outputResolution / renderResolution)^2`

with base phase count often 8. Jitter offsets should remain within ±0.5 source pixel and be reported in render-resolution pixel units.

Set `Constants::reset` on the first frame after:

- scene/map/level transitions;
- camera cuts or teleports;
- large guest-memory or geometry discontinuities;
- resolution/extent changes;
- any frame where previous temporal history is not meaningful.

Incorrect reset use causes ghosting if too rare, or flicker/aliasing if too frequent.

## 8. Exposure and color range

For HDR input, provide a 1x1 exposure texture when available. It is preferred over auto-exposure. In Streamline, omitting `kBufferTypeExposure` or setting `DLSSOptions::useAutoExposure` true enables NGX auto-exposure. DLSS options also carry `preExposure` and `exposureScale` values.

The DLSS guide notes a preset-dependent caveat: exposure input is described as supported by presets J/K, while preset L always uses auto-exposure. Since Streamline 2.14.16 exposes presets J/K/L/M and mode-dependent defaults, the implementation must not assume a manually supplied exposure texture is honored for every preset. Log active presets and validate exposure sweeps visually.

Color expectations:

- LDR input must be in approximately perceptual encoding and normalized 0-1; linear values in LDR mode can produce banding/color shifts.
- HDR mode accepts high-range values and is appropriate when evaluating before tone mapping.
- Set `DLSSOptions::colorBuffersHDR` according to the actual input, not according to the display mode alone.

## 9. Options, modes, presets, and render size

`sl::DLSSMode` includes off, max-performance, balanced, max-quality, ultra-performance, ultra-quality, and DLAA. Before choosing internal render size, call `slDLSSGetOptimalSettings` with the desired mode and output dimensions. The returned `optimalRenderWidth/Height`, min, and max dimensions drive viewport allocation and dynamic-resolution bounds.

`slDLSSSetOptions(viewport, options)` must be called for the same viewport used for tagging/evaluation. Setting mode off disables the feature but does not necessarily release all memory; use `slFreeResources` after flushing pending work when memory must actually be reclaimed.

Preset notes in 2.14.16:

- A-D removed; E/F deprecated; G/H/I/N/O effectively reserved/not recommended;
- J and K are transformer-era choices; K is generally recommended/default for DLAA/quality/balanced;
- M is default for performance and L for ultra-performance in the bundled documentation;
- exact defaults can change through OTA, so log `slGetFeatureVersion` and avoid hard-coding quality assumptions.

`sharpness` is deprecated in the header even though older examples still mention it. If sharpening is required, implement a separately controlled post-process or NVIDIA Image Scaling integration rather than relying on DLSS sharpness.

## 10. Evaluation command-list sequence

A correct SR host sequence is:

1. At host frame start, obtain `FrameToken`.
2. Set common constants once for that frame/viewport.
3. Ensure color input, depth, MV, exposure/masks, and output extents match the current render/output sizes.
4. Ensure producing GPU work is already ordered before the tagging/evaluate command list.
5. Set or update `DLSSOptions` when the user mode/output size changes.
6. Tag inputs globally with `slSetTagForFrame` or pass local tags in the evaluate input array.
7. Save command-list state needed by subsequent host passes.
8. Call `slEvaluateFeature(sl::kFeatureDLSS, token, inputs, count, commandList)`.
9. Restore command-list state regardless of whether the emulator uses manual hooking; the default preference disables CL state tracking.
10. Submit in correct order; do not reuse or destroy inputs before their declared lifecycle permits.
11. Before `slFreeResources`, flush the exact command list containing the pending evaluate.

Pseudo-order within the emulated frame:

```text
guest scene/depth/velocity generation
-> host decode or resolve of guest velocity/depth if necessary
-> early post-process/input color at internal resolution
-> DLSS SR evaluate into output-resolution color
-> subsequent host post-processing/composition/UI as pipeline design requires
```

## 11. Dynamic resolution and extents

DLSS supports input dimensions changing per frame while output size remains fixed. Use `ResourceTag::extent` for the active subrect of every relevant input. Keep aspect ratio consistent with final output and update mip bias when internal resolution changes.

Preset L/M dynamic-resolution caveat from the DLSS guide: allocation/cost is driven by the maximum dimensions used at feature creation. If a frame exceeds the creation dimensions, internal reallocation can produce severe spikes. Initialize using the maximum intended dynamic range.

## 12. Emulator-specific failure modes

1. **Synthetic camera constants:** identity previous matrices or origin cameras can pass basic smoke tests but fail during real motion. Validate reprojection with moving-camera scenes.
2. **Guest velocity encoding:** console-specific packed velocity, reversed Y, clip-space velocity, or velocity at output resolution must be normalized/decoded correctly.
3. **Wrong color point:** using final composed output as SR input makes DLSS an expensive post-sharpening pass and can double-apply UI/post effects.
4. **Stale dynamic-resolution extents:** an extent that does not match the active internal resolution misaligns depth/MV/color and causes edge artifacts.
5. **Missing command-list state restore:** corruption often appears in the pass after DLSS rather than inside DLSS.
6. **Double jitter:** if the guest projection already includes jitter but matrices sent to SL also include it, reconstruction shakes or smears.
7. **Masked UI/overlay contamination:** SR input should not contain emulator UI, debug overlay, or on-screen display content.

## 13. Minimum acceptance bar

Before enabling SR by default in an emulator build, mechanically verify exact input sizes/formats/states and visually verify static accumulation, moving-camera reconstruction, moving-object motion vectors, exposure response, scene reset, resize, and fallback behavior. Do not use frame-generated output to judge SR correctness; disable FG for SR image-quality validation.
