# Exceptions, crash handling, and dumps

## 1. Exception layers present in titles

Xbox Series X|S titles use the normal Windows x64 exception model in combination with C++ exceptions and platform crash reporting. Four distinct layers must be understood separately.

1. **Structured Exception Handling (SEH)** — frame-based `__try` / `__except` / `__finally` handling for processor and software exceptions.
2. **Vectored exception handling** — process-wide handlers called before frame-based SEH dispatch.
3. **C++ exceptions** — language-level `throw` / `catch`, implemented on top of the x64 unwind machinery and compiler runtime.
4. **Unhandled exception filtering** — the final title-controlled filter invoked when no frame handles an exception, followed by platform error reporting if the filter allows it.

These layers interact. Catching every exception in C++ does not replace SEH. Registering a vectored handler does not replace the unhandled-exception filter. The unhandled filter is not a safe general-purpose process supervisor.

## 2. x64 unwind model

On x64 there is no dynamic chain of frame registration structures like older 32-bit SEH implementations. Instead, static unwind metadata in the executable describes how to unwind each function frame. At exception time the system:

1. captures the faulting thread context;
2. scans for vectored handlers;
3. walks the stack using unwind metadata;
4. evaluates frame exception filters where present;
5. executes cleanup or selected handlers during unwind;
6. if no frame handles the exception, invokes the unhandled-exception filter;
7. proceeds to platform error reporting and process termination as directed by the filter result.

Because unwind metadata is static and table-driven, normal execution has little or no C++ exception overhead. Cost is concentrated at throw/unwind time. This is an important behavioral fact but not a license to use exceptions as routine control flow.

An emulator executing guest code non-natively must implement function-frame metadata scanning, filter evaluation, unwind callbacks, and context restoration. If guest code runs natively, the host mechanism may perform much of this work, but transitions into HLE services must still preserve correct guest contexts and must not accidentally treat host exceptions as guest exceptions.

## 3. Exception record and context

A guest-visible exception is defined by at least:

- exception code;
- exception flags;
- nested exception record pointer;
- exception address;
- exception parameters;
- full or partial thread context;
- faulting thread ID and process context.

Processor exceptions include access violation, illegal instruction, divide error, breakpoint, single step, alignment faults, and stack-related failures. Software exceptions can be raised explicitly through an exception-raising API. C++ exceptions use implementation-specific exception codes and parameters but still flow through compatible unwind machinery.

The context must represent the machine state at the faulting instruction, not at some later cleanup point. Crash diagnostics are otherwise misleading. If the emulator recompiles code, translate host faults back into the guest instruction pointer, guest stack pointer, and guest register state.

## 4. Filter return values

The unhandled exception filter returns one of three fundamental dispositions:

- **execute handler** — proceed to the top-level handler path, normally allowing platform crash reporting and termination;
- **continue search** — continue normal unhandled-exception processing;
- **continue execution** — resume at the exception point, if the exception type and context permit continuation.

Continuing execution is useful in controlled samples or debugging tools but is generally not a safe shipping-title pattern. If the faulting instruction is retried without changing state, it will usually fault again. Even when continuation appears to work, process invariants may already be broken.

The recommended retail behavior is to perform limited diagnostic capture and then invoke the previously installed unhandled filter or otherwise continue into the platform error-reporting path. Replacing the platform path entirely can prevent crash telemetry from being generated.

## 5. Per-thread protection pattern

A robust title often wraps each thread entry in an SEH frame. The frame allows thread-level capture before the process-level unhandled filter. If the title cannot safely continue, the filter should return continue-search rather than swallow the exception.

A common architecture is:

```text
thread entry
  __try
    real thread body
      C++ try/catch for recoverable language exceptions
  __except(process-level or capture filter)
```

The thread body is often split into a separate function because a function that requires object destructors or stack unwinding cannot always also contain the desired structured-exception frame in the way the sample pattern requires. The exact compiler rule is implementation-specific, but the architectural lesson is general: separate the protected entry trampoline from ordinary C++ code.

## 6. C++ exceptions

C++ exceptions are appropriate for recoverable language-level errors but should not hide fatal process corruption. A typical title-level policy is:

- catch expected exception types near the subsystem that can recover;
- catch unknown `std::exception` or ellipsis exceptions only at controlled boundaries;
- translate fatal categories into explicit error reporting or raise an appropriate SEH exception;
- do not catch and continue after memory corruption, stack overflow, or impossible invariant failures.

`std::bad_alloc` deserves special care. It may represent ordinary memory pressure, but in a fixed-partition system it can also indicate that the title has exhausted memory in a way that makes further diagnostic allocation unsafe. Crash code must avoid requiring large new allocations.

## 7. Platform error reporting and custom data

The platform integrates with Windows Error Reporting-style crash collection. Titles can register additional files or memory regions early so they are included if a crash occurs. Key principles:

- register data early, during stable initialization;
- do not wait until the exception occurs to create or register files;
- close or at least flush log files before entering final error reporting;
- keep registered data small and anonymous where possible;
- a registered memory block is limited, with 64 KB being the practical maximum block size used by title guidance.

Crash-time code runs when the process is in an unknown state. It may have no heap, may be inside a broken lock, may be nearly out of memory, or may be executing during a lifecycle transition. Therefore preallocation and simple control flow are essential.

## 8. Crash-dump writing

Writing a dump inside the crashing process is fragile. The preferred pattern is a separate helper process created early. The recommended architecture is:

1. during initialization, create named shared memory and named events;
2. start a small helper process;
3. when the unhandled filter runs, store the faulting thread ID and exception pointers in shared memory;
4. signal the helper process;
5. the helper writes a dump of the title process;
6. the helper signals completion;
7. the title filter continues into the platform error-reporting path.

The shared-memory region is small and contains metadata, not the full dump. In the sample architecture it includes:

- shutdown flag;
- crashing thread ID;
- dump type;
- exception pointers;
- output file base name;
- application name.

The helper uses process enumeration or a known process identity, opens the target process, and writes a dump file. File names are made unique by appending a numeric suffix when necessary. Buffers are flushed before closure.

### Important implementation details

- Create shared memory and helper process during startup, not after the crash.
- Do not rely on ordinary heap allocation in the crashing filter.
- Do not upload the dump synchronously from the crashing filter.
- Do not write logs through complex buffered frameworks that may themselves be broken.
- Account for repeated crashes or multiple existing dump files.
- Treat helper-process failure as nonfatal to platform crash reporting.

## 9. Upload policy

Crash dumps should be uploaded later, when the process is stable. A good time is during a subsequent launch or an idle period. Uploading during exception processing is unreliable because the network stack may be the failing subsystem, may be uninitialized, or may already have been torn down for suspension.

A practical policy is:

- scan the dump directory at startup;
- upload pending files on a low-priority background thread;
- delete a file only after confirmed successful upload;
- if upload is interrupted, leave the file for a future attempt;
- never block startup or gameplay on upload completion.

## 10. Suspend/resume interaction

Crash handling during suspend and resume is uniquely dangerous. The title has a limited lifecycle budget. If expensive dump writing or upload work occurs inside that window, the platform can terminate the title in the middle of crash processing.

The recommended behavior is to maintain a simple atomic or volatile state flag indicating whether the process is currently in suspend/resume handling. When an exception occurs in that state:

- avoid expensive dump generation;
- avoid file uploads or complex logging;
- perform only minimal state capture;
- allow the platform error-reporting path to proceed quickly.

This does not mean lifecycle-related crashes should be invisible. It means the title must not extend the suspend/resume overrun risk by performing unbounded work in a constrained window. The platform itself can capture failures that bypass title handlers.

## 11. Kernel and object state relevant to crash capture

Crash writing consumes memory and kernel objects. A process that crashed because it exhausted memory or kernel quota may be unable to allocate normal diagnostic resources. Preallocation is therefore not just a reliability nicety; it is necessary because common crash causes directly affect the resources required for diagnosis.

An HLE implementation should ensure that its object system supports:

- creating diagnostic shared memory before crashes;
- a separate diagnostic object namespace;
- capturing a coherent thread list even when some threads are frozen;
- reading memory from a crashing process without executing guest code;
- writing a dump format without requiring the guest allocator;
- marking whether the crash happened inside lifecycle transition.

## 12. Dump-content expectations

A useful crash dump or equivalent diagnostic artifact must contain enough information to reconstruct:

- faulting thread register context;
- guest instruction pointer and stack pointer;
- call stack with module bases and symbols;
- loaded-module list;
- memory regions and protection/classification;
- exception record and nested exception data;
- thread states and wait reasons;
- selected title-provided memory blocks or logs;
- lifecycle state;
- runtime initialization state;
- memory and kernel-object accounting summary.

If the emulator does not emit a traditional minidump initially, it should still emit a structured crash bundle containing equivalent information. Later it can translate that bundle into a standard debugger-consumable format.

## 13. Recommended emulator architecture

Implement exception handling as four cooperating services.

### 13.1 Guest exception dispatcher

Responsible for architectural fault translation, vectored handlers, SEH frame walking, filter evaluation, and continue/execute disposition. It must operate on guest contexts.

### 13.2 Crash-context service

Preallocates or snapshots information needed during failure: process ID, thread list, module list, memory-map summary, lifecycle state, runtime state, and registered diagnostic data.

### 13.3 Helper-process service

Implements the controlled helper-process model. It uses guest shared memory and events even if internally hosted in one emulator process. It must not execute arbitrary crashing-process code.

### 13.4 Crash persistence service

Writes crash bundles or dumps, manages unique names, scans pending files, and performs deferred upload/export. It should be independent of the runtime networking object graph so crashes caused by networking do not recursively break it.

## 14. Error propagation across HLE calls

Most API errors are not exceptions. Runtime services generally return `HRESULT`, Win32-style error codes, or boolean/status values. Do not turn ordinary failure into a guest processor exception. Conversely, memory-access faults caused by bad guest pointers inside an HLE implementation must not crash the emulator host. Validate guest memory access and synthesize the correct guest-visible error or exception behavior.

A compatibility implementation needs explicit policy for three categories:

1. **contractual API failure** — return the documented error;
2. **guest memory fault** — produce a guest exception record and dispatch it;
3. **emulator internal invariant failure** — fail the emulation safely and emit a host diagnostic, never silently corrupt guest state.

## 15. Validation tests

Useful tests include:

1. Null-pointer write on a worker thread reaches vectored, frame, and unhandled layers in the correct order.
2. C++ throw is caught by the correct typed handler and unwinds destructors.
3. Unhandled exception invokes the registered filter with the faulting thread context.
4. Filter continuation into platform reporting preserves telemetry behavior.
5. Pre-registered file and memory block appear in the crash bundle.
6. Dump helper works even when the crash occurred while the title heap is corrupted.
7. Crash during simulated suspend does not perform expensive dump/upload work.
8. Pending dumps from a prior run are found and processed on a stable later run.
9. Stack unwind through translated or recompiled code produces correct guest frames.
10. Bad guest pointers passed to HLE APIs are handled without crashing the host emulator.
