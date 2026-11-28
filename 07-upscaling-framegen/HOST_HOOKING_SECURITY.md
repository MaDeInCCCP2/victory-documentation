# Host hooking, lifecycle hardening, security, and provenance

## 1. Threat model for an emulator host

Streamline integration loads multiple native DLLs into the emulator process and gives some of them influence over graphics object creation, presentation, timing, and GPU work. The relevant threats are broader than “DLSS artifacts”:

1. **DLL replacement/hijacking:** attacker or installer places an unsigned/malicious `sl.interposer.dll` or plugin in a searched directory.
2. **Weak search paths:** relative paths, user-writable plugin directories, or ambiguous next-to-exe layouts cause unintended modules to load.
3. **Dependency confusion:** optional feature DLLs or NGX DLLs are resolved from unintended locations.
4. **Untrusted third-party proxy/patcher:** an MFG unlocker or compatibility shim intercepts NVIDIA/runtime calls and changes reported capabilities.
5. **False provenance telemetry:** a patched runtime reports success/capability through the same path it patches, causing the host to mislabel unofficial behavior as stock support.
6. **Lifecycle crashes:** asynchronous presentation or proxy objects outlive the host device/swap chain, producing fail-fast exits, deadlocks, or access violations.
7. **Overlay/tool conflicts:** injected overlays and capture tools make assumptions about swap chains, queues, or COM identity that FG violates.
8. **OTA drift:** runtime components change behavior outside emulator release control.

Security design must therefore cover both “did we load NVIDIA's code?” and “can we trust what the loaded graph tells us?”

## 2. NVIDIA-signed module verification

The SDK states that production modules in `bin/x64` carry two signatures: a normal Windows certificate chain and a custom NVIDIA signature intended for cases where OS trust is compromised. The host guidance is:

- validate `sl.interposer.dll` with `WinVerifyTrust` at startup;
- validate the nested NVIDIA signature using `sl::security::verifyEmbeddedSignature` when using NVIDIA-supplied binaries;
- always pass a **full path**; relative paths are explicitly disallowed;
- do not ship unsigned development or self-built interposer/plugin binaries in production.

the Streamline SDK `sl_security.h` header implements the reference flow: it loads `wintrust.dll` from System32, verifies the primary embedded signature, requires exactly one secondary signature, and checks that the nested signature chains to NVIDIA. the Streamline SDK secure-loading implementation shows the intended pattern: verify first, then `LoadLibraryW`.

### 2.1 Emulator policy

A robust emulator should implement this policy:

1. Resolve the exact intended module path itself; never rely on default DLL search order.
2. Canonicalize the path and reject relative paths, UNC paths unless explicitly supported, reparse-point surprises, and user-writable install locations for production builds.
3. Verify Windows Authenticode and NVIDIA nested signature before loading.
4. Record module path, size, SHA-256, Authenticode signer, and Streamline/NGX runtime versions.
5. Use `LoadLibraryExW` with restrictive flags such as `LOAD_LIBRARY_SEARCH_SYSTEM32` and `LOAD_LIBRARY_SEARCH_DLL_LOAD_DIR` where appropriate.
6. Use explicit absolute `Preferences::pathsToPlugins` entries rather than broad PATH inheritance.
7. On any verification failure, fail closed: no partial Streamline mode, no hooks, no fallback to an unsigned copy.

Development builds may use unsigned/self-built SDK modules only in isolated, clearly marked configurations. The host UI/log should display “unsigned Streamline development modules” whenever signature checks are intentionally disabled.

## 3. OTA and supply-chain reproducibility

Streamline preference defaults include OTA flags. NVIDIA positions OTA as forward compatibility, but emulator releases need deterministic provenance. Choose one policy explicitly:

### Reproducible release policy — recommended default

- clear `eAllowOTA` and `eLoadDownloadedPlugins`;
- ship a fixed, signed Streamline/NGX set;
- pin expected hashes in the installer or manifest;
- log `slGetFeatureVersion` and binary file versions;
- update DLSS components only through reviewed emulator updates.

### OTA-enabled policy — only with safeguards

- document NVIDIA as a runtime supply-chain dependency;
- ensure downloaded-plugin storage is not writable by ordinary users/other applications beyond what the OS/vendor model requires;
- verify signatures before load and rely on the signed interposer's plugin verification rather than bypassing it;
- record actual loaded versions and expose them in diagnostics;
- provide a supported way to roll back or disable OTA for regression isolation.

Whichever policy is selected, do not silently switch behavior between debug and release builds.

## 4. Manual hooking security and correctness boundary

Manual hooking is also an attack-surface reduction technique: only chosen interfaces become proxies rather than all graphics API traffic. The design rules are strict:

1. Opt in with `PreferenceFlags::eUseManualHooking`.
2. Call `slInit` before any hookable DXGI/D3D operation.
3. Upgrade native interfaces immediately after creation and before invoking methods Streamline hooks.
4. Route only hook-listed methods through proxies.
5. Use native interfaces for all unrelated calls and for third-party libraries/NVAPI.
6. Do not hand proxies to overlays, capture tools, guest-code translation layers, or unrelated subsystems.
7. Do not let guest-controlled code choose arbitrary function pointers into host proxy methods.
8. Ensure `presentCommon()` executes once per frame through correct swap-chain upgrade; otherwise bookkeeping and garbage collection fail.

Relevant D3D12/DXGI hooked surface in 2.14.16:

- factory swap-chain creation methods;
- swap-chain `Present`, `Present1`, `GetBuffer`, `GetDesc`, resize methods, current-backbuffer-index, fullscreen-state;
- device `CreateCommandQueue`.

A hook table should be generated in the host with three columns: native method, proxy method required?, owner/test. Tests should prove that the proxy is used exactly where required and nowhere unexpected.

## 5. Third-party MFG unlocker risk assessment

Risks:

1. **Unverified native code:** unlike NVIDIA modules, it may have no trusted NVIDIA/Authenticode chain suitable for this trust boundary.
2. **Proxy-dll semantics:** installation often uses names such as `version.dll`, `winmm.dll`, or `dxgi.dll`; these are classic loader-interception positions.
3. **Behavioral patching:** it intentionally changes feature exposure/options/state. That is the point of the tool, but it invalidates stock-capability inference.
4. **Anti-cheat/online risk:** public troubleshooting material says it is not supported in games with anti-cheat. Even if an emulator is offline, copied proxy-DLL techniques can trigger security software or platform policy.
5. **Malware reputation uncertainty:** public issue reporting for one release line described Windows Defender/generic VirusTotal detections for a specific v1.7.1 binary, while a maintainer said an earlier v1.7.0 scanned clean and pinned it. That is not proof of malice or safety; it is proof that provenance must be pinned and scanned.
6. **Measurement poisoning:** if it intercepts DLSS-G state, then `numFramesToGenerateMax`, successful set-options, and frames-presented counters may reflect the patch rather than NVIDIA's unmodified runtime.
7. **Stability:** compatibility documentation itself acknowledges crashes, freezes, black screens, and artifacts can occur.

Mandatory policy if retained for experimentation:

- user opt-in only, never enabled by default and never required for the base emulator;
- exact version and SHA-256 pinned by the project;
- local file scanned and verified against the pinned hash before load;
- no automatic download at runtime;
- no use in anti-cheat/online contexts;
- logs and UI must label the mode “third-party MFG unlocker active”;
- support/capability claims must carry the same label;
- provide a clean no-unlocker control run in every validation report;
- do not ship it in a production package without explicit legal/security review.

On RTX 4070 SUPER, stock x6 must be described as unsupported/unproven. Unlocker x6 is unofficial even if it appears to run.

## 6. Shutdown and fail-fast hazards

Streamline lifecycle errors often surface at process teardown rather than during the frame that caused them. Relevant SDK rules:

- call `slShutdown()` before destroying DXGI/D3D/Vulkan instances, devices, and other engine components;
- do not call SL after shutdown;
- flush command lists before `slFreeResources` if an evaluate is pending;
- do not invoke graphics APIs concurrently with `slSetFeatureLoaded`;
- disable FG before resize/mode operations that can deadlock present;
- ensure per-frame `presentCommon()` bookkeeping occurs in manual-hooking mode;
- null tags before resources are destroyed or become invalid.

### 6.1 Required shutdown sequence

For a robust emulator host:

```text
user/emulation shutdown request
-> stop new frame starts
-> finish or cancel in-flight emulation/render work deterministically
-> set DLSS-G mode eOff on presenting thread
-> flush/fence all graphics queues that may reference SL inputs/evaluates
-> clear/null resource tags for resources being released
-> release swap-chain/backbuffer/presenter references in dependency order
-> optionally slFreeResources per feature after pending command lists are flushed
-> avoid concurrent DXGI/D3D calls while feature load state changes
-> slShutdown()
-> destroy native DXGI/D3D objects
-> never call SL again in this process
```

If any step cannot complete because the GPU is hung, log a lifecycle failure and terminate deliberately through the emulator's controlled crash/hang path. Do not accidentally rely on process teardown to unload DLLs in an unknown order.

### 6.2 Fail-fast instrumentation

Record at minimum:

- whether shutdown was user-initiated, error-initiated, menu restart, or crash;
- whether FG was active;
- whether swap chain was proxied;
- last present frame token and last `DLSSGState.status`;
- pending queue/fence values;
- order of presenter release, tag clearing, `slFreeResources`, `slShutdown`, device release;
- final process exit code.

The validation matrix should require both clean shutdown and adversarial shutdown (during FG active, during resize, after mode toggle, after fallback, after unlocker load failure).

## 7. Build and packaging controls

1. Keep third-party binaries outside the pristine NVIDIA SDK directory or mark them unmistakably.
2. Generate a release manifest with file names, sizes, SHA-256 hashes, signer identities, and source URLs/version strings.
3. Reproducibly compare shipped binaries to the manifest at build/package time.
4. Do not execute SDK utilities, game builds, or emulator binaries as part of documentation generation or provenance verification.
5. Separate development-only DLLs, debug HUD/registry settings, and production packages.
6. Preserve PDB/symbol availability internally without shipping unnecessary symbols.
7. Require code review for changes to load paths, hook tables, signature checks, OTA flags, or shutdown ordering.

## 8. Security acceptance criteria

- Stock startup refuses an unsigned or wrongly signed `sl.interposer.dll`.
- Stock startup does not silently load an unlocker.
- All loaded modules and versions appear in diagnostics.
- A no-unlocker control run probes stock capability.
- Unlocker runs are labeled and never used to make stock support claims.
- Shutdown exits cleanly with FG off/on, with and without unlocker, in supported configurations.
- No lifecycle workaround depends on `TerminateProcess` for normal user exit.
