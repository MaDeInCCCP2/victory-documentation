# CPU, threading, timing, and ABI

## 1. Processor topology exposed to titles

Xbox Series X|S uses a custom eight-core AMD Zen 2-class processor. The cores are arranged as two four-core clusters. Each physical core has two logical processors when simultaneous multithreading (SMT) is enabled. A title does not receive the entire machine: the eighth physical core is reserved for non-title work, so the title-visible maximum is seven physical cores, or fourteen logical processors with SMT enabled.

The nominal frequencies are fixed rather than continuously variable in the way a desktop processor may boost or throttle:

| Console | SMT disabled | SMT enabled |
|---|---:|---:|
| Xbox Series X | 3.8 GHz | 3.6 GHz |
| Xbox Series S | 3.6 GHz | 3.4 GHz |

Frequency does not dynamically collapse because a title uses wide vector instructions. Power management exists at the platform level, but games are written against a fixed-frequency model.

The logical processor ordering exposes cluster structure. With SMT disabled the conceptual title/system layout is:

```text
<T-T-T-T> <T-T-T-X>
```

With SMT enabled:

```text
<T-T-T-T-T-T-T-T> <T-T-T-T-T-T-X-X>
```

In these diagrams each letter denotes one logical-processor position. `T` is title-visible; the pair of `X` positions in the SMT diagram denotes the two logical processors of the reserved physical core. Angle brackets separate clusters. The important consequence is not the exact notation but the ordering rule: logical processors are grouped so that the title can distinguish same-core SMT siblings, same-cluster cores, and cross-cluster cores. Non-title OS work is concentrated toward the end of the system-visible logical-processor range rather than spread randomly through the game cores.

On Xbox Series X|S the seventh title physical core is effectively dedicated to title use, unlike prior-generation arrangements in which system and title work could be more interleaved. This makes heavy use of seven worker lanes practical, but it does not make cross-cluster communication cheap.

### Emulator implication

Represent topology explicitly. Do not derive it from host CPU count. A guest affinity mask should be interpreted in terms of the fixed guest topology, then mapped onto host threads or a scheduler. Even if the initial implementation runs guest threads as ordinary host threads, retain:

- logical processor index;
- physical core index;
- SMT sibling index;
- cluster index;
- title/system visibility;
- current affinity mask;
- ideal-processor and previous-processor state where applicable.

This metadata is also required for diagnostics, scheduling traces, and future timing fidelity.

## 2. Core microarchitecture relevant to emulation

The processor implements x86-64 with the instruction-set extensions expected from a Zen 2 family part, including AVX2, FMA, BMI/BMI2, and cache-line instructions such as CLWB, plus MONITORX/MWAITX. The cache line size is 64 bytes.

Relevant throughput characteristics include:

- up to 11 micro-ops issued per cycle;
- up to 8 macro-ops retired per cycle;
- up to 224 micro-ops in flight;
- four integer ALU pipes and three address-generation pipes;
- a 256-bit floating-point datapath with two 256-bit multiply-capable pipes and two 256-bit add-capable pipes.

These facts explain optimization guidance, but they should not initially drive a cycle-counting implementation. Titles normally use timing and synchronization APIs rather than relying on exact retire widths. Still, the topology and vector capabilities are observable through CPU identification, performance behavior, and occasionally through assumptions baked into game binaries.

The platform supports 256-bit AVX2 execution natively. The recommended title-side optimization was to compile AVX2-enabled paths, keep hot vector loops 256 bits wide, and use SMT where appropriate. Reported title-level gains were approximately:

- several percent from simply enabling AVX2 code generation;
- up to about 2x in suitable dense loops from wider vectorization;
- roughly 10–50% from effective use of SMT, depending on the workload.

These are workload characteristics, not guarantees. An emulator need not reproduce them exactly unless it is attempting performance-compatibility testing.

## 3. x64 application binary interface

Titles use the Windows x64 calling convention. For normal compiled user code this means:

- the first four argument positions use `RCX`/`RDX`/`R8`/`R9` for integer or pointer values and `XMM0`–`XMM3` for floating-point or vector values, according to position and type;
- arguments beyond the first four positions are passed on the stack;
- for variadic or unprototyped calls, floating-point values must also be duplicated into the corresponding integer register when required by the Windows x64 rules;
- integer or pointer return values normally use `RAX`, while floating-point/vector return values use `XMM0` subject to type size and language ABI rules;
- the caller reserves 32 bytes of shadow space before a call;
- the stack is 16-byte aligned at call boundaries;
- `RBX`, `RBP`, `RDI`, `RSI`, `RSP`, `R12`–`R15`, and `XMM6`–`XMM15` are nonvolatile;
- `RAX`, `RCX`, `RDX`, `R8`–`R11`, and `XMM0`–`XMM5` are volatile;
- x64 unwind metadata in the executable describes frame layout for exception dispatch and stack walking.

The ABI is therefore not Xbox-specific at the machine-code level. The console-specific behavior enters through API availability, loader restrictions, memory partition accounting, scheduling topology, lifecycle semantics, and system-service behavior.

### Mixed host/guest execution

If the emulator executes x64 guest code natively, preserve the exact Windows x64 register and unwind contract around transitions into runtime code. Even if the host operating system uses the same ABI, treat every HLE service boundary as a full context transition in the design model:

1. capture the guest integer/vector state or establish a clearly documented native-entry shim;
2. save enough state to produce correct guest call stacks and exception contexts;
3. invoke the service implementation using host-safe conventions;
4. serialize return values and error state exactly as the guest API specifies;
5. resume at the correct guest instruction pointer.

If the emulator interprets or recompiles guest code, implement the ABI in the translation layer, including stack alignment, shadow space, variadic-call behavior, floating-point argument classification, and nonvolatile vector preservation. Faults inside translated service calls must be convertible back into guest-visible exception contexts.

## 4. Thread creation, naming, stacks, and local storage

The threading API surface is intentionally close to Win32: threads are created, named, assigned affinity and priority, suspended/resumed, waited on, and synchronized using familiar primitives. However, title threads run within the fixed console topology and are subject to lifecycle suspension.

Each thread consumes memory in at least two distinct ways:

- the thread stack, whose default reserve size is normally selected by the linker `/STACK` setting unless overridden at creation;
- thread-local storage allocations, which on the platform are allocated from a dedicated heap commonly identified in diagnostics as `TLSHeap`.

This distinction matters for memory emulation. Creating many threads can consume title memory even before user code does significant work. Do not treat thread objects as free metadata.

The platform also uses TLS to mark time-sensitive threads. That marking is not merely advisory; runtime APIs can inspect it.

## 5. Affinity, SMT, and scheduling behavior

Titles can partition work by logical processor affinity. The most important performance fact is that communication inside a cluster is cheaper than communication across the two four-core clusters. The performance penalty is large enough that threading guidance explicitly recommends reducing cross-cluster producer/consumer traffic even if doing so requires duplicating some data.

Useful affinity strategies include:

- assigning major engine lanes to distinct physical cores before filling SMT siblings;
- keeping tightly coupled producer/consumer pairs within one cluster;
- isolating a latency-critical thread from a throughput-oriented worker pool;
- avoiding frequent migration of hot threads across clusters;
- accounting for operating-system work concentrated near the end of the title-visible logical processor range.

SMT siblings share execution resources. Two independent heavy vector threads on sibling logical processors generally do not equal two physical cores. Conversely, SMT can improve utilization when one lane stalls on memory or has mixed scalar/vector work.

### Host mapping policy

A simple host implementation may create one host thread per guest thread and pass through affinity only approximately. A stronger implementation should use a guest scheduler model with the following policies:

- preserve requested affinity masks exactly at the guest API level;
- map guest logical processors to host hardware threads using configurable policy;
- avoid host core oversubscription for time-sensitive lanes;
- expose a diagnostic mapping table because host topology rarely matches the fixed guest topology;
- optionally simulate cluster-aware migration delays when collecting performance traces.

Do not use host affinity as the sole source of truth. Host CPUs may be heterogeneous, may have more or fewer cores, and may impose security or process restrictions that the guest model does not have.

## 6. Synchronization primitives and contention cost

The platform distinguishes kernel-backed primitives from user-level primitives. Kernel primitives are required for cross-process or kernel-visible behavior, but they are much more expensive under contention. User-mode primitives are roughly an order of magnitude cheaper when uncontended.

Representative measured costs from the platform guidance are:

| Operation | Approximate cost |
|---|---:|
| Acquire uncontended kernel synchronization primitive | 0.15–0.17 microseconds |
| Acquire contended kernel primitive within a cluster | about 2.5 microseconds |
| Acquire contended kernel primitive across clusters | about 4.2–4.3 microseconds |
| Uncontended user-level primitive | about one tenth the kernel cost |

The precise number depends on the primitive and measurement setup, but the relationships are stable:

- contention dominates;
- cross-cluster contention costs approximately 30–40% more than same-cluster contention;
- reducing contention is more important than micro-optimizing the uncontended path;
- user-level synchronization should be preferred when kernel object semantics are not needed.

`WaitOnAddress`-style waiting is slightly more expensive than the lightest primitives because address registrations are tracked in kernel-visible wait tables. It is still the appropriate primitive for many lock-free or futex-like designs.

SRW-style locks have an additional subtlety: a thread that resumes after being blocked can perform extra acquisition work compared with a simple uncontended acquire. Implementation should therefore distinguish fast-path ownership transfer from wake-and-reacquire behavior even if the timing is not modeled.

### MONITORX/MWAITX

The ISA includes MONITORX/MWAITX support, allowing a core to monitor a cache line and wait efficiently for a change. Platform examples use this primitive for low-latency spin or park loops. An HLE implementation does not need to expose kernel internals for this instruction because it is architecturally executed by guest code. If guest code is recompiled rather than run natively, implement monitor state per guest processor, invalidation on writes to the monitored cache line, timeout behavior, and interaction with thread blocking.

## 7. Time-sensitive threads

The runtime has an explicit concept of a **time-sensitive thread**. A thread marks itself using the threading API; the mark is stored as a TLS bit and can be queried by runtime services. The intent is to protect audio, input, rendering presentation, or other latency-critical code from accidentally calling APIs that can block for unbounded or poorly bounded time.

The core API surface consists of operations equivalent to:

- set the current thread as time-sensitive;
- clear or assert non-time-sensitive state;
- query whether the current thread is time-sensitive.

Runtime APIs that are unsafe in such threads can detect the flag and report violations. Depending on configuration and debugger state, violations can appear as debugger breaks, diagnostic output, or error-reporting telemetry. The purpose is early detection during development, not a security boundary.

Examples of operations that must be treated cautiously on a time-sensitive thread include:

- network initialization and network operations;
- many system-service calls;
- blocking file I/O;
- object creation that may allocate or synchronize with system services;
- runtime operations whose implementation may take locks or wait for device state.

An emulator should maintain this flag per guest thread even if initially no APIs enforce it. It is cheap state and is essential for later diagnostics. A debug mode should log or break when APIs marked as unsafe are invoked from a time-sensitive thread.

## 8. Priorities, scheduling, and preemption

The public model is broadly Windows-like, but exact priority behavior is less important than the following constraints:

- the number of physical execution resources is fixed;
- lifecycle suspension can freeze all title threads;
- constrained execution reduces available CPU throughput;
- time-sensitive behavior is contractual even where priorities appear similar;
- non-title system work consumes resources outside the title's control.

Implement priorities as ordered scheduling hints with preemption semantics, not as exact host-priority pass-through. Host priority inversion, host power management, or host core parking can otherwise distort behavior. In a correctness-first emulator, it is acceptable to rely on the host scheduler, provided guest priorities and affinities are represented and the implementation never depends on them for correctness.

## 9. Timing counters and suspend behavior

The invariant timestamp counter and system time are important compatibility surfaces. Since the June 2021 platform generation, timestamp-counter-based time measurement excludes time spent suspended: `rdtsc`/invariant TSC and performance-counter-derived game time effectively freeze while the title is suspended, then continue after resume. Wall-clock time continues.

Consequences:

- a frame delta computed from TSC or the high-resolution performance counter should not explode merely because the title was suspended;
- a title that needs wall time must use an API explicitly intended for wall-clock or system time;
- frame timing state, frame tokens, and presentation scheduling are not valid across suspend/resume even if the TSC delta appears continuous;
- quick resume must not appear as a long simulation step.

An emulator should therefore maintain separate clocks:

1. **guest monotonic title time**, paused during suspension;
2. **host monotonic time**, never paused;
3. **wall-clock time**, affected by host/system date-time behavior;
4. optionally, **virtual deterministic time** for replay or testing.

Implement `rdtsc`, performance counters, frame timers, and asynchronous deadline behavior in terms of these distinct clocks. A single monotonic clock is insufficient.

## 10. Diagnostic behavior worth emulating

Platform performance tooling can capture context switches with callstacks and can identify threads that float across cores. Even if the emulator does not implement such a profiler initially, expose enough instrumentation hooks to answer:

- which guest logical processor ran a thread;
- when a thread migrated;
- whether migration crossed a cluster;
- when a synchronization primitive blocked;
- whether a wait crossed a suspend boundary;
- which API was invoked on a time-sensitive thread.

These events are also useful for validating the HLE layer against recorded retail behavior.

## 11. Recommended emulation defaults

For a first correctness-oriented implementation:

- use fixed guest topology: 7 physical cores, 14 logical processors when SMT is enabled;
- represent clusters and SMT siblings even if host scheduling ignores them;
- maintain per-thread affinity, priority, suspend state, TLS, time-sensitive flag, and ownership of synchronization objects;
- implement kernel object waits with proper timeout, alertable/wait-all semantics, and object-state transitions before optimizing;
- use host native synchronization primitives but avoid leaking host-specific behavior into guest-visible results;
- freeze guest title time during suspension and keep wall time running;
- log cross-cluster communication and time-sensitive violations only as diagnostics.

For later performance-oriented implementations:

- map guest lanes to host cores deliberately;
- penalize cross-cluster synchronization and migration in traces;
- model contended kernel waits separately from fast user waits;
- expose configurable scheduling latency and preemption granularity;
- validate that latency-critical input/audio paths are not placed behind unrelated global runtime locks.
