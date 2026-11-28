# HLE implementation guide

## 1. Design goal

A high-level emulation layer should reproduce the contracts that titles observe, not the internal implementation of the retail operating system. The correct unit of work is therefore not a list of API functions. It is a set of interacting object systems:

- process and loader;
- thread and scheduler;
- memory and resource accounting;
- synchronization and wait engine;
- lifecycle state machine;
- exception dispatcher and crash infrastructure;
- runtime-generation and handle registry;
- input, audio, networking, and time services.

A function stub that returns success without maintaining these objects is often worse than an unimplemented function because it hides incompatibility until much later.

## 2. Architectural overview

Use a layered design.

```text
Guest executable / guest threads
        |
ABI transition and syscall/import dispatch
        |
Versioned API facades
        |
Canonical object services
        |
Lifecycle, memory, scheduler, object-table core
        |
Host abstraction layer
        |
Host OS, host CPU, host audio/input/network
```

The most important boundary is between **versioned API facades** and **canonical object services**. Facades implement exact calling conventions, structure versions, errors, and edge cases. Canonical services implement semantics once. This avoids duplicating lifecycle bugs across dozens of API entry points.

## 3. Core object model

Every kernel-visible or runtime-visible object should have a common header in the implementation:

```text
Object {
    object_id
    type
    generation
    owning_process
    owning_module_or_component
    reference_count
    handle_count
    lifecycle_state
    memory_charge
    creation_time
    diagnostic_name
}
```

Not every field must exist literally, but the concepts must be representable. Handles should be indirected through a per-process table rather than exposed as host pointers. A handle value should encode or map to generation information so stale handles fail reliably.

Handle operations need uniform rules:

- duplicated handles increment object references;
- closing a handle decrements references but need not destroy immediately;
- suspended or lifecycle-invalid objects remain allocated but fail use;
- process termination closes handles even if guest destructors do not run;
- cross-process handles are allowed only for explicitly supported object types.

## 4. Process and loader implementation

Implement a guest process as a full object, even if there is usually only one:

```text
GuestProcess {
    process_id
    address_space
    handle_table
    module_list
    thread_list
    memory_ledgers
    runtime_generation
    lifecycle_state
    crash_state
    package_identity
}
```

Loader responsibilities were detailed in the loader document. Implementation priorities are:

1. safe PE parsing;
2. correct image mapping and relocations;
3. import binding to versioned HLE services;
4. TLS initialization;
5. unwind registration;
6. entry-point ordering;
7. module classification and partition-aware memory redirection.

Use a loader transaction. If dependency loading fails, the transaction should roll back mappings, references, TLS indices, and initialization state in a controlled way.

For helper processes, implement distinct process IDs and handle tables even if initially hosted in one host process. This preserves the object model and avoids rewriting the architecture later.

## 5. Thread and wait-engine implementation

A guest thread object should contain:

```text
GuestThread {
    thread_id
    owning_process
    guest_context_or_execution_token
    stack_range
    tls_slots
    runtime_tls_flags
    affinity_mask
    priority_class_and_level
    ideal_processor
    current_guest_processor
    suspend_count
    lifecycle_wait_state
    time_sensitive
    termination_state
}
```

Implement waiting as a canonical engine rather than duplicating logic per synchronization primitive. The wait engine should support:

- single-object and multi-object waits;
- wait-any and wait-all;
- timeouts in guest time domains;
- abandoned-owner semantics where applicable;
- alertable or interruptible behavior if exposed;
- lifecycle freeze interaction;
- object-state inspection without host race leakage;
- wait diagnostics: owner, waiter list, acquisition order, cluster crossing.

Synchronization primitives can then be thin semantic wrappers:

- events: manual/auto reset and signaled state;
- semaphores: count and maximum;
- mutexes: ownership, recursion, abandonment;
- SRW-like locks: shared/exclusive ownership and wake ordering;
- condition variables or address waits: keyed wait queues;
- critical sections: user-mode fast path with kernel fallback behavior only as a diagnostic/performance distinction.

Correctness first means waiters wake exactly when object state and timeout rules require. Performance fidelity can later model fast paths, contention cost, and cross-cluster delay.

## 6. Scheduler model

A full cycle-accurate scheduler is unnecessary. A practical model has three layers:

1. **Guest readiness** — thread state, priority, affinity, lifecycle, and synchronization blocking.
2. **Guest processor assignment** — fixed 7-core/14-logical topology and cluster metadata.
3. **Host execution mapping** — host threads or fiber/coroutine scheduling.

The host mapping can initially be one host thread per guest thread. The important part is not to let host behavior erase guest-visible state. For example, if a thread's affinity excludes a guest processor, diagnostics and scheduling decisions should never report it running there even if the host thread floats.

For constrained mode, reduce execution capacity using scheduler tokens or weighted time slices. For suspended mode, stop scheduling all title threads. Freezing host threads safely is difficult; therefore do not implement suspension by externally suspending arbitrary host threads at random machine-code positions if the emulator executes translated or service-boundary-controlled code. Instead, use safe points:

- HLE service entry/exit;
- translated basic-block or instruction-scheduling checkpoints;
- cooperative wait and timer boundaries.

If executing native x64 guest code, use a controlled virtualization or signal/checkpoint design that can capture coherent contexts. This is one of the hardest parts of lifecycle emulation and should be designed early rather than retrofitted.

## 7. Memory manager implementation

Implement memory as a guest resource model over host backing storage. Required data structures:

- interval tree for virtual reservations and mappings;
- page-size-aware physical pool;
- bandwidth-class pool separation;
- protection and cache-attribute metadata;
- per-partition byte/page accounting;
- kernel-object quota ledger;
- allocation tag table.

At first, physical contiguity can be simulated with a free-list or bitmap even though host memory is not actually contiguous. This gives correct failure and fragmentation behavior. Large pages should be quantized exactly. Memory queries must be ledger-driven.

Use guard pages or validation around guest memory operations. Every HLE API that reads or writes guest memory should use checked accessors that validate:

- range commitment and mapping state;
- protection;
- alignment requirements;
- lifecycle state where relevant;
- cross-process accessibility.

Do not trust guest pointers. An emulator crash caused by a bad guest pointer is an implementation defect.

## 8. Lifecycle service implementation

The lifecycle service is the center of the runtime. It should own transition state and invoke ordered subsystem handlers.

Recommended implementation properties:

- transitions are transactions with phases;
- handlers declare ordering dependencies;
- every transition has a deadline policy;
- all state changes are logged with time-domain stamps;
- termination is possible from every state;
- restore/resume does not skip invalidation logic.

A transaction can be represented as:

```text
LifecycleTransition {
    from_state
    to_state
    reason
    deadline
    current_phase
    completed_subsystems
    failed_subsystem
    abort_behavior
}
```

Subsystems must distinguish three concepts:

1. **quiesce** — stop producing new work;
2. **invalidate** — mark handles/devices stale;
3. **reinitialize** — recreate host-side or service-side state after resume.

Mixing these concepts creates common bugs such as closing objects too early, reusing stale handles, or restarting producers before dependencies are ready.

## 9. Time services

Implement separate clocks and make every API declare its domain:

```text
HostMonotonic
GuestTitleTime       ; pauses during suspended title time
GuestWallClock
GuestDeterministic   ; optional test/replay clock
```

Use host monotonic time for internal deadlines. Use guest title time for frame deltas and performance counters. Use wall time where the API contract implies date/time. During suspension, freeze the title-time offset rather than rewriting all timestamps.

Timers and asynchronous operations need explicit suspend behavior. Some may complete with abort-style errors, some may be delayed, and some may remain valid depending on object type. Do not use one universal timer policy.

## 10. Exception and crash implementation

The exception dispatcher must be built around guest contexts. Key structures are:

```text
GuestExceptionRecord
GuestContext
VectoredHandlerEntry
UnwindRegistration
FrameFilterInvocation
CrashGeneration
```

Implement a strict separation between:

- synchronous architectural exceptions;
- software-raised exceptions;
- C++ exception machinery;
- ordinary API error returns.

Do not allow host exceptions to cross guest frames uncontrolled. Wrap every API boundary. If an internal emulator bug occurs, fail emulation with a clear diagnostic rather than synthesizing a misleading guest access violation.

The crash system should be operational before complex subsystems are complete. Early in development it is the main tool for diagnosing loader, memory, and threading errors. Implement preallocated crash state, module lists, memory summaries, thread contexts, and lifecycle state first. Add standard minidump export later if needed.

## 11. Runtime-generation and handle validation

The Gaming Runtime requires generationed handles. Implement a central registry keyed by handle value. On object creation, bind the object to the active runtime generation. On lookup:

1. validate process ownership or allowed sharing;
2. validate object type;
3. validate generation;
4. validate lifecycle state;
5. validate operation-specific state.

Failure ordering matters because titles and tests can observe which error is returned. Write down ordering per API family rather than using an ad-hoc nested `if` style everywhere.

Track active objects during runtime uninitialization. If references remain, implement terminal uninitialize failure: keep the implementation inert, remember the error, and invalidate old-generation handles.

## 12. Input implementation

The input core should be a timestamped event stream. Host input devices or synthetic input producers write raw reports into this stream. Versioned facades then expose readings.

Key implementation requirements:

- monotonically increasing timestamps;
- immutable reading objects;
- device identity/generation;
- connection/disconnection events;
- focus state;
- optional filtering by device and input kind;
- fixed-format gamepad interpretation;
- callback registration tokens.

Do not couple input directly to frame boundaries. Add a presentation/simulation latency model separately. DLI prediction can be implemented later using read timing history, but input timestamps should be correct from the beginning.

## 13. Audio implementation

Implement audio as endpoint, stream, and offload-client objects.

```text
AudioEndpoint {
    generation
    format_capabilities
    lifecycle_state
}

AudioStream {
    endpoint_generation
    format
    buffer_queue
    mix_position
    lifecycle_state
}

AudioOffloadClient {
    client_id
    command_queue
    response_queue
    memory_requirements
    pending_commands
    fatal_state
}
```

Even if compressed audio is initially decoded in software, preserve the command/response structure. Validate 16-byte alignment, outstanding responses before disconnect, packet-duration constraints, channel constraints, and fatal-device behavior. This enables middleware compatibility even before performance offload is meaningful.

The host backend can mix at its own quantum internally, but guest-visible positions and callbacks should follow the expected guest cadence.

## 14. Networking implementation

The network service needs an explicit initialization state machine. Do not initialize sockets implicitly as a side effect of unrelated calls.

```text
NetworkUninitialized
NetworkStarting
NetworkInitialized
NetworkSuspending
NetworkClosed
```

Connectivity-hint callbacks should be generationed and dispatched through the runtime task/callback model. All network objects should be registered for suspend cleanup. Blocking operations need cancellation tokens tied to lifecycle transitions.

Use host sockets behind a guest object layer. Preserve guest error codes and object lifetimes rather than leaking host socket errors directly. Track buffer usage approximately so kernel-memory pressure can be modeled.

## 15. Asynchronous task/callback model

Runtime services use asynchronous tasks, callbacks, and queues. Implement a canonical task system rather than ad-hoc threads per feature.

Required properties:

- immediate, serial, or worker dispatch modes;
- completion ordering;
- cancellation and abort semantics;
- lifecycle-aware draining;
- reference counting of callback context;
- protection against use-after-free when callbacks are unregistered;
- diagnostics for callbacks invoked on time-sensitive threads.

Many runtime deadlocks arise because callbacks are invoked while internal locks are held. Establish a rule: object-state mutation occurs under lock, but user callback invocation occurs after releasing internal locks unless the API explicitly requires synchronous in-lock behavior.

## 16. Error taxonomy and logging

Create a small number of internal error categories and map them precisely at API boundaries:

- invalid parameter;
- invalid handle;
- wrong generation;
- wrong lifecycle state;
- object not initialized;
- insufficient memory;
- insufficient kernel-object quota;
- device removed or lifecycle-invalid;
- operation aborted;
- timeout;
- unsupported option/version;
- internal emulator failure.

Log every error with object ID, thread ID, lifecycle state, runtime generation, and API facade version. Without this context, compatibility bugs are extremely difficult to diagnose.

## 17. Configuration model

The emulator should expose a system-runtime configuration profile rather than hard-coding one console:

```text
console_model: SeriesX | SeriesS
memory_mode: standard | advanced
smt_enabled: bool
retail_or_devkit_behavior: enum
network_initialization_delay: ms
lifecycle_suspend_budget: ms
kernel_object_quota: bytes
input_sync_enabled: bool
quick_resume_enabled: bool
deterministic_mode: bool
```

Changing the profile should alter query results and enforcement consistently. For example, Series S configuration must not merely report a smaller budget while still allocating as though Series X memory is available.

## 18. Testing strategy

Use layered tests.

### Unit tests

- object lifetime and handle generation;
- memory ledger arithmetic;
- wait-object state transitions;
- runtime initialization reference counts;
- input reading immutability;
- network initialization state machine.

### Contract tests

- exact error codes for invalid handles and lifecycle states;
- suspend invalidation behavior;
- memory failure behavior;
- loader TLS and import ordering;
- exception dispatch ordering.

### Integration tests

- render/audio/network active during suspend;
- multiple threads contending across clusters;
- memory pressure during DLL load;
- crash while heap is corrupted;
- Quick Resume save/restore with stale objects.

### Fuzz and adversarial tests

- malformed PE headers and sections;
- bad guest pointers;
- invalid packet sizes and alignment in audio offload commands;
- abrupt termination at random lifecycle phases;
- handle reuse and generation wrapping;
- concurrent close/use races.

## 19. Implementation milestones

### Milestone 1: object and lifecycle skeleton

Processes, threads, handles, memory ledger, lifecycle transitions, basic runtime initialization. No performance emulation required.

### Milestone 2: executable execution

PE loading, imports, TLS, unwind registration, thread startup, guest ABI boundaries, basic exception dispatch.

### Milestone 3: memory and synchronization fidelity

Page classes, bandwidth classes, quotas, kernel object accounting, full wait engine, time-sensitive diagnostics.

### Milestone 4: device-service correctness

Input stream, audio endpoint/offload objects, network initialization and suspend behavior, runtime task queues.

### Milestone 5: crash and Quick Resume

Crash bundles, helper-process model, dump export, snapshot/restore, generationed invalidation.

### Milestone 6: performance compatibility

Cluster-aware scheduling, contention cost modeling, input latency prediction, audio offload timing, memory fragmentation tuning.

## 20. Highest-risk design decisions

The following decisions should be made before large-scale API implementation:

1. How native or translated guest execution reaches safe suspend points.
2. How host faults are translated into guest exception contexts.
3. Whether helper processes are simulated or real host processes.
4. How physical-page fragmentation is modeled over host memory.
5. How lifecycle transactions interact with in-flight host asynchronous operations.
6. How runtime generations are encoded in handles.
7. How guest threads are mapped to host execution without losing topology metadata.
8. How package identity and build metadata affect Quick Resume validity.

Changing any of these late can invalidate large parts of the implementation.

## 21. Practical correctness rule

When uncertain, prefer deterministic state-machine fidelity over optimistic success. A compatibility layer that correctly returns an error, invalidates a stale object, or blocks a forbidden operation teaches a title to exercise real recovery paths. A stub that falsely succeeds creates hidden state corruption and makes later debugging much harder.
