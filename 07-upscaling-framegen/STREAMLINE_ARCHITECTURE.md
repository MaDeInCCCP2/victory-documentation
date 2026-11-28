# Streamline architecture for emulator hosts

Evidence: local Streamline SDK **2.14.16**, especially `docs/ProgrammingGuide.md`, `docs/ProgrammingGuideManualHooking.md`, `include/sl_core_api.h`, `include/sl_core_types.h`, `include/sl_hooks.h`, and `include/sl_version.h`. Exact citations are in [EVIDENCE_MAP.md](EVIDENCE_MAP.md).

## 1. Mental model

Streamline is not one monolithic DLSS library. It is a small plugin host with three layers:

1. **`sl.interposer.dll`** — exports core `sl*` APIs and, when desired, selected DXGI/D3D/Vulkan entry points. It loads feature plugins and can manufacture proxy COM objects.
2. **`sl.common.dll` plus feature plugins** — for example `sl.dlss.dll`, `sl.dlss_g.dll`, `sl.reflex.dll`, and `sl.pcl.dll`. Features are requested at initialization and are initialized only after a rendering device is known.
3. **NGX/runtime modules** — some features delegate to NVIDIA NGX DLLs such as `nvngx_dlss.dll` and `nvngx_dlssg.dll`. Streamline is therefore an integration and lifetime layer around feature-specific runtimes, not just a thin wrapper.

An emulator host should treat Streamline as a guest-facing frame/presentation subsystem with strict object lifetime rules. Do not treat it as a stateless compute library that can be loaded late, called opportunistically, and unloaded whenever convenient.

## 2. Loader and interposer integration choices

The SDK supports two broad integration styles:

### 2.1 Automatic/global interposition

The application links `sl.interposer.lib` or dynamically uses the interposer's DXGI/D3D/Vulkan exports. Streamline then sees broad API traffic and automatically tracks objects and hooks presentation. This is easiest for normal games but increases the amount of API traffic routed through proxies and can conflict with overlays, capture tools, third-party SDKs, and unusual emulator object models.

### 2.2 Manual hooking

The host creates native DXGI/D3D objects and opts into `sl::PreferenceFlags::eUseManualHooking`. It then explicitly upgrades only the objects Streamline must intercept. Manual hooking is the appropriate default for an emulator because emulator hosts often:

- create devices or command queues through translation layers;
- expose guest-shaped D3D12X/D3D12 objects rather than ordinary engine objects;
- interpose or virtualize DXGI themselves;
- have multiple present paths, test harnesses, windows, or headless modes;
- need deterministic failure isolation and provenance checks.

Manual hooking does **not** mean "no Streamline proxies". It means the host chooses exactly which native interfaces become proxies and exactly which calls cross proxy boundaries.

## 3. Core API objects and identities

### 3.1 Feature IDs

Feature IDs are `uint32_t` constants in `sl_core_types.h`, not a closed enum. Relevant IDs:

- `sl::kFeatureDLSS = 0` — DLSS Super Resolution
- `sl::kFeatureReflex = 3` — Reflex low latency
- `sl::kFeaturePCL = 4` — PC Latency stats
- `sl::kFeatureDLSS_G = 1000` — DLSS Frame Generation
- `sl::kFeatureCommon = UINT_MAX` — internal common feature, not directly requested by the host

Only features named in `Preferences::featuresToLoad` are requested. If the list is empty, no optional features load. PCL documentation says PCL is loaded by default similarly to common support, but the emulator should still check `slIsFeatureSupported(sl::kFeaturePCL, ...)` and resolve functions defensively.

### 3.2 `sl::ViewportHandle`

A viewport handle is an application-chosen integer wrapped in a versioned structure. Streamline does not allocate it. Use one stable handle per independent output viewport. FG currently expects all viewports to write to the same back buffer; an emulator with multiple guest display planes should not assume independent swap chains are supported.

### 3.3 `sl::FrameToken`

`slGetNewFrameToken` returns the identity used across constants, resource tags, evaluations, Reflex sleep, and PCL markers. A host can supply its own frame index when requesting the token. The token must represent the frame that will eventually be presented, not merely the current CPU task or command-list recording batch.

Emulator caution: guest frame numbers, host frames, command-list submissions, and presents are not necessarily one-to-one. Define a host presentation frame domain and map guest work into it explicitly. Never reuse one token for two different presented images. If a guest frame is dropped or an emulator frameskip occurs, still maintain monotonically consistent host frame identity.

### 3.4 `sl::Resource` and `sl::ResourceTag`

`sl::Resource` carries a native resource pointer plus API-specific metadata. In D3D12 the state field is mandatory and must be correct when Streamline actually uses the resource, not merely when the tag call is made. `sl::ResourceTag` associates the resource with a `BufferType`, a lifecycle, and an optional extent.

Lifecycles:

- `eValidUntilPresent` — preferred when the resource truly remains unchanged until present.
- `eValidUntilEvaluate` — valid through an evaluate call.
- `eOnlyValidNow` — volatile; Streamline may copy it. Use sparingly because copies cost VRAM and bandwidth.

Tags must be removed with a null resource before destroying or reusing long-lived resources. The GPU work that produces a tagged resource must already be ordered before the command buffer supplied to tagging.

### 3.5 Versioned structures

Streamline structures use embedded structure-type GUIDs and struct-version constants. Examples: `Preferences` is version 1, `Constants` is version 2, `DLSSOptions` is version 3, `DLSSGOptions` is version 5, and `DLSSGState` is version 4 in this SDK. An emulator written in Rust or another non-C++ language must reproduce size, alignment, version, and nested-structure layout exactly; do not copy layouts from older Streamline releases.

## 4. Versioning and capability model

`include/sl_version.h` defines SDK 2.14.16 and packs it into `sl::kSDKVersion`. Pass this value to `slInit` unless intentionally testing compatibility behavior.

There are four distinct version/capability questions:

1. **Compile-time SDK version** — headers and ABI layout.
2. **Plugin version** — query with `slGetFeatureVersion`; includes SL and, when applicable, NGX versions.
3. **General feature support** — query `slIsFeatureSupported` before and during adapter selection.
4. **Runtime feature state** — for example `slDLSSGGetState` reports `numFramesToGenerateMax`, dynamic-MFG support, status bits, minimum dimensions, VSync support, and frames actually presented.

Do not infer support from GPU marketing name, the presence of a DLL, or successful `slInit`. Support after device creation can be narrower than support reported immediately after `slInit`, because feature startup can fail once the real render API/device is known.

## 5. Initialization and feature lifecycle

Canonical ordering for a D3D12 emulator host:

1. Verify the full-path signature/provenance of `sl.interposer.dll` before loading it.
2. Resolve core exports.
3. Fill `Preferences` with explicit feature list, log callback, plugin paths, render API, manual-hooking flag, and frame-based tagging flag.
4. Call `slInit` very early and never inside `DLLMain`.
5. Enumerate adapters and call `slIsFeatureSupported` with each adapter LUID.
6. Create the native D3D12 device on the selected adapter.
7. Immediately call `slSetD3DDevice(nativeDevice)` even when manual hooking is used.
8. Upgrade required native interfaces immediately after creation and before calling methods Streamline hooks.
9. Resolve feature functions through `slGetFeatureFunction` only after device information has been supplied.
10. For each frame, obtain a token, set constants, tag resources, invoke PCL/Reflex/evaluate/present operations using the same identity.
11. On shutdown, quiesce GPU work, disable or unload features as appropriate, release references/tags, call `slShutdown()` before destroying DXGI/D3D objects, then make no further SL calls.

Important lifecycle distinctions:

- Requested features are loaded by `slInit` but are **not fully initialized** until device startup.
- `slSetFeatureLoaded(feature,false)` unhooks and effectively disables a feature; this is different from setting a feature mode to off.
- `slSetFeatureLoaded` must not race other DXGI/D3D/Vulkan calls. Flush the pipeline first.
- `slFreeResources` requires any command list containing a pending evaluate for that feature to be flushed first.
- Streamline defers some internal resource destruction to per-frame garbage collection. In manual-hooking mode, ensure the common plugin's `presentCommon()` path executes once per presented frame, normally by upgrading the swap chain correctly. Missing it causes bookkeeping failures and memory growth, especially around resize.

## 6. Manual D3D12 hooking contract

### 6.1 Interfaces to upgrade

For a D3D12 emulator using a normal DXGI presentation path, upgrade at least:

- `ID3D12Device` — needed for proxied `CreateCommandQueue`.
- `IDXGIFactory*` — needed because swap-chain creation APIs are hooked.
- `IDXGISwapChain*` obtained through the proxied factory — needed for present, resize, buffer access, and back-buffer-index hooks.

Call `slUpgradeInterface(&interfacePointer)` immediately after creating each base object. Use `slGetNativeInterface(proxy,&native)` to recover the underlying object when needed. The guide says to use native interfaces everywhere except APIs hooked by Streamline.

### 6.2 Hooked D3D12/DXGI methods

The 2.14.16 header lists these relevant hook IDs:

- Factory: `CreateSwapChain`, `CreateSwapChainForHwnd`, `CreateSwapChainForCoreWindow`
- Swap chain: `Present`, `Present1`, `GetBuffer`, `GetDesc`, `ResizeBuffers`, `ResizeBuffers1`, `GetCurrentBackBufferIndex`, `SetFullscreenState`
- Device: `CreateCommandQueue`

`eIDXGISwapChain_Destroyed` is internal and is not a host hooking target.

**Documentation mismatch:** the markdown manual-hooking guide's example hook list omits `GetDesc`, while `include/sl_hooks.h` includes `eIDXGISwapChain_GetDesc`. Treat the header as authoritative and route `GetDesc` through the proxy when Streamline is enabled.

### 6.3 Proxy-use rule

Route only hooked methods through the proxy. Examples:

- `proxySwapChain->Present(...)`, `ResizeBuffers(...)`, `GetBuffer(...)`, `GetCurrentBackBufferIndex()`, `GetDesc(...)`, `SetFullscreenState(...)`
- `proxyDevice->CreateCommandQueue(...)`
- native object for unrelated rendering, compilation, copy, fence, descriptor, root-signature, and third-party/NVAPI calls

Third-party libraries should not receive or retain SL proxies. The general guide documents a special query interface GUID for external code to detect proxies, but emulator code should prefer explicit bookkeeping over ad hoc `QueryInterface` discovery.

### 6.4 Command-list state restoration

After `slEvaluateFeature`, the host owns restoration of command-list state. Manual hooking removes the command-list proxy that could otherwise help. At minimum, save and restore:

- descriptor heaps;
- compute root signature and root descriptor tables/CBV/SRV/UAV/32-bit constants;
- pipeline state object;
- stream-output/state-object pipeline where applicable;
- any additional state the emulator knows its subsequent passes depend on.

Failure here often appears as corruption in unrelated post-processes, not as an immediate DLSS error.

## 7. Error handling model

Every core API returns `sl::Result`, but not every failure is synchronous. Interposer and present hooks can perform work later or asynchronously. Therefore:

- install `Preferences::logMessageCallback` and treat warnings/errors as first-class telemetry;
- enable verbose logging and console output in development only;
- record feature function resolution failures separately from evaluate failures;
- use DLSS-G's optional API-error callback for DXGI/Vulkan present errors, but return quickly because it runs on the present thread;
- never assume a successful return from `Present` means all asynchronously generated frames succeeded.

## 8. OTA and distribution architecture

The SDK defaults include OTA-related flags. NVIDIA presents OTA as a way to remain compatible with future hardware, but an emulator project must make an explicit reproducibility/security decision:

- **Reproducible/closed distribution:** clear `eAllowOTA` and `eLoadDownloadedPlugins`, ship known signed modules, pin hashes, and log exact versions.
- **OTA-enabled distribution:** document the update trust root, verify NVIDIA signatures on downloaded modules, control write permissions on plugin directories, and record which binary actually loaded.

The mandatory distribution set includes at least `sl.interposer.dll` and `sl.common.dll`; feature-specific modules are added as needed. If plugins are not beside the executable, `Preferences::pathsToPlugins` must contain absolute search paths.

## 9. Emulator-specific architecture recommendations

1. Maintain an explicit `SlObjectTable` mapping native device/factory/swap-chain pointers to proxy pointers, ownership, hook state, and destruction order.
2. Prohibit creation of a second present path unless it is explicitly enrolled in manual hooking. Streamline warns about multiple swap chains and DLSS-G does not currently support multiple independent swap chains.
3. Represent frame identity in one host-wide `PresentFrame` type; do not pass raw guest frame counters directly into Streamline.
4. Keep a fallback upscaler/presenter compiled and tested. If any Streamline initialization, provenance, support, or runtime-status check fails, fail closed to the fallback rather than partially hooking.
5. Make Streamline initialization transactional. If any mandatory stage fails after hooks are installed, unwind in reverse order and ensure future present calls use native paths.
6. Design shutdown before implementing enablement. Emulator test harnesses often use fast process termination; that is precisely where asynchronous FG queues, proxy swap chains, and DLL unloading can fail fast if lifecycle rules are ignored.
7. Keep the NVIDIA stock path usable without third-party patches. Any unlocker or proxy mod must be a separate, opt-in configuration layered above a clean stock integration.
