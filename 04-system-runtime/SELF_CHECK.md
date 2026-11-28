# Self-check, confidence classification, and open questions

This document records the reliability of the technical statements in this directory and provides validation targets for future implementation work. It is intentionally part of the document set because emulator design decisions depend on knowing which behavior is firmly contractual, which is version-dependent, and which is inferred.

## 1. Confidence categories

- **High confidence** — directly applicable Xbox Series X|S behavior, repeated across API usage or clearly stated as a platform contract.
- **Medium confidence** — correct architectural interpretation, but exact thresholds, ordering, or internals may vary by operating-system generation.
- **Low confidence / inferred** — engineering extrapolation from the exposed API model or from prior-generation behavior. Do not treat as a compatibility requirement without tests.
- **Version-dependent** — behavior known or likely to change across runtime, SDK, operating-system, or API generations.

## 2. High-confidence facts

### CPU and threading

- The processor is an eight-physical-core custom Zen 2-class part arranged as two four-core clusters.
- One physical core is reserved from normal title use; titles receive at most seven physical cores or fourteen logical processors.
- Series X frequency targets are 3.8 GHz without SMT and 3.6 GHz with SMT. Series S targets are 3.6 GHz without SMT and 3.4 GHz with SMT.
- The frequency model is fixed from the title's perspective.
- The processor supports AVX2 and related modern x64 instruction extensions; cache lines are 64 bytes.
- Cross-cluster synchronization and communication cost more than same-cluster communication.
- Kernel synchronization objects are much more expensive under contention than user-level synchronization is uncontended.
- Time-sensitive threads are explicit runtime state stored per thread and can be queried by runtime APIs.
- Timestamp-counter/performance-counter-style title time excludes time spent suspended in the modern platform behavior; wall-clock time continues.

### Memory

- Memory is divided into system, title, and tools partitions.
- Approximate retail title budgets are 7,998 MiB or 8,572 MiB on Series S and 10,208 MiB or 13,312 MiB on Series X, depending on memory mode.
- Series X memory bandwidth classes are approximately 336 GB/s standard and 560 GB/s GPU-optimal. Series S classes are approximately 56 GB/s and 224 GB/s.
- Contiguous physical memory cannot span bandwidth classes; coalescing and defragmentation do not freely combine them.
- Console-specific allocation exposes 4 KB, 64 KB, and 2 MB page-size control and does not use the classic zero-filled allocation contract in all cases.
- Large-page allocation commits physical memory eagerly in important allocation paths.
- Page-table memory and kernel bookkeeping are real resource costs.
- Small/medium/large heap behavior is nonlinear, with a low-fragmentation small-block path, synchronized midrange allocation, and passthrough large allocation behavior.
- Title-caused kernel memory use is constrained. Handles, synchronization objects, virtual reservations, physical-page bookkeeping, file mappings, and networking can consume this quota.
- `XMemTransferMemory`-style transfer uses practical large-page units and can raise kernel-object-related capacity.

### Loader and executable model

- Titles are x64 PE executables and DLLs using Windows-style imports, TLS, relocations, and unwind metadata.
- Build metadata can be embedded in a `.xbld` PE section.
- The loader classifies modules as system or title modules.
- Memory-management imports are redirected at load time according to classification so system and title allocations use appropriate partitions.
- Dynamic DLL loading is the preferred executable-code mechanism for downloadable content; launching another executable is process replacement rather than ordinary concurrent multi-process execution.
- General arbitrary multi-process title architecture is not supported, although narrow helper-process patterns exist.
- TLS initialization and callbacks are part of correct module loading.

### Lifecycle

- The primary states are running, constrained, suspending, suspended, and not running.
- Constrained mode significantly reduces CPU and GPU resources but does not free title memory.
- Suspending has a short title-controlled budget on the order of one second.
- Suspended titles do not have their threads scheduled.
- Runtime calls during the appropriate suspended window can return `E_GAMERUNTIME_SUSPENDED`.
- In-flight asynchronous operations commonly fail or complete with abort-style behavior across suspension.
- Graphics suspend/resume invalidates frame schedules, presentation state, frame tokens, and frame statistics. Frame pacing must be re-established after resume.
- Audio endpoints and streams require revalidation or recreation across resume.
- Networking initialization is reset by suspend; most network objects must be closed and recreated.
- User, controller pairing, input focus, privileges, save providers, and device state must be revalidated after resume.
- Quick Resume follows lifecycle semantics and is not a license to treat device or service state as unchanged.

### Exceptions and crashes

- Windows x64 SEH, vectored handlers, C++ exceptions, and unhandled-exception filters are distinct interacting layers.
- x64 exception dispatch uses static unwind metadata.
- The unhandled filter can execute a handler, continue the search, or attempt to continue execution.
- Continuing execution is not the recommended normal title pattern.
- The preferred robust crash-dump architecture uses a helper process created during stable startup, precreated shared memory, and events.
- Custom crash data should be registered early, not during crash processing.
- Upload should occur later when stable, not synchronously inside the crashing filter.
- Expensive crash work should be suppressed during suspend/resume because lifecycle deadlines still apply.

### Runtime, input, audio, networking

- Runtime initialization is versioned, reference-counted across components, and sensitive to active-object leaks at final uninitialization.
- Runtime handles are generation-sensitive; stale handles can produce `E_GAMERUNTIME_INVALID_HANDLE`.
- Input readings are timestamped stream objects that can expose multiple precomputed interpretations.
- Input is not fundamentally a controller-index-only model.
- Dynamic Latency Input synchronizes device reporting to the title's input cadence, has a confidence mechanism, and is limited to roughly 125 Hz cadence.
- XAPU provides hardware-accelerated Opus decode and high-quality sample-rate conversion.
- XAPU completion signaling uses an approximately 3 ms aggregation mechanism in the documented implementation.
- XAPU memory supplied to hardware must be 16-byte aligned.
- Network and security APIs must not be used before the network-initialized indication becomes true.
- Suspension resets network initialization and requires nearly all network state to be recreated after resume.

## 3. Medium-confidence interpretations

These are sound implementation interpretations but may not be exact internal hardware/software behavior.

1. **Logical-processor notation.** The diagrams accurately communicate ordering and reservation, but an emulator should not assume that firmware enumeration order is guaranteed forever. Use a configurable topology table.
2. **Constrained-mode folding.** The core-folding description is useful for capacity modeling. Exact scheduler mechanics are internal and may differ by OS revision.
3. **Synchronization cost numbers.** The microsecond values are representative measurements, not ABI constants. Relative ordering is more important than exact values.
4. **Heap block-count and size details.** Small-block class count and precise implementation details can vary. The externally important facts are nonlinear cost, quantization, fragmentation, and failure behavior.
5. **Audio backward compatibility details.** SHAPE remains relevant, but exact mixing and hardware routing can be implementation-specific. Treat the 2.667 ms frame as a compatibility cue rather than a universal host quantum.
6. **Kernel-pool threshold.** The 14 MB warning and 16 MB hard-growth threshold describe a practical accounting mechanism relative to boot state, not necessarily an immutable constant in every future build.
7. **Quick Resume snapshot contents.** The required semantic contents are clear, but actual retail serialization internals are private and not needed for a compatible implementation.

## 4. Version-dependent behavior

The following areas require generation-aware implementation or configuration:

- GameInput interface versions, callback signatures, device-property accessors, focus policy, and system-button reporting.
- Explicit Dynamic Latency Input controls; some were removed or deprecated even where underlying synchronization remains.
- XAPU packet-length support, residual-frame behavior, hardware reconnect requirements after Quick Resume, and fatal-device recovery details.
- Runtime initialization options and game-config behavior.
- Memory modes and exact title budgets across SDK/OS generations.
- Quick Resume enablement and test constraints.
- Lifecycle timing budgets and diagnostic strictness.
- Networking implementation limits and available memory for packet buffering.

A versioned facade is therefore not optional if broad title compatibility is desired.

## 5. Facts intentionally not treated as exact contracts

The following should not be hard-coded as immutable truth:

- exact microarchitectural issue/retire widths as cycle timing;
- exact synchronization microsecond measurements;
- exact internal loader-lock ordering;
- exact private pool-tag names or their complete set;
- exact kernel memory baseline on a given boot;
- exact internal state saved by the GPU during system suspend;
- exact retail snapshot serialization format;
- exact low-level input firmware behavior;
- exact network-driver buffer layout.

These details are useful for modeling but are not stable API contracts.

## 6. Open questions requiring validation

1. **Exact suspend deadline enforcement.** What portion of the approximately one-second budget is title callback time versus total system transition time in each OS generation?
2. **Fine-grained constrained scheduling.** How exactly are logical processors throttled or folded when SMT is enabled in constrained mode?
3. **Loader lock and memory-manager lock ordering.** Deadlock risk is clear, but exact lock acquisition ordering and permissible DLL operations during suspension need behavioral tests.
4. **Memory-object reclamation timing.** Which object types release accounting synchronously at close and which defer release until kernel references drain?
5. **Physical-page fragmentation algorithm.** Exact free-list construction, coalescing policy, and fallback order for preferred versus required bandwidth are not fully contractual.
6. **Advanced memory-mode composition.** Exact changes to standard versus GPU-optimal free pools need measurement for each target OS generation.
7. **XAPU residual-data edge cases.** First-frame indexing, residual frames, looping pre-roll, and sample-accurate seek require directed conformance vectors.
8. **Input synchronization confidence algorithm.** The existence of confidence and disabling is known, but exact prediction and disable thresholds are internal.
9. **Network memory accounting.** The approximate aggregate limit is known, but per-object and per-packet costs vary with driver implementation.
10. **Quick Resume invalidation matrix.** Build, package, console-model, loose-file, and storage differences need a test matrix rather than one universal rule.
11. **Runtime object leak diagnostics.** The terminal uninitialize behavior is clear, but exact object categories counted as active need enumeration.
12. **Thread-priority mapping.** Exact priority levels and interaction with system non-title work require measurement if performance compatibility becomes a goal.

## 7. Recommended behavioral validation suite

The following tests can be implemented without relying on private internals.

### CPU/threading tests

1. Enumerate topology with SMT on and off; verify physical/logical/cluster mapping.
2. Measure uncontended and contended synchronization within and across clusters.
3. Migrate a thread deliberately and record migration behavior.
4. Mark a thread time-sensitive and verify diagnostic behavior for prohibited APIs.
5. Measure title time and wall time across suspension.

### Memory tests

1. Allocate each page size until failure and compare total-free versus contiguous-free behavior.
2. Request preferred and required bandwidth classes and observe fallback/failure.
3. Query statistics before and after large-page allocation.
4. Create large numbers of file handles, events, semaphores, and virtual reservations until warning/failure.
5. Transfer memory in 2 MB units and verify quota/query changes.
6. Modify image data and inspect whether private-copy accounting changes.
7. Exercise cache-attribute transitions and measure synchronization cost.

### Loader tests

1. Load DLLs statically and dynamically; trace import binding and partition attribution.
2. Verify TLS template initialization and attach/detach callback order.
3. Force dependency failure and inspect rollback behavior.
4. Load DLC code after mounting package content.
5. Launch an alternate executable and verify old-process termination and mount behavior.
6. Attempt concurrent load/unload during lifecycle transitions under instrumentation.

### Lifecycle tests

1. Enter constrained mode and measure CPU/GPU throughput and input focus.
2. Suspend with active rendering, audio, network, asynchronous tasks, and file I/O.
3. Trigger suspend-timeout behavior deliberately in a test build.
4. Verify runtime error codes before initialization, during suspension, after resume, and after failed uninitialization.
5. Restore from Quick Resume after changing controlled configuration dimensions.

### Exception/crash tests

1. Generate access violations on main and worker threads.
2. Verify vectored, frame-based, C++ boundary, and unhandled-filter ordering.
3. Corrupt heap state before forcing a crash and verify preallocated diagnostics still work.
4. Crash during suspend/resume and confirm minimal work is performed.
5. Verify pending dump persistence and deferred upload behavior.
6. Pass invalid guest pointers to HLE APIs and confirm host stability.

### Input/audio/network tests

1. Read input at steady and irregular cadences and observe synchronization behavior.
2. Exceed the nominal input synchronization cadence and observe disablement.
3. Disconnect and reconnect devices across focus and lifecycle transitions.
4. Submit valid and invalid XAPU commands: alignment, packet size, unsupported bitrate mode, outstanding response, and fatal-state cases.
5. Call socket/security APIs before network initialization in a controlled test configuration.
6. Suspend during active socket and HTTP traffic; verify cleanup and reinitialization behavior.
7. Measure network memory/object pressure with many sockets, buffers, or requests.

## 8. Implementation consistency checks

Before treating an implementation as complete, perform these internal consistency checks:

- Guest topology is identical in CPU query APIs, affinity validation, scheduler diagnostics, and constrained-mode modeling.
- Memory totals in query APIs exactly match allocation ledgers after deterministic operation sequences.
- Every handle type has generation validation and lifecycle-state validation.
- Every subsystem that can block has defined suspend behavior.
- Every asynchronous operation has defined completion, cancellation, or abort behavior across suspend.
- Every device object has an explicit invalidation generation.
- Crash capture does not depend on the subsystem being diagnosed unless redundancy exists.
- Loader, memory, and lifecycle locks have a documented order and are reviewed for callback reentrancy.
- Time APIs explicitly state whether they use guest title time, host monotonic time, or wall time.
- Input timestamps, audio positions, network timeouts, and frame timing do not all accidentally share one clock domain.

## 9. Prior-generation and inferred material

Some behavior is informed by Xbox One-family or general Windows semantics. It is included only where it explains the Xbox Series X|S contract or where the API itself is intentionally Windows-like. The main examples are:

- standard Win32 object and memory semantics;
- x64 ABI and unwind behavior;
- broad SEH/C++ exception interactions;
- SHAPE backward-compatibility context;
- some crash-dump helper implementation mechanics;
- some loader-lock and DLL-initialization hazards.

These should be validated on the target behavior being emulated before they are used as strict conformance requirements. The safest implementation posture is to preserve the semantic distinction but make exact thresholds configurable.

## 10. Bottom-line assessment

The documents in this directory are sufficient to design and implement a correctness-oriented system-runtime HLE layer. The strongest areas are topology, memory partitioning, lifecycle semantics, runtime initialization, networking initialization, crash architecture, and input/audio object behavior. The areas most likely to require future measurement or version-specific refinement are scheduler microtiming, exact constrained-mode resource folding, fragmentation policy, XAPU edge cases, input prediction internals, and Quick Resume invalidation rules.
