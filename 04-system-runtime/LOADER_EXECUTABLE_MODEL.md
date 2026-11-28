# Loader and executable model

## 1. Executable format and process shape

Xbox Series X|S titles are x64 PE executables and DLLs running in a Windows-like user-mode environment. The format remains recognizable as PE: headers, sections, imports, exports, relocations, exception unwind data, TLS directories, resources, and debug information pointers all matter. The environment is nevertheless a console runtime, not unrestricted desktop Windows.

The normal model is one foreground title process. General arbitrary multi-process application design is not supported. Narrow helper-process patterns do exist, most notably a crash-dump writer or small utility executable shipped with the title, but they are exceptions constrained by platform policy and resource accounting. A package can contain multiple executables, yet launching another game executable generally replaces or terminates the current experience rather than creating a cooperative desktop-style process tree.

An emulator should therefore implement:

- one primary title process as the standard case;
- controlled helper-process objects for approved patterns;
- process replacement semantics for executable-to-executable launch;
- no assumption that arbitrary guest processes can coexist indefinitely.

## 2. Build and package metadata embedded in PE files

Compiling with the Gaming Runtime embeds build metadata in a custom PE section named `.xbld`. The section identifies the GDK version used to build the binary and is consumed by validation tools. Anti-tamper or encryption tools can destroy or obscure this section, causing validation to fall back to less accurate package-tool version information.

Packaging also inspects and modifies PE headers as part of code-integrity processing. An emulator that loads already-packaged images should not assume that byte-for-byte original linker output is present. Conversely, when loose development executables are loaded, metadata may resemble normal linker output more closely.

For HLE purposes, parse `.xbld` when present and retain it as module metadata. It is useful for selecting compatibility behavior even if the initial implementation does not enforce version policy. Do not require the section for correctness: its absence is a real case.

## 3. System modules versus title modules

The loader classifies every module as either a **system module** or a **title module**. Modules resident in the operating-system area are system modules. A selected set of runtime DLLs delivered alongside the title may also be treated as system components. Most game executables, engine DLLs, middleware DLLs, and DLC code are title modules.

Classification is not cosmetic. It controls memory-partition attribution and import redirection. Before module code runs, the loader can rewrite memory-management imports so that system components allocate from system memory while title components allocate from title memory. This is how the platform maintains partition isolation despite a Windows-like shared DLL ecosystem.

Performing redirection in the loader avoids the security and race problems of patching an import address table after code has started. The import address table observed by running code is already the final one.

### Emulator implication

Every loaded module should carry metadata:

```text
Module {
    pe_image
    base_address
    classification: system | title
    memory_partition
    import_table
    export_table
    tls_template
    exception_unwind_ranges
    build_metadata
    load_state
    reference_count
}
```

Do not implement memory imports by resolving them to a single undifferentiated global allocator. Resolve them through an import-binding layer that uses the module classification to choose the correct partition-aware implementation.

## 4. Import resolution and API sets

The environment uses Windows-style imports and API-set-like indirection. Some functions are exported from umbrella libraries at link time but implemented in runtime DLLs or API-set contracts. A compatibility layer should separate:

1. the import name and module string present in the PE;
2. the logical API contract;
3. the HLE service implementation;
4. optional version or feature-set selection.

This separation matters because the same high-level API can be reached through different import paths. It also permits middleware or system DLLs to bind differently from title modules when memory-partition behavior depends on the caller.

Implement delay-load behavior carefully. A delay-loaded import can fail at first use rather than process startup. Failure must produce the same exception or error path expected by the compiler runtime, not a host loader crash.

## 5. Load order and module initialization

The loader must implement normal PE loading semantics in addition to console-specific policy:

- map sections at correct alignments and protections;
- apply base relocations when the preferred base is unavailable;
- resolve imports recursively;
- process forwarders;
- initialize TLS directories;
- register unwind metadata;
- run TLS callbacks where applicable;
- invoke DLL entry points in the correct order;
- maintain loader-lock ordering;
- increment and decrement module reference counts for dynamic loads;
- handle failure unwinding without leaving partially initialized dependency graphs in use.

Statically linked dependent DLLs are loaded before the executable entry point. Dynamically loaded modules are initialized during the dynamic load call. Entry-point reentrancy rules are important: a DLL entry point must not perform arbitrary operations that depend on loader state being fully reentrant.

The exact lock discipline of the retail loader is not a public ABI contract, but titles can observe deadlock or failure when DLL operations are combined with memory pressure, suspend processing, or multiple loader operations. An emulator should implement a single coherent loader lock and document its ordering relative to the memory-manager lock. A safe rule is:

```text
loader lock -> module import binding -> partition-aware memory allocation
```

Never call arbitrary guest DLL entry-point code while holding internal host locks that the guest can indirectly reacquire through emulated APIs. If necessary, use a two-phase design: prepare and validate the module under lock, then invoke guest initialization in a controlled context with the correct emulation of loader-lock ownership.

## 6. Thread-local storage

TLS is part of the executable format and part of runtime behavior. Loader responsibilities include:

- parsing TLS template data;
- assigning module TLS indices;
- allocating per-thread TLS slots when threads are created;
- copying or zero-initializing template data;
- invoking TLS callbacks for process/thread attach and detach in the correct order;
- handling dynamically loaded and unloaded modules.

The operating environment uses a dedicated heap for TLS allocations, visible in memory diagnostics as a distinct TLS heap. Therefore TLS memory should be charged separately enough that memory statistics remain plausible.

The time-sensitive-thread bit is also represented in thread-local state, but it is a runtime-managed bit rather than ordinary application TLS data. Keep it separate from the TLS template array even if the implementation stores both in the same per-thread control block.

## 7. DLLs in packages and downloadable content

A title can mount additional package content and dynamically load DLLs from it. This is the recommended way to deliver executable code in downloadable content. Mounting package content does not itself execute code; `LoadLibraryEx`-style loading does.

Launching a replacement executable is different. The old process is terminated, previously mounted content other than the target context can be unmounted, and the package root visible to the new process remains rooted in the base package rather than magically becoming the DLC directory. This distinction is important for path virtualization and lifetime management.

An emulator should treat package mounting, module loading, and process launching as separate services with independent object lifetimes. Do not conflate a package path with a module handle.

## 8. Multi-process constraints and helper processes

The platform does not support general multi-process application architectures. The notable supported pattern is a small helper executable used for specialized work such as out-of-process crash-dump writing. In that pattern:

- both processes open a named file-mapping object not backed by a page file;
- named event objects coordinate work;
- the title writes exception information into shared memory;
- the helper opens or locates the title process and writes a dump;
- handles, object names, and process lifetimes must be managed explicitly.

The console environment imposes restrictions on shared memory backing and interprocess access that are stricter than desktop behavior. Do not expose unrestricted host shared memory or process-introspection capabilities as a default. Implement only the object types and access rights needed by the supported compatibility model.

A helper-process implementation can initially run in the same host process as a simulated guest process, but it should still have distinct guest process IDs, handle tables, memory views, and object namespaces. That preserves correct semantics if later moved to separate host processes or sandboxed workers.

## 9. Process replacement and alternate experiences

Packages can contain a default executable and alternate executables. A runtime launch API can switch from one experience to another. Important semantics include:

- the current title process is terminated rather than continuing as a parent;
- mounted package state is re-evaluated for the target;
- initialization begins again in the new process;
- runtime objects and handles from the old process do not transfer;
- user state, save state, or logical continuity must be reconstructed by the title.

An emulator should implement this as controlled guest-process teardown followed by creation of a new guest process in the same shell/session context. It should not implement it as `exec` of host code unless the host structure is specifically designed around that.

## 10. Code integrity and trust boundary

Retail executables are signed and package-processed. A compatibility emulator need not reproduce cryptographic enforcement to execute development or extracted content, but it should preserve the trust-boundary distinction in its architecture:

- image parsing and relocation must be memory-safe;
- malformed sections must not corrupt host memory;
- import resolution must not silently execute arbitrary host DLLs merely because a guest import name matches;
- dynamic loading should use explicit compatibility policy;
- debugger and tooling privileges should be separate from normal runtime privileges.

This is especially important because PE files are hostile-input parsers in an emulator context. The loader is part of the attack surface even when the original platform trusted only signed images.

## 11. Interaction with memory, threads, and lifecycle

Loader behavior intersects with other runtime subsystems:

- module memory is charged according to module classification;
- modified image data pages can create title-charged private copies;
- loaded executables and DLLs create memory-manager control structures;
- thread creation initializes TLS for all loaded modules;
- DLL load or unload during suspension can create ordering hazards and should be restricted or serialized;
- module handles and dependency references must remain valid across suspend even though other device objects may be invalidated;
- a title terminating due to failed suspend handling must still unload or abandon modules consistently enough for diagnostics.

The memory-management import-redirection mechanism means that a DLL does not inherently allocate in one partition merely because of where its bytes reside. Its module classification and import binding determine allocation behavior. Preserve that distinction in API traces and object ownership.

## 12. HLE implementation plan

A practical implementation can be staged.

### Stage 1: correct static loading

- parse PE32+ headers and sections;
- map image memory in guest address space;
- apply relocations;
- resolve imports to HLE services;
- register exception/unwind metadata;
- initialize TLS for the initial thread;
- invoke entry points in a controlled order.

### Stage 2: dynamic modules

- implement load, unload, reference counting, and module enumeration;
- implement delay-load failure behavior;
- maintain loader-lock ordering and partial-failure rollback;
- charge memory to the correct partition;
- provide DLL notification behavior.

### Stage 3: process objects

- implement distinct process IDs and handle namespaces;
- implement limited helper-process creation and interprocess named objects;
- implement process replacement;
- integrate crash-dump writer behavior.

### Stage 4: compatibility and security hardening

- parse and use `.xbld` metadata;
- add version-dependent import binding;
- validate malformed images defensively;
- emulate development/retail loading differences through configuration;
- trace module classification, memory partition, loader lock, and TLS initialization events.

## 13. Common implementation mistakes

1. **Treating all DLLs as title modules.** This destroys memory-partition isolation and produces wrong allocation behavior for runtime components.
2. **Ignoring TLS callbacks.** Many native runtime libraries depend on correct attach/detach ordering.
3. **Resolving imports directly to host APIs.** Guest ABI, object lifetimes, error codes, and partition semantics differ even when names match.
4. **Using one flat memory ledger.** Module classification, image pages, heap memory, physical pages, and kernel bookkeeping need separate accounting.
5. **Assuming arbitrary multi-process operation.** The console model is deliberately narrow.
6. **Letting package mounting imply code execution.** Mounting, loading, and launching are separate operations.
7. **Running DLL entry points under unsafe host locks.** This creates deadlocks that do not reflect the intended guest semantics and makes suspend integration fragile.
