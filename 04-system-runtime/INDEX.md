# Xbox Series X|S system runtime: implementation guide index

This directory is a self-contained technical brief for engineers implementing a high-level emulation layer, compatibility runtime, or reimplementation of the operating-system environment exposed to Xbox Series X|S titles. It describes behavior that game code can observe: processor topology, thread scheduling, memory accounting, executable loading, process lifetime, exception processing, input, audio, networking, and runtime initialization.

The material is organized around emulator design rather than application development. Where behavior differs between retail consoles, development hardware, or operating-system generations, the documents identify the uncertainty and suggest a practical emulation default. This directory does not describe graphics microarchitecture, shader translation, package cryptography, retail security, or online-service implementation except where those areas directly affect system-runtime behavior.

## Reading order

1. **[CPU_THREADING_ABI.md](CPU_THREADING_ABI.md)** — processor topology, core reservations, affinity, frequency behavior, synchronization cost, time-sensitive threads, timing counters, and the x64 application binary interface.
2. **[MEMORY_SYSTEM.md](MEMORY_SYSTEM.md)** — memory partitions, title budgets, virtual and physical allocation semantics, page sizes, memory bandwidth classes, cache attributes, heaps, kernel-object accounting, and fragmentation behavior.
3. **[LOADER_EXECUTABLE_MODEL.md](LOADER_EXECUTABLE_MODEL.md)** — the PE executable model, module classification, import redirection, DLL loading, TLS, multi-process constraints, and executable replacement.
4. **[LIFECYCLE_PLM.md](LIFECYCLE_PLM.md)** — running/constrained/suspended states, callbacks, time budgets, graphics and audio implications, title termination, and Quick Resume.
5. **[EXCEPTIONS_CRASHES.md](EXCEPTIONS_CRASHES.md)** — structured, vectored, C++, and unhandled-exception processing; crash dumps; Windows Error Reporting integration; lifecycle interaction; and recommended crash-system architecture.
6. **[RUNTIME_SERVICES_INPUT_AUDIO_NETWORK.md](RUNTIME_SERVICES_INPUT_AUDIO_NETWORK.md)** — Gaming Runtime initialization, GameInput, Dynamic Latency Input, audio hardware offload, XAPU, network initialization, and lifecycle cleanup.
7. **[HLE_IMPLEMENTATION_GUIDE.md](HLE_IMPLEMENTATION_GUIDE.md)** — how to turn the preceding facts into an implementable emulator architecture, including object models, dispatch semantics, compatibility policy, validation, and staged implementation.
8. **[SELF_CHECK.md](SELF_CHECK.md)** — confidence classification, unresolved questions, assumptions, and behavioral tests that should be used to validate the documents and an implementation.

## Scope and terminology

The term **title** means the running game or application. **Game OS** means the operating-system environment in which the title executes. **System software** means non-title platform components. **HLE** means high-level emulation: implementing operating-system APIs and observable behavior rather than simulating every internal hardware or kernel operation. **Host** means the machine running the emulator; **guest** means the emulated Xbox Series X|S environment.

The console family exposes a Windows-like x64 programming environment, but it is not a general-purpose Windows installation. Retail behavior is deliberately constrained: one foreground title process is the normal model, available CPU cores are fixed, memory is partitioned and strictly accounted, lifecycle transitions are mandatory, and many APIs have console-specific semantics even when their names resemble Win32 APIs.

## Implementation posture

An emulator should implement these systems as a coherent object and state machine layer, not as isolated API stubs. In particular:

- Thread affinity, priority, time-sensitive state, TLS, suspend state, and exception dispatch interact with one another.
- Memory size, bandwidth class, cache attributes, protection, and object ownership interact with both rendering and file I/O.
- Lifecycle state affects almost every subsystem. Network, audio, graphics, asynchronous tasks, input focus, and crash handling all have suspend/resume rules.
- Loader behavior determines which partition memory allocations use, how imports resolve, when DLL notification code runs, and how helper processes can be represented.

The safest implementation strategy is staged. First preserve API contracts and state-machine correctness. Then model resource budgets and failure behavior. Only after functional correctness is established should timing, contention, latency, or microarchitectural performance be approximated.
