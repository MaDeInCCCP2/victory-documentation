# Lifecycle, process lifetime management, and Quick Resume

## 1. Lifecycle states

The platform manages titles through a small set of foreground lifecycle states:

- **Running** — the title has focus and normal access to CPU, GPU, memory, input, audio, networking, and devices.
- **Constrained** — the title continues executing but with materially reduced resources and without normal foreground input focus.
- **Suspending** — the transition state in which the title must quiesce itself.
- **Suspended** — title threads are not scheduled and the title image is preserved.
- **Not running** — the process is absent or terminated.

These are not hints. They are enforced platform states. Title code must react to them correctly, and the runtime changes API behavior around the transitions.

An emulator should implement lifecycle as an explicit global state machine, with every subsystem subscribing to state transitions. Do not implement it as a flag read only by the main loop.

## 2. Constrained execution

Constrained mode is not simply lower priority. It changes the resource envelope. The standard hardware behavior is approximately:

- title CPU execution is reduced to the equivalent of four physical cores;
- core 0 and core 1 remain effectively unaffected;
- cores 2 and 3 are folded onto shared execution capacity;
- cores 4, 5, and 6 are folded onto shared execution capacity;
- the title receives roughly 45% of normal GPU capability;
- memory size and memory contents are not reduced;
- normal input focus is lost.

The exact scheduling mechanism is less important than the observable contract: threads continue to run, but CPU and GPU throughput are sharply reduced. Titles are expected to remain responsive enough to transition cleanly if a full suspend follows.

### Emulator implementation

Implement constrained mode by altering scheduling weights or time slices, not by pausing arbitrary threads. A robust emulation can:

- reduce the guest scheduler's CPU budget;
- reduce GPU submission/processing budget if a GPU emulation layer exists;
- expose input-focus loss;
- preserve memory contents and object state;
- continue timers and asynchronous cancellation semantics as appropriate.

Do not silently treat constrained mode as suspended. Many lifecycle bugs come from confusing these states.

## 3. Suspension contract

When suspension begins, the title receives a suspend notification or callback. It is expected to quiesce activity quickly. The practical budget is about one second for the title-controlled portion of the transition. If the title overruns the allowed window, the platform can terminate it rather than allow indefinite delay.

Suspension is whole-process execution freezing. Once the platform completes the transition:

- no title thread is scheduled;
- the memory image is preserved;
- kernel objects can remain in place, but many device or service objects become invalid;
- asynchronous platform operations in flight commonly fail or complete with an abort-style error;
- the graphics presentation state is discarded or invalidated;
- network state must be assumed lost unless a specific API explicitly says otherwise.

The title's suspend callback is asynchronous in the sense that it does not simply freeze the process inside the callback. The title commonly acknowledges the callback and then waits on its own event or deferral mechanism until resume or termination. This permits the main engine threads to coordinate shutdown of graphics, audio, network, and save operations.

### Critical ordering

Suspend work must be ordered. A safe conceptual sequence is:

1. note that suspension is in progress;
2. stop issuing new work that depends on devices or services;
3. quiesce rendering, audio, input, networking, and background jobs;
4. complete or abort critical persistence operations;
5. invalidate or close lifecycle-dependent handles;
6. acknowledge readiness;
7. wait without consuming CPU until resume or termination.

The exact order varies by title architecture, but the principle is stable: stop producers before draining consumers, and do not leave worker threads racing device teardown.

## 4. Runtime auto-suspended state

After the title completes its suspend handling, the Gaming Runtime itself enters a suspended state. Calls into runtime services during that window can fail with a dedicated suspended error, represented by `E_GAMERUNTIME_SUSPENDED`. This is distinct from an ordinary initialization error.

An emulator should distinguish at least these runtime states:

```text
uninitialized
initializing
initialized
suspending-runtime
suspended-runtime
resuming-runtime
uninitializing
uninitialized-terminal-error
```

Do not merge all post-initialization failures into one generic error. Titles often branch on specific runtime HRESULTs during development diagnostics.

## 5. Graphics suspend/resume contract

Graphics suspension is explicit. The platform requires the render thread to bracket graphics quiescence with operations conceptually equivalent to `SuspendX` and `ResumeX` on the graphics command queue. Important behaviors include:

- both operations must be issued from the render thread/graphics queue context;
- ordinary graphics calls made between suspend and resume can fail or trigger errors;
- frame scheduling state is cleared;
- the presentation queue is flushed;
- tokens and statistics from before resume are not valid afterward;
- frame events and frame intervals must be re-established after resume;
- waiting on a frame event can fail with a device-removed-style error across the transition.

The platform saves only selected GPU state necessary for system operation, such as context registers, certain internal memory regions, index-buffer-related state, and control-processor memory. It does not preserve the title's logical frame pipeline as though suspension never happened.

After resume the title must recreate or re-establish frame pacing state rather than continuing to consume stale tokens. This distinction is important even if guest title time does not jump forward.

### Emulator implementation

Even in a correctness-first implementation without a full GPU model, maintain a graphics lifecycle object with states such as:

```text
active
suspending
suspended
resuming
active-needs-frame-state-reinit
```

Invalidate frame schedules and pending presentation operations during suspend. Require explicit re-establishment before returning success. This creates the correct title behavior and prevents false assumptions in later GPU integration.

## 6. Timing behavior across suspension

Since the relevant platform generation, timestamp-counter-based measurement excludes time spent suspended. In practical terms:

- invariant TSC / performance-counter-derived game time freezes while suspended;
- wall-clock time continues;
- a simulation delta does not become enormous merely because the title was suspended;
- frame tokens, frame statistics, and presentation cadence are still invalidated even though the counter did not jump.

The emulator must therefore maintain separate time domains. Freezing title time does not mean pretending no state changed. Device objects, network state, audio endpoints, and frame schedules still undergo lifecycle invalidation.

## 7. Audio behavior

Audio objects do not survive suspension as usable endpoints. Device interface objects and streams must be treated as invalid across resume. The expected pattern is:

- stop submitting new audio work during suspend;
- allow already submitted hardware commands to drain or complete without adding more;
- invalidate device and stream objects;
- re-enumerate devices during or after resume handling;
- recreate streams and reconnect hardware offload clients as required by the relevant audio API.

For XAPU-style hardware offload, newer platform generations relaxed the need to re-establish every hardware connection in some Quick Resume paths, but the safe title-level contract remains to stop command submission during suspension and validate objects after resume. An emulator should expose conservative invalidation unless implementing a specific newer behavior.

Audio render timing must not accumulate a huge backlog during suspension. Discard or complete queued host-side work according to the emulated API contract.

## 8. Networking behavior

Networking is lifecycle-sensitive at two levels.

First, the network stack itself has an initialization state. Titles must wait until network initialization is complete before using sockets, security APIs, HTTP stacks, or most networking middleware. Suspend resets this state. On resume, the title must wait again for network initialization before recreating connections.

Second, nearly all networking handles and objects must be closed or torn down on suspend. This includes sockets and socket-derived state, sessions, request handles, security contexts, and middleware objects that are not explicitly lifecycle-aware.

The recommended architecture is to treat resume networking as a fresh initialization path:

1. close and clean up network state during suspend;
2. after resume, wait for network initialization;
3. initialize socket and security dependencies;
4. recreate HTTP/session/socket objects;
5. re-establish application-level connections.

Blocking network calls are dangerous around suspend because they can prevent timely quiescence. Prefer cancelable, nonblocking, or explicitly interruptible operations.

## 9. Users, input focus, pairing, and privileges

Lifecycle transitions affect identity and input state. After resume the title should revalidate:

- signed-in users;
- controller-to-user pairing;
- required privileges;
- input focus;
- device connectivity;
- save-provider or user-associated objects.

A user can sign out, a controller can be disconnected or reassigned, and privileges can change while the title is not running in the foreground. An emulator should represent user/session state as lifecycle-dependent rather than permanent process-global data.

## 10. Save and persistence interaction

The suspend window is short. It is not the correct place to begin a large uncompressed save operation. Titles are expected to design persistence so critical state is already organized and can be finished quickly, or to use platform save mechanisms correctly.

During suspension:

- in-flight asynchronous operations can fail with abort-style errors;
- providers may need to be reacquired after resume;
- partially written data must remain coherent;
- title scratch storage is not a safe substitute for durable state.

Quick Resume magnifies the importance of correct persistence because the process image may reappear after a long real-world interval.

## 11. Quick Resume

Quick Resume preserves a title image so it can be restored rapidly after switching away or powering down in supported scenarios. It is automatically available for appropriately built modern titles unless disabled or invalidated by platform constraints.

Important characteristics:

- the restored title sees the same lifecycle resume path rather than a magic continuation outside the normal state machine;
- console type, packaging form, and build consistency matter when testing save/restore;
- loose-file deployments are subject to consistency checks;
- changing the title build or incompatible deployment state can invalidate restore;
- title scratch storage can create post-restore hangs or incorrect behavior if treated as persistent;
- user, controller, privilege, network, audio, and graphics state still require revalidation.

From an emulator architecture perspective, Quick Resume is a serialized guest-machine snapshot plus policy metadata. It is not simply process hibernation of the host process. Save enough state to reconstruct:

- memory image and allocation metadata;
- thread states and synchronization ownership;
- loader/module state;
- object table state where objects survive;
- lifecycle-invalidated object markers where they do not;
- time-domain offsets;
- package/deployment identity;
- hardware generation and configuration identity.

Do not attempt to serialize live host handles directly. Serialize guest object semantics and recreate host resources during restore.

## 12. Termination and failure paths

Termination can occur because the user closes the title, the platform reclaims resources, suspend handling times out, or an unrecoverable error occurs. Termination is not required to run ordinary destructors or graceful process shutdown logic. An emulator should support abrupt teardown as a first-class path.

Important termination rules:

- do not depend on every thread reaching a clean exit;
- do not require guest DLL detach callbacks to run in all termination modes;
- release host resources from emulator-owned tracking, not solely from guest cooperative cleanup;
- preserve enough diagnostic state to explain whether termination was user-initiated, lifecycle-initiated, timeout-initiated, or crash-initiated.

## 13. HLE state-machine design

A useful implementation is a central lifecycle service with explicit transition events:

```text
Running -> Constrained -> Running
Running -> Suspending -> Suspended -> Resuming -> Running
Running|Constrained -> Suspending -> Terminating -> NotRunning
Suspending -> Terminating              ; timeout or fatal error
Any state -> Terminating               ; user/system termination
```

Each subsystem registers ordered handlers:

- render/graphics;
- audio;
- networking;
- input/user/session;
- asynchronous task runtime;
- save/persistence;
- crash/exception infrastructure.

Handlers should have a declared phase, such as `stop-producers`, `drain`, `invalidate`, `persist-critical`, or `final-freeze`. This is easier to validate than a single unordered callback list.

## 14. Validation checklist

A lifecycle-compatible implementation should be able to pass these tests:

1. Suspend while rendering continuously; no graphics call succeeds while the queue is suspended.
2. Suspend while network requests are active; requests abort or close, and resume waits for network initialization.
3. Suspend while audio streams are active; no large audio backlog or device use-after-invalid occurs.
4. Measure title time across suspend; it does not jump by real elapsed suspended time.
5. Measure wall time across suspend; it does reflect elapsed time.
6. Exceed the suspend budget in a test hook; the title is terminated rather than frozen indefinitely.
7. Restore a Quick Resume snapshot after changing only compatible state; user, input, network, audio, and frame state are revalidated.
8. Attempt to use stale frame tokens, audio endpoints, sockets, or save providers after resume; they fail cleanly.
