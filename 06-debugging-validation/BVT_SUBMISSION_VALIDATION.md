# Submission Validator, `.xbld`, and BVT Lessons for Emulator Validation

This document explains what the Xbox package Submission Validator proves, what it does not prove, which executable/package facts are relevant to an emulator loader, and how Build Verification Testing (BVT) behavior can be reused as emulator integration-test design. It is written for emulator developers. It is not a guide to submitting Xbox titles and does not assume access to Microsoft packaging tools, certification infrastructure, or sample content.

The central distinction is:

> Submission Validator and BVT validate title packages and testability for Microsoft's release pipeline. An emulator cannot use them as a compatibility verdict, but their checks expose many loader, package, installation, identity, and regression behaviors that real titles depend on.

---

## 1. What Submission Validator is

Submission Validator is a validation library invoked by the Xbox packaging workflow. It normally runs after a package is created; a subset of its checks can also be run against loose content before the expensive packaging step. It writes an XML log containing informational messages, warnings, and failures. Any failure makes the validator's overall result a failure, even when a particular publishing workflow permits the failure to be deferred temporarily.

Important operational facts:

- It is not primarily an interactive developer tool. It is part of package creation and submission preparation.
- Its rule set evolves independently of the packaging tools. The validator therefore checks whether the validator itself is current.
- Some checks depend on online version information. Without network access, validation can be incomplete or fall back to offline information.
- The log records the validator engine version and per-component findings. This separation matters: a package may be creatable and installable while still carrying validator findings.
- Automatic symbol-bundle creation is associated with the same packaging/validation flow. Missing or mismatched symbols are warnings or operational issues, not proof that a binary cannot execute.

For emulator purposes, Submission Validator is best understood as a *static and semi-static package conformance suite*. It inspects configuration, layout, executable properties, dependencies, component versions, package size, and selected content-organization rules. It does not execute the game in the way a compatibility test would.

---

## 2. What Submission Validator validates

The documented checks can be grouped into the following behavioral categories.

### 2.1 Validator and toolchain freshness

**Checks:** whether Submission Validator itself is current; whether the GDK used to compile or package the title is approved, deprecated, or unsupported.

**Behavioral meaning:** Microsoft treats toolchain provenance as part of package correctness. Even when a binary loads, a package built by an obsolete toolchain may encode outdated operating-system components, packaging metadata, or runtime assumptions.

**Emulator relevance:** the loader should record toolchain provenance when available and use it as a compatibility hint. It should not reject solely because provenance is old, missing, or unknown; retail and protected binaries in the wild will not always expose clean provenance.

### 2.2 Game OS and Microsoft component consistency

**Checks:** optional Microsoft-supplied components in the package are from the same SDK release; the embedded or referenced Game OS version is approved; component versions can be identified.

**Behavioral meaning:** titles ship a mixture of title code and redistributed platform components. Mismatched components may have incompatible ABI expectations.

**Emulator relevance:** imported module names, versions, and ordinals are more important than file version marketing strings. The emulator should bind imports by behavior and versioned interface contract, while logging inconsistencies in bundled system components. If a title carries its own platform DLLs, the emulator must decide whether to honor, shim, or ignore them; silently mixing incompatible versions is not acceptable.

### 2.3 `.xbld`-based GDK version extraction

**Checks:** executables are inspected for an embedded GDK version. If it cannot be found, the packaging-tool version may be used as a fallback for validation reporting.

**Behavioral meaning:** a package can contain binaries compiled by one toolset and packaged by another. Microsoft prefers compile-time provenance but accepts that it may be unavailable.

**Emulator relevance:** `.xbld` is a high-value provenance signal but not a reliable execution prerequisite. Parse it when present, preserve the raw data in diagnostics, and treat absence as normal rather than fatal.

### 2.4 Binary architecture and binary safety properties

**Checks:** console executables and DLLs must be native AMD64 binaries. Managed binaries, non-AMD64 binaries, retail-blocked dependencies, debug CRT dependencies, disabled ASLR, disabled high-entropy 64-bit ASLR, and `.textbss` sections are findings. ARM64 checks apply to PC packages that explicitly mark ARM64 executables.

**Behavioral meaning:** the console loader expects a narrow native-code x64 execution model. Debug-only dependencies are not valid retail runtime dependencies. Security-related PE flags matter because the platform expects address-space randomization and retail-loadable section layouts.

**Emulator relevance:** these checks map directly to loader validation:

- parse the PE machine type before mapping;
- distinguish native x64, ARM64, managed PE, and malformed PE inputs;
- enumerate imports before execution;
- report debug-only or otherwise unsupported dependencies;
- do not assume a DLL with a familiar name provides the console ABI;
- treat unusual sections such as `.textbss` as a warning that the binary may have been produced with non-retail compilation settings.

### 2.5 Import and dependent-file completeness

**Checks:** dynamically linked dependencies are present in the package layout or are declared as known framework dependencies. Missing dependent files are failures.

**Behavioral meaning:** console package installation does not turn a missing import into a lazy runtime surprise. Static dependency closure is part of package quality.

**Emulator relevance:** implement fail-fast import binding. At load time produce a precise report containing the importing module, missing module or symbol, whether the dependency is title-supplied or platform-supplied, and whether the failure is fatal. A missing optional import may be nonfatal only when the actual PE import structure and title behavior make it optional; do not apply that assumption broadly.

### 2.6 MicrosoftGame.config, identity, and executable declarations

**Checks:** identity fields, title ID/application ID consistency, visual asset references, executable declarations, target device family, architecture attributes, deprecated configuration entries, capability namespace correctness, single non-development application per package, and removal of development-only executables for certification packages.

**Behavioral meaning:** the executable file alone is insufficient. The launch environment is defined by package identity, the executable list, device-family targeting, capabilities, service configuration, and shell visuals.

**Emulator relevance:** the loader needs a package configuration model. At minimum it should capture identity, version, primary executable, target device family, architecture, capabilities, service configuration, and development-only markers. Do not choose an arbitrary EXE from a package when several are present.

### 2.7 Resources and localization files

**Checks:** a root `Resources.pri` is expected for localized applications; extra copies outside the root are failures or warnings because only the root copy is authoritative. Missing resource files produce a non-localized-application warning.

**Behavioral meaning:** resource lookup is location-sensitive. Extra copies can mask mistakes or create ambiguity for humans even if the runtime uses only one file.

**Emulator relevance:** implement deterministic resource-file selection. If multiple copies exist in extracted or loose content, log them and use the platform-correct root file. Resource absence should affect only features that truly need resources, not cause an unrelated crash.

### 2.8 Package size and chunk organization

**Checks:** maximum package size depends on distribution form; very large packages produce warnings or failures. Downloadable-content packages must mark the final chunk as a launch chunk. Mixed executable and non-executable data in chunks can produce optimization advisories. Launch-set sizes are reported.

**Behavioral meaning:** package organization determines what must be installed before launch, what can stream later, and how updates are delta-encoded. A package can be technically readable but operationally wrong for streaming installation.

**Emulator relevance:** even if the emulator initially mounts a fully installed package, it should preserve chunk metadata. Streaming installation is a title-visible behavior: file absence, chunk status, install progress, and dynamic chunk reordering can be observed by games. Do not flatten package contents into an unordered directory model if long-term compatibility is a goal.

### 2.9 Foreign or disallowed files

**Checks:** source files, object files, symbols, debug databases, legacy executable formats, thumbnail databases, extra registration files, and OS-owned filenames are disallowed or suspect in submission packages. The check is filename/extension based rather than a semantic scan of file contents.

**Behavioral meaning:** submission packages are expected to contain only shipping content. Some files are blocked because they expose debug infrastructure or conflict with platform ownership, not because their bytes are inherently harmful.

**Emulator relevance:** the emulator should not reject development files merely because Submission Validator would. Development builds in the wild may contain PDBs or source-like artifacts. Instead, classify them as non-runtime content and never load them as executable dependencies. Conversely, do not treat validator-clean packaging as proof that no hostile or malformed content exists.

### 2.10 Symbol bundling

**Checks:** automatic symbol bundling can succeed, be skipped, find no symbols, fail to resolve exact PDBs, or encounter path/zip errors.

**Behavioral meaning:** symbols are tightly matched to binaries and are operationally important for crash analysis but are not runtime dependencies.

**Emulator relevance:** retain exact binary/PDB association when symbols are available. A missing PDB must never prevent execution. For translated or JIT-generated code, generate a sidecar mapping from guest addresses to host code so host crash artifacts can be symbolicated.

### 2.11 Quotas, capabilities, and manifest-level restrictions

**Checks:** messages cover memory requests, connected-storage quotas, persistent-local-storage size, network capabilities, background audio, toast capability, protocol registration, secure-device sockets, party-chat suppression, extended video playback, Kinect-related dependencies, and other features that may require approval or be disallowed.

**Behavioral meaning:** many runtime capabilities are contractual platform resources rather than ordinary APIs. Some affect memory budgets, sandbox behavior, or user-visible system integration.

**Emulator relevance:** capability declarations are useful input to HLE policy. Parse and record them, but do not assume a declaration means the host can implement the feature. Expose explicit unsupported-capability diagnostics rather than silently succeeding.

---

## 3. What Submission Validator does not validate

Submission Validator does **not** establish any of the following:

1. **Runtime compatibility.** It does not prove that every instruction, shader, import, memory allocation, or GPU operation executes correctly.
2. **Gameplay correctness.** It does not play the title, complete modes, or verify design-level behavior.
3. **Performance.** It does not prove frame rate, load time, memory bandwidth, shader cost, or streaming throughput.
4. **Full certification compliance.** It is an input to certification readiness, not the whole certification process.
5. **Stability.** A package can pass static checks and still crash, hang the GPU, deadlock, or corrupt memory.
6. **Semantic correctness of compressed data, textures, shaders, or saved data.** File inclusion and naming checks are not content validation.
7. **Absence of all malware or exploitative behavior.** BVT includes a malware-scanning concept, but validator packaging checks are not a complete security proof.
8. **Correct online services.** Partner-hosted servers may be offline or sandbox-misconfigured even in a clean package.
9. **Correct installation on every console configuration.** Sandbox, device, language, storage, and update behavior need separate tests.
10. **Exact emulator behavior.** None of the checks measure whether a host emulator implements console semantics.

The most important non-inference is this: a validator-clean XVC is only a well-formed submission candidate. It is not a reference implementation of correct runtime behavior.

---

## 4. `.xbld` PE-section facts relevant to loader emulation

### 4.1 Established facts

- Xbox GDK executables are PE/PE32+ images.
- Compilation using the GDK runtime headers can embed the GDK build version in a custom PE section named `.xbld`.
- Submission Validator reads `.xbld` to determine the version of the GDK used to compile title binaries.
- If `.xbld` is absent or unreadable, validation may fall back to the version of the packaging tools.
- Anti-tamper or executable-encryption products can remove, encrypt, relocate, or otherwise make `.xbld` unreadable. Vendors may offer an exclusion so the section remains unprocessed.
- The documented purpose is provenance and validation, not instruction execution.

### 4.2 Loader treatment

An emulator loader should implement the following behavior:

1. Parse the PE section table defensively and look for the exact section name `.xbld`.
2. Validate the section's file offset, virtual address, size, and alignment before reading it.
3. Copy the raw section bytes into the binary-provenance record even if the format is not understood.
4. Attempt version extraction only within bounded size and encoding assumptions.
5. Treat the section as optional. Its absence must not make an otherwise valid executable unloadable.
6. Record whether the section is present, absent, truncated, compressed/encrypted-looking, or unparsable.
7. Do not use `.xbld` as a security boundary. It is metadata and can be forged, stripped, or transformed.

### 4.3 What must not be inferred

The following are not established by the validation documentation and must remain unknown unless independently verified:

- the exact binary layout, magic, endianness, version fields, or length of `.xbld`;
- whether every compiler or linker emits it in every configuration;
- whether middleware injection is required in every executable or only selected executables;
- whether protected retail binaries preserve it consistently;
- whether the operating system loader requires it;
- whether it affects imports, relocations, signing, licensing, or anti-tamper behavior;
- whether it is present in every DLL as well as every EXE;
- whether multiple versions can occur legitimately in one package.

The safe design is a provenance parser with unknown-format reporting, not a hard-coded parser that crashes or misidentifies binaries.

---

## 5. BVT scope and behavioral meaning

Build Verification Testing is a focused pre-test pass used to determine whether a submission is testable enough for full certification testing. It is broader than a boot check but much narrower than a full certification pass.

The documented BVT areas are:

### 5.1 Store propagation and artifact identity

Testers verify that the package can be downloaded, that it is the correct version, and that its title ID matches the expected submission. The package filename is part of build identity; manually renaming a package after creation can trigger a hold because the downloaded artifact no longer matches the expected identity.

**Emulator lesson:** artifact identity must be stable end-to-end. Hashes, package names, title IDs, versions, and mounted content must be recorded consistently. Integration tests should detect accidental substitution of a different build.

### 5.2 Sandbox configuration

Titles are expected to launch and use services in the appropriate certification sandboxes. Service settings that exist only in a development sandbox are insufficient. Optional submissions are particularly sensitive to the debug/certification sandbox distinction.

**Emulator lesson:** maintain independent service-environment profiles. Test online initialization, save synchronization, entitlement/service configuration, and offline degradation under each profile. Do not make the developer environment the only tested environment.

### 5.3 Basic configuration and launch-to-gameplay

A title should launch under default system settings and reach meaningful interactive gameplay. Requiring a user to change system networking or console settings is exceptional and requires explicit handling.

**Emulator lesson:** the default emulation configuration is part of compatibility. Tests must start from clean profiles, not from a developer machine full of cached files, special DNS, GPU debug flags, or environment variables.

### 5.4 Launch stability and mode coverage

BVT performs menu navigation and attempts to access game modes so that further testing is practical.

**Emulator lesson:** smoke tests should include launch, initial renderer creation, menu traversal, at least one interactive scene, suspend/resume where applicable, and clean termination. Mode-specific compatibility bugs should be tracked separately from boot bugs.

### 5.5 Multiplayer and partner services

If multiplayer or partner-hosted services exist, testers verify session creation, progression, completion, matchmaking, invites, and service availability using the minimum viable number of users. Missing accounts, offline servers, sandbox misconfiguration, gated content, and undocumented access paths create holds.

**Emulator lesson:** network compatibility cannot be tested only as a socket API. It requires scenarios: service unavailable, slow initialization, suspend during connection, account absent, session migration, invite data, and explicit offline behavior. Emulators may stub platform services, but the failure behavior must be deterministic and title-appropriate.

### 5.6 Downloadable content coverage

At least one item of each major DLC type is expected to be available for test. A bundle does not automatically substitute for every individual piece it contains. Testers verify store availability, download, and in-title presence.

**Emulator lesson:** package add-ons are separate composition inputs. Tests should cover base-only, base plus one add-on, multiple add-ons, missing add-on metadata, partially installed content, and license/entitlement absence. Content visibility is a runtime behavior, not merely a file listing.

### 5.7 Previous defect regression

Every prior certification-blocking issue is retried. If the behavior still occurs or partially occurs and no waiver exists, the submission can be rejected. A change in behavior is evaluated as a potentially new issue rather than assumed fixed.

**Emulator lesson:** regression tests must encode the original failure and the corrected observable behavior. “Does not crash” is insufficient when the original defect was a wrong result. Partially fixed behavior is still a failure unless explicitly classified.

### 5.8 Boot, localization, malware scan, and intelligent delivery

BVT also considers correct boot behavior, localization behavior, malware scanning, whether required service configuration files are present, and whether intelligent-delivery content installs correctly.

**Emulator lesson:** integration tests need language/locale variation and streaming-install states. Localization is not just string correctness; it affects chunk selection, resource lookup, fonts, and missing-content behavior.

---

## 6. Hold and rejection patterns useful as test-design lessons

The BVT training material repeatedly shows the same causal pattern: testing stops because the environment or artifact is not testable, not necessarily because the game code is bad. Those causes translate well into emulator integration-test requirements.

| BVT failure pattern | Emulator integration-test analogue |
| --- | --- |
| Package artifact renamed or mismatched | Verify package identity, version, executable list, and content hash before launching a test scenario. |
| DLC unavailable in the target sandbox/store | Test add-on enumeration and in-game visibility under each service profile. |
| Bundle submitted but individual items not testable | Test every content type independently; do not let aggregate content hide missing atomic items. |
| Partner server offline | Inject service-down and service-timeout states; require deterministic title behavior. |
| Server works in development sandbox but not certification sandbox | Run service tests against isolated environment profiles, not one global configuration. |
| Missing instructions for accessing modes/content | Machine-readable test manifests should state how to reach each scenario and what prerequisites are needed. |
| Gated mode requires significant progress | Provide save-state fixtures, account-state fixtures, or fast-forward hooks for tests. |
| Sign-in requires publisher accounts | Represent account absence, linked account, unlinked account, expired credentials, and multiple users. |
| Custom DNS or other system setting required | Treat non-default system settings as explicit test configurations; default configuration must remain a separate gate. |
| Previous defect not fully fixed | Keep defect-derived regression tests permanently; do not delete them after one pass. |
| Service configuration file missing | Validate loose-file package completeness before runtime tests. |
| Wrong build selected when multiple platform builds exist | Encode target device family in the test matrix and reject ambiguous selection. |
| Xbox service settings not copied to the right sandbox | Treat environment publication as a precondition check separate from title execution. |

The deeper lesson is that **testability is part of correctness**. An emulator test that cannot explain what build ran, which environment was active, which content was installed, and how the scenario was reached is not a reliable regression test.

---

## 7. What cannot be inferred and must remain unknown

The following should remain explicit unknowns rather than becoming accidental implementation assumptions:

1. Exact current approved GDK/Game OS/component lists. They are external, versioned, online data.
2. The complete private logic of Submission Validator, including all undocumented checks and severity overrides.
3. The exact `.xbld` binary schema.
4. The complete XVC container, encryption, licensing, and delta-update formats.
5. Whether a given retail binary has been transformed by anti-tamper technology.
6. The exact malware-scanning criteria used in certification testing.
7. The detailed pass/fail thresholds, scripts, and time limits used by certification testers for arbitrary games.
8. Which validator findings can be deferred for any particular publishing workflow without current Microsoft guidance.
9. Whether validation success implies successful upload, install, launch, or certification. It does not.
10. How future GDK releases will change validation, packaging, or sandbox behavior.

An emulator should expose these as metadata and warnings where encountered, not pretend to enforce a live certification policy.

---

## 8. Emulator validation checklist derived from these behaviors

The following checklist is suitable for an emulator's loader/package conformance suite.

### 8.1 PE and module validation

- [ ] PE magic, header sizes, section table, entry point, import table, relocation table, and image size parse without out-of-bounds reads.
- [ ] Machine type is consistent with the supported guest architecture.
- [ ] Native and managed images are distinguished.
- [ ] AMD64, ARM64, and unknown architecture are reported distinctly.
- [ ] `.xbld` presence/absence and parse status are recorded.
- [ ] Section names, sizes, alignments, and executable/writable flags are logged.
- [ ] Suspicious `.textbss` or writable executable sections are flagged.
- [ ] ASLR-related DLL characteristics are recorded, not silently ignored.
- [ ] Import closure is resolved before execution or the load fails with a precise report.
- [ ] Title-supplied modules and platform-shimmed modules are separated in the module database.
- [ ] PDB GUID/age or timestamp/size association is exact when symbols exist.

### 8.2 Package identity and configuration

- [ ] Package name, identity name, publisher, version, title ID, product/store identity, and content ID are captured in one immutable manifest record.
- [ ] The primary executable is selected from configuration, not by guessing.
- [ ] Multiple executables and development-only markers are detected.
- [ ] Target device family and executable architecture are cross-checked.
- [ ] Required shell/service/configuration files are detected before launch.
- [ ] Root resource file selection is deterministic; duplicate resource files are logged.
- [ ] Capabilities and quotas are parsed and mapped to implemented, emulated, unsupported, or ignored policy states.
- [ ] Protected/encrypted executables are identified as such before ordinary parsing errors are emitted.

### 8.3 Layout, chunks, and add-on composition

- [ ] Chunk identifiers, ordering, launch markers, device specifiers, language specifiers, and feature tags survive package ingestion.
- [ ] A content package's final launch chunk requirement is represented in package validation.
- [ ] Launch-set contents can be enumerated independently of full-package contents.
- [ ] Missing chunks produce the correct file/runtime behavior rather than arbitrary host file errors.
- [ ] Base package and add-on composition is deterministic.
- [ ] Each add-on type can be installed, removed, absent, or partially present in test fixtures.
- [ ] Chunk update states can represent not-installed, installing, installed, updating, and corrupted.

### 8.4 Installation and environment profiles

- [ ] Tests start from a clean emulator profile, not only a developer-populated profile.
- [ ] Separate environment profiles exist for offline, development-service, certification-like service, retail-like service, and service-down behavior.
- [ ] Network initialization delay is configurable.
- [ ] Save synchronization, account presence, controller pairing, and entitlement state are explicit fixture inputs.
- [ ] System default configuration is tested independently of custom DNS/proxy/graphics/debug settings.
- [ ] Console-model differences are explicit test dimensions rather than hidden host-dependent outcomes.

### 8.5 Smoke and regression behavior

- [ ] Boot reaches a defined interactive milestone, not merely process start.
- [ ] Menu navigation, one gameplay scene, one save operation, one suspend/resume, and one clean termination form the minimum smoke scenario.
- [ ] Every historical emulator defect has a durable regression test or a documented reason one cannot exist.
- [ ] Partial fixes fail the regression test unless the expected behavior was intentionally redefined.
- [ ] Test output records package identity, emulator revision, host GPU/driver, environment profile, content set, and scenario path.

### 8.6 Diagnostics

- [ ] Loader errors identify module, import, package file, and configuration field precisely.
- [ ] Unsupported but nonfatal conditions are warnings with stable identifiers.
- [ ] Missing `.xbld` is informational, not an error.
- [ ] Anti-tamper/encryption uncertainty is reported as uncertainty.
- [ ] Validation output separates “package malformed,” “package valid but unsupported,” and “emulator implementation incomplete.”
- [ ] No validation path requires confidential SDK tools or certification access.

---

## 9. Practical emulator interpretation

Submission Validator supplies a useful package-ingestion checklist, while BVT supplies a useful integration-test philosophy. Together they suggest three emulator gates:

1. **Static ingest gate:** parse package and executable structure, resolve identity and imports, classify unsupported features, and emit a complete diagnostic report before running code.
2. **Testability gate:** prove that the selected artifact can boot in a clean environment with known content, service state, input state, and scenario instructions.
3. **Regression gate:** execute durable behavior tests derived from real defects, including partial-fix detection and environment variation.

Passing only the first gate means the emulator can read a package. Passing the first two means it can run meaningful tests. Passing all three is the beginning of compatibility confidence.
