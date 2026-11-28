# Crash Dumps, Symbols, and Module Provenance

How Xbox titles produce crash artifacts, how symbols are matched and resolved,
what system modules exist in the console process, and what all of this means
for the emulator's crash handling and loader emulation.



---

## 1. Console crash-dump model

### 1.1 Retail collection

Microsoft automatically collects a **subset** of crash information from retail
consoles and devkits and transmits it to Xbox telemetry services:

- **Only triage dumps** are collected — kilobytes in size: callstacks and the
  module list, little else (full dumps would be gigabytes).
- Collection is sampled by heuristics intended to provide a *representative
  sample* of crashes — not for analyzing individual crashes.
- Surfaced in Partner Center under Analytics → Health; retrieving a specific
  retail crash requires SCID/content ID/product ID, approximate time, and
  executable/DLL names.

### 1.2 Local devkit dump types

Configurable per console via Dev Home, Xbox Manager, or `xbconfig.exe`:

| Type | Contents | Notes |
| --- | --- | --- |
| **None** | — | No local dumps. |
| **Triage** | Stack traces for all threads, active OS handles, thread information, unloaded-module information | **Scrubbed of PII.** |
| **Mini** | Data segments from all loaded modules, security-token-related data, thread information, unloaded-module information | **Not** scrubbed of PII. |
| **Heap** | Full user-mode dump of all Game OS processes and memory | Can take minutes to write. |

File facts:

- Written to the unified scratch drive: **`D:\LocalDumps`**.
- Crash dumps named `[process name].exe.[process ID].dmp`.
- **Quiesce dumps** (captured by quiescing a live-but-suspect process — e.g.
  automatic-suspend-failure dumps per the game-life-cycle docs) are named
  `Quiesce....dmp` in the same folder.
- Since the **2210 (Oct 2022) GDK**, GameCore captures **ETW CPU-sample traces
  during game suspension**; if the game hangs, the trace is saved alongside
  the minidump in `D:\LocalDumps` with an identical filename (different
  extension). The ETW trace also appears in uploaded quiesce hang reports.
- On-demand memory dumps of a live process can be generated from xbWatson's
  Dashboard (Stack dump tab).

### 1.3 WER file registration (Windows Error Reporting)

Titles can attach arbitrary artifacts (game logs) to crash uploads via
`WerRegisterFile`:

- Registered files must live on the title (`G:`), unified scratch (`D:`), or
  title temp (`T:`) drives.
- Maximum registrations: `WER_MAX_REGISTERED_ENTRIES`.
- No existence check at registration time; a file missing at crash time is
  silently ignored.
- **Files still open by the game at crash time cannot be copied** — the
  prescribed fix is an unhandled-exception filter that flushes buffers and
  closes handles before WER proceeds.
- PII rules: files with PII must not be marked `WER_FILE_ANONYMOUS_DATA`;
  user-created data must be marked `WerRegFileTypeUserDocument`; PII files
  retrieved from Partner Center must be destroyed within 30 days.
- `WerUnregisterFile` removes a registration.

### 1.4 What titles are expected to do (AdvancedExceptionHandling sample)

The `AdvancedExceptionHandling` GDK sample demonstrates canonical title-side
crash patterns. Behavior summary (no code reproduced):

- **OutOfProcHandler**: create a shared memory block plus named events **early
  at startup**. The crashing process's unhandled-exception filter writes the
  exception pointers, faulting thread ID, and requested dump type into the
  shared block and signals the event; a helper process performs
  `MiniDumpWriteDump` using client pointers while the crashed process is
  frozen. The filter must **chain the previously installed unhandled-exception
  filter** so WER still uploads and terminates the process normally.
- **PLMExceptionHandling**: titles are lifecycle-managed (PLM). Maintain a
  suspending-state flag: **never perform expensive crash work while suspending
  or resuming** — the lifecycle timer kills the title mid-work.
- **AddingDataToWER**: register files with `WerRegisterFile` early (startup,
  not crash time); flush/close before letting WER copy them.

### 1.5 Host-side reality for the emulator — fully reproducible

This is the one console-debugging area where host reproduction is essentially
free: a Windows-host emulator is a normal Windows process and can use the same Win32/WER
patterns verbatim. Recommended design:

1. Shared-memory block + named events at emulator startup; on crash, write
   exception record, thread ID, and identity of the running title (executable
   path, title ID, `.xbld` version stamp — see `BVT_SUBMISSION_VALIDATION.md`).
2. Helper process performs the host dump — plus, via a callback into the emulator's
   memory manager, a snapshot of *emulated* memory metadata (guest VA → host
   VA mappings, emulated module list).
3. `WerRegisterFile` attachments: rolling emulation log, recent translated
   command-stream chunk, shader-translation cache manifest.
4. Chain pre-existing unhandled-exception filters exactly as the sample
   prescribes.
5. If the emulator implements quick-resume-style serialization, treat it like the
   console's suspend path: no crash work during it.

The addition consoles don't have: the emulator should record **which emulated
subsystem was active** at crash time (CPU emulation, GPU translation, IO) —
the CPU-side analog of HIX engine-context information.

---

## 2. xbWatson — what it actually is

xbWatson is a **console output monitoring and diagnostics tool**, not primarily
a crash collector:

- Session-based, tied to a console connection; multiple instances (even from
  different PCs) can target the same console collaboratively — no exclusive
  locking. Launched from a GDK prompt (`xbwatson.exe [/x:consoleIP]`), Xbox
  Manager, or Start menu.
- Main window: tabbed output streams with configurable **rules** (filtering/
  highlighting) and **data feeds** selection; configurations persist in
  `%localappdata%\Microsoft\Xbox One Development Kit\xbWatson\3.0\defaultconfig.txt`
  and can be shared (`sharedconfig.txt` drag-and-drop or command line).
- **Dashboard** features: Log diagnostics, Game OS process list, and **stack
  dump generation/management** — the on-demand memory-dump path referenced
  above.

Emulator implication: the *pattern* worth copying is structured multi-feed
output with user-defined highlight/filter rules — the emulator's logging should be
feed-based (CPU/GPU/IO/OS) from the start rather than one flat stream.

---

## 3. Exact binary/PDB matching

### 3.1 Matching rules

Windows/Xbox PDB matching is exact: a PDB matches a binary only by
**GUID + age** (CodeView debug directory) or, for older formats,
**timestamp + image size**. Consequences visible across the platform documentation:

- Rebuilding identical source produces a *different* PDB GUID — symbols for a
  crash dump must come from the exact build.
- PIX shader PDBs use the **shader hash** as the lookup key, with a byte-order
  caveat (same 16 bytes, different formatting order between byte[] and GUID
  representations) — see `PIX_WORKFLOWS.md` §6.2.

### 3.2 Symstore layout and the XDK Series X|S symbol store

A symstore is keyed by the matching identifiers:

```
<store>\<module>\<module>\<guid+age or timestamp+size>\<module>
```

Concrete evidence: the Microsoft-shipped XDK-era symbol store for Series X|S
(`2021.04-DebuggingsymbolsforXDKtitlesrunningonXboxSeriesXandS/`). Its readme:
*"This zip file contains a symbol store to use when debugging or analyzing
crash dumps for XDK titles running on Xbox Series X and S retail consoles and
development kits. To use the symbol store, unzip … and add the folder named
'XDK_Series_XS_SymStore' to your symbol path."*

Store contents (DLL + PDB pairs) — the system-module composition of an XDK-era
title process on Series X|S:

| Module | Role (from name/usage) |
| --- | --- |
| `kernelx` | Game OS kernel interface library |
| `gameosproxy` | Game OS proxy (compat shim layer) |
| `umd12_u` | User-mode D3D12 driver |
| `umd_u` | User-mode driver (general) |
| `ntdll` | NT system interface |
| `mswsock` | Winsock helper |
| `msvcrt`, `ucrtbase` | CRTs |
| `combase`, `appmodel` | COM base / app model |
| `ConnectedStorage` | Xbox save/storage service client |
| `Microsoft.Xbox.Input` | Input |
| `MMDevAPI` | Audio device API |
| `PackageTransfer` | Package deployment/streaming |

Plus standard symstore metadata: `000Admin` (history.txt, lastid.txt,
server.txt) and `pingme.txt`.

### 3.3 Symbol bundles (submission-time)

Normally produced automatically by MakePkg/Submission Validator; the manual
procedure documents the exact expected structure:

- Root directory named `<PackageFullName>_<TitleId>`.
- `game.txt` in the root, JSON: `{"Title": "<IdentityName>", "Version":
  "<PackageFullName>"}` — the identity name comes from MicrosoftGame.config.
- A copy of the exact **layout file** passed to `makepkg pack /f`
  (e.g. `layout.xml`). If the package was built without `/f`, `makepkg genmap`
  produces a layout file and the package must be repacked with it.
- For each packaged EXE/DLL, re-create its packaged directory path; at each
  binary's location create a directory **named exactly after the binary
  including its extension** (`MyGame.exe\`) containing both the binary and its
  exact-match PDB. Example documented structure:

  ```text
  <PackageFullName>_<TitleId>\
  |-- game.txt
  |-- layout.xml
  |-- MyGame.exe\
  |   |-- MyGame.exe
  |   `-- MyGame.pdb
  `-- Resources\
      `-- MyDll.dll\
          |-- MyDll.dll
          `-- MyDll.pdb
  ```

- Zipped with the root as top-level directory; uploaded to Partner Center as
  the symbol bundle for the matching title/package.

---

## 4. Loader-relevant facts for the emulator

1. **`.xbld` provenance**: Xbox executables are PE/PE32+ binaries with a custom
   `.xbld` section carrying the GDK build version stamp (details in
   `BVT_SUBMISSION_VALIDATION.md`). The loader should parse and log it — the
   most reliable provenance fact available about a game binary.
2. **Module composition**: the symstore inventory above is the empirical
   module list of a title process. the emulator reimplements these interfaces; it
   should version its implementation modules consistently because titles may
   query or depend on system-module versions, and because crash analysis
   assumes module lists are meaningful.
3. **Fail-fast import binding**: unresolved imports are load failures on
   console, not deferred runtime crashes. the emulator's loader should do the same
   and emit a precise missing-import report — one of the highest-frequency,
   cheapest-to-diagnose emulator failure modes.
4. **Anti-tamper caveat**: validator docs note anti-tamper technology can
   interfere with `.xbld` stamping/binary scanning. Retail binaries may be
   wrapped or encrypted; the loader should detect and *report* this condition
   rather than crash or misparse.
5. **Guest symbolication**: host crash dumps contain host PCs, not guest PCs.
   the emulator should emit a JIT address-map sidecar (guest VA ranges ↔ host code
   ranges, plus original symbols where available) — the emulator analog of a
   symbol server — and translated-shader source maps keyed by original Xbox
   shader hash, mirroring the console's hash-named PDB practice.

---

## 5. Gap list

| Gap | Status |
| --- | --- |
| Full xbWatson rules/data-feeds reference | Session/Dashboard facts confirmed; detailed rule syntax not mined. |
| Exact `xbconfig` dump-type key names | Types and configuration paths confirmed; exact key strings not extracted. |
| Quiesce dump trigger conditions | Concept confirmed via life-cycle doc cross-reference (automatic-suspend-failure dumps); full trigger list not mined. |
| Crash artifact rotation policy on console | Directional (fixed scratch area); no explicit rotation count found (contrast with the well-documented 20-file `.hix` rotation). |
| WDP crash-data endpoint details | Windows Device Portal crash-data endpoint details remain undocumented here. |
