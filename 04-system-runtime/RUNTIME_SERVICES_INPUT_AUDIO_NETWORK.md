# Runtime services: initialization, input, audio, and networking

## 1. Gaming Runtime initialization model

The Gaming Runtime is a versioned service layer used by titles and middleware. It has two initialization levels:

1. the statically linked initialization shim in each binary that uses runtime features;
2. the shared runtime DLL or service implementation loaded by that shim.

Every binary that directly uses runtime features should initialize the runtime early and uninitialize late. This includes the main executable and middleware DLLs. Initialization performs version agreement checks for the interfaces that component compiled against. If two components in the same process are built against incompatible runtime versions, initialization can fail with a version-mismatch error.

Important initialization errors include:

| Error | HRESULT value | Meaning |
|---|---:|---|
| `E_GAMERUNTIME_NOT_INITIALIZED` | `0x89240100` | Runtime service used before initialization |
| `E_GAMERUNTIME_DLL_NOT_FOUND` | `0x89240101` | Runtime implementation library missing |
| `E_GAMERUNTIME_VERSION_MISMATCH` | `0x89240102` | Incompatible runtime interface versions |
| `E_GAMERUNTIME_SUSPENDED` | `0x89240104` | Runtime is in the suspended part of lifecycle |
| `E_GAMERUNTIME_UNINITIALIZE_ACTIVEOBJECTS` | `0x89240105` | Uninitialization reached zero references while objects remain active |
| `E_GAMERUNTIME_MULTIPLAYER_NOT_CONFIGURED` | `0x89240106` | Multiplayer configuration absent or invalid |
| `E_GAMERUNTIME_OPTIONS_MISMATCH` | `0x89240109` | Components supplied inconsistent initialization options |
| `E_GAMERUNTIME_OPTIONS_NOT_SUPPORTED` | `0x8924010A` | Options incompatible with package/runtime environment |
| `E_GAMERUNTIME_GAMECONFIG_BAD_FORMAT` | `0x8924010B` | Game configuration file malformed |
| `E_GAMERUNTIME_INVALID_HANDLE` | `0x8924010C` | Handle does not belong to the current valid runtime generation |

These values are useful for binary-level compatibility, but the symbolic distinction matters more than the numeric bit pattern during initial implementation. Missing intermediate values should not be invented; expose only codes that are part of the contract being implemented.

### Reference counting and options

The runtime implementation is reference-counted across components. The library-level initialization behavior is not simply recursive in the same way: repeated initialization can be ignored, but explicit options must agree. A component using default initialization can adopt existing options; a component using explicit options that conflict with existing initialization receives an options-mismatch failure.

The runtime can be initialized with a specific game configuration file. If fully uninitialized, it can later be reinitialized with different options. Packaged titles must use options compatible with package configuration.

Uninitialization decrements the implementation reference count. When it reaches zero, active runtime objects must already be closed. If objects remain active, uninitialization is terminal: the runtime does not safely unload, the error is remembered, future initialization fails, diagnostics are emitted, and leaked handles from the old generation become invalid. Attempts to use such handles return an invalid-handle error rather than operating on stale state.

### Emulator implications

Implement runtime initialization as a generationed object system:

```text
RuntimeGeneration {
    generation_id
    options
    game_config_identity
    component_reference_count
    active_object_registry
    lifecycle_state
    terminal_uninitialize_error
}
```

Every runtime handle should embed or map to a generation ID. This prevents cross-generation handle reuse and makes invalid-handle behavior deterministic.

## 2. Runtime initialization ordering

Correct ordering is broader than calling one function. A realistic startup order is:

1. initialize runtime services;
2. process game configuration;
3. initialize threading, memory, and object namespaces internally;
4. create graphics/device state as required;
5. wait for network initialization before network or security use;
6. create audio endpoints after device enumeration;
7. register lifecycle callbacks before entering normal gameplay;
8. initialize input and user/session state.

Shutdown should reverse the dependency order and close all runtime objects before final uninitialization. A compatibility implementation should log leaked active objects because they create terminal runtime behavior on hardware.

## 3. GameInput object model

The modern input API is input-stream-centric rather than device-centric. Raw device reports are wrapped in immutable reading objects. A reading can contain the original report plus one or more precomputed higher-level interpretations, such as keyboard, mouse, motion, arcade-stick, racing-wheel, or fixed-format gamepad state.

Readings also act as stream positions. They have timestamps and can be compared or used to traverse historical input depending on API capabilities. Common state kinds include:

```text
raw device report
controller
keyboard
mouse
touch
motion
arcade stick
flight stick
gamepad
racing wheel
UI navigation
system buttons in newer API generations
```

A fixed-format gamepad state contains button flags, trigger values, and normalized thumbstick axes. The fact that higher-level states are precomputed means accessors are cheap copy operations, not fresh device decoding.

### Device independence

A basic gamepad loop can ask for the latest gamepad reading without first enumerating devices. If no preferred device is set, the first active device can be adopted. If reading fails because that device disconnected, the title drops the device reference and returns to accepting input from any device.

This model matters for emulation: input focus and device identity are separate. Do not require a rigid controller-index-only model internally. Implement a stream of timestamped readings with typed interpretations and optional device filters.

## 4. Input callbacks and versioning

Input APIs are versioned interfaces. Newer versions place interfaces in explicit version namespaces and change device enumeration, callback registration, device-property access, focus behavior, and system-button reporting. Binary compatibility is intended across versions, but interfaces are not identical.

For an emulator, do not expose input as one unstable flat API. Use an internal input core plus versioned facade layers. The core should represent:

- devices;
- connection state;
- timestamped raw reports;
- interpreted readings;
- callbacks and registration tokens;
- focus/background-input policy;
- input synchronization state.

Facades then implement the exact version-specific contract. This also makes it easier to support titles built against different runtime generations in the same emulator.

## 5. Dynamic Latency Input

Dynamic Latency Input (DLI) is a console input synchronization system intended to reduce the delay between physical input and the game's input read. It observes the title's input-read cadence and adjusts controller reporting so fresh input arrives shortly before the game consumes it.

Important properties:

- DLI depends on capable controller firmware;
- it maintains internal confidence in its prediction;
- inconsistent input-read timing lowers confidence and causes it to disable itself;
- cadence is limited to about 125 Hz; attempts to sustain higher synchronization cadence can disable it;
- titles could provide explicit synchronization hints immediately before reading input;
- later input API generations removed some explicit DLI control APIs even though the underlying synchronization behavior remains on supported devices.

The central implementation lesson is cadence. Input latency is not only a device property; it is a pipeline property involving physical sampling, wireless transport, system queuing, guest read timing, simulation time, render latency, and presentation.

### Emulator implementation

At minimum, timestamp input events and preserve the guest-visible cadence. A more faithful implementation can maintain a synchronization predictor:

- observe guest reads;
- estimate period and phase;
- preferentially deliver the newest complete report just before predicted reads;
- disable prediction if timing is inconsistent or above the supported cadence;
- expose confidence and disabling in diagnostics.

Do not simply forward host input events whenever they arrive if doing so creates unrealistic jitter relative to the guest simulation loop. At the same time, do not quantize all input to frame boundaries; the console design exists specifically to avoid unnecessary frame-granularity delay.

## 6. Input focus and lifecycle

Input depends on foreground state. When constrained or otherwise unfocused, normal input is not delivered as it is to a running foreground title. After resume, user-to-controller pairing, device connectivity, and focus must be revalidated.

Device disconnection is ordinary behavior, not exceptional corruption. A reading or device API can fail because the device vanished. Input objects should have explicit connection state and generation IDs so stale references fail cleanly.

## 7. Audio hardware architecture

Xbox Series X|S includes audio hardware acceleration centered on an audio processing unit. The generation moved away from Xbox One-era XMA hardware decode toward hardware-accelerated Opus decoding and high-quality sample-rate conversion.

Key pieces:

- **Opus hardware decoding** through the XAPU API;
- **High-Quality Sample Rate Converter (HSRC)** integrated with decode/convert paths;
- **SHAPE** remains present for backward compatibility but is the older software/system audio pipeline rather than the preferred new hardware decode path;
- **XDSP** refers to additional audio digital-signal-processing functionality.

Opus is attractive because it is low-latency, royalty-free, and efficient for speech and general audio. It is computationally expensive when many streams are decoded purely on the CPU, which is why hardware offload matters. The hardware architecture also removes a memory hop between decoder output and sample-rate conversion compared with the previous generation.

## 8. XAPU semantics

XAPU clients are created and then receive command buffers for decode, decode-and-convert, or convert-only operation. Important behavior includes:

- client creation and destruction are expensive;
- clients should be created during audio-engine activation and retained;
- fewer clients with more streams generally perform better than many clients with few streams;
- completion signaling operates on approximately a 3 ms timer and can aggregate completed commands;
- callers that cannot tolerate the 3 ms mechanism must poll responses or yield and re-check;
- memory pointers passed to hardware should be 16-byte aligned;
- output frame counts up to 1024 are supported in conversion modes;
- larger conversion output frames are more efficient;
- outstanding command responses must be collected before disconnecting;
- disconnecting while hardware can still write into freed memory is dangerous;
- fatal device errors require clients to be disconnected before recovery.

Supported compressed stream constraints include mono or stereo Opus at 48 kHz. SILK and hybrid modes use 10 ms or 20 ms packets; CELT additionally supports 2.5 ms and 5 ms packets in the platform generations that added them. Variable-bit-rate encoding is supported; constant-bit-rate encoding is not supported because of the packet structure it introduces.

HSRC has a frequency-dependent group delay of roughly five frames below 10 kHz. Titles or middleware must account for this delay when performing sample-accurate presentation.

For looping or seeking, reset behavior and pre-roll packets affect transient artifacts. Residual decoded data and first-frame indexing have precise semantics; naive implementations often produce off-by-residual-frame errors.

## 9. Audio lifecycle behavior

On suspend, titles must stop submitting XAPU commands. Already submitted commands can complete normally and land in response queues. This is different from continuing to feed hardware until forced shutdown.

Across resume, device interface objects and streams are invalidated. Titles re-enumerate endpoint devices and recreate streams. Some newer platform revisions reduced the need to re-establish hardware-offload connections after certain Quick Resume flows, but conservative revalidation remains the correct compatibility baseline.

An emulator should maintain explicit generations for audio endpoints, streams, and hardware-offload clients. Suspend increments the generation or marks objects lifecycle-invalid. Stale objects must fail predictably rather than writing into reinitialized host audio resources.

## 10. SHAPE frame cadence

The older/system audio pipeline uses a short processing frame, commonly described as about 2.667 ms. This number matters for latency calculations and for why audio threads are time-sensitive. Even if the emulator initially mixes audio on the host at a different quantum, expose the guest-visible cadence and timestamp behavior consistently.

## 11. Networking initialization

Networking is not necessarily ready when a title starts. Calling sockets, security, HTTP, cryptography, or IP-helper APIs too early can produce arbitrary failures, uninitialized values, packet loss, instability, or crashes. Titles must query or subscribe to a connectivity hint and wait until its network-initialized field is true.

The correct startup sequence is:

1. query or register for connectivity-hint changes;
2. wait for `networkInitialized`;
3. initialize Winsock or equivalent socket layer;
4. initialize certificate/security state;
5. create HTTP/session/network middleware;
6. begin requests.

Network initialization usually takes a few seconds on retail hardware after launch or resume, although development environments can make it appear almost instantaneous. This difference hides race conditions during development, so the platform provides a configurable artificial delay for testing.

## 12. Networking suspend/resume behavior

Suspension resets network initialization to false. Nearly all network handles and objects must be cleaned up during suspend. On resume the title repeats the initialization path from scratch.

Socket-specific expectations include:

- close socket handles during suspend;
- call the socket-layer cleanup operation;
- after resume wait for network initialization;
- restart the socket layer and recreate sockets.

Blocking socket calls can interfere with the one-second lifecycle budget. Use cancellation, nonblocking operations, or controlled worker shutdown. Network middleware that is not lifecycle-aware must be wrapped so it is destroyed before suspend and recreated after resume.

## 13. Preferred UDP port and QoS

The platform can provide a preferred local UDP multiplayer port. Using it improves compatibility with firewall behavior, NAT traversal support, diagnostic flows, quality-of-service identification, and consumer-router behavior. It is especially relevant to peer-to-peer traffic, but client/server titles also benefit. It is not a complete NAT traversal or security solution; titles still need their own discovery, NAT punching, encryption, and protocol design.

An emulator can expose a configurable preferred port. It must remain stable enough for the guest networking model while avoiding collisions on the host.

## 14. Network memory constraints

The platform allocates limited kernel memory for networking. Socket and HTTP traffic consume kernel pools for packet buffering and control state. Historically only approximately 16 MB is available for combined socket/HTTP usage before instability risk rises. This is one reason kernel-object and network accounting belong in the memory model.

Receive and transmit buffering are not free merely because host memory is large. Model socket buffer queues, outstanding requests, and object counts if compatibility under stress is a goal.

## 15. Security APIs

Socket payloads are not automatically secure. Titles use standard cryptographic primitives or libraries to implement DTLS/TLS-like protection. Because these APIs also depend on initialized platform services, networking initialization ordering applies to certificate and cryptography setup as well.

An emulator need not reproduce platform certificate infrastructure initially, but it must preserve ordering and failure behavior: security state cannot be assumed valid before network initialization, and it does not transparently survive suspension.

## 16. Integration guidance for HLE

Implement four independent but lifecycle-connected services.

### Input core

- timestamped reading stream;
- device generations and connection state;
- fixed-format interpretations;
- focus policy;
- optional DLI predictor.

### Audio core

- endpoint generation;
- stream state;
- mixing quantum;
- hardware-offload client abstraction;
- command queue, completion queue, alignment validation, and lifecycle invalidation.

### Network core

- initialization state machine;
- connectivity-hint callbacks;
- socket/HTTP object table;
- abort-on-suspend semantics;
- buffer and kernel-memory accounting.

### Runtime core

- generationed initialization;
- options and game-config identity;
- active-object tracking;
- handle validation;
- suspended/uninitialized/terminal error states.

All four must subscribe to the central lifecycle service. Bugs in this interaction are more compatibility-significant than small differences in individual API return values.
