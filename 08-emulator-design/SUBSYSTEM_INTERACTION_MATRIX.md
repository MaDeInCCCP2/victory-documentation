# Subsystem Interaction Matrix

This document maps dependencies and data flow across emulator subsystems. Use it for blast-radius analysis: a change in one row often invalidates assumptions in every column marked as a dependency or consumer.

Legend:

- **owns** — canonical writer/authority;
- **produces** — creates data/work consumed downstream;
- **consumes** — reads or depends on upstream state;
- **orders** — imposes ordering/fence/lifetime constraints;
- **observes** — needs metrics/logs/events but is not semantically authoritative.

## 1. Core interaction matrix

| Subsystem | Depends on | Produces / owns | Consumed by | Ordering hazards |
|---|---|---|---|---|
| Loader/import resolution | file system, patch registry, memory allocator | mapped PE images, IAT bindings, TLS metadata, provenance | HLE, title threads, debugger, validator | late patches after code execution; nondeterministic import fallback; unresolved exports silently succeeding |
| XMem/physical pages | OS virtual memory, section/page allocator, low-memory policy | physical page IDs, mappings, protections, write watches, page residency | GPU memory, textures, descriptors, RT, DirectStorage, shaders, debugger | remap while GPU work in flight; aliased writes missed; low-memory placement violations |
| HLE system runtime | loader, memory, lifecycle state, host OS services | objects, errors, threads, async completion, device namespaces | all title-visible API users | object lifetime vs native threads; wrong HRESULT; lifecycle transitions not propagated |
| D3D12X ABI layer | memory, HLE object model | console COM objects/vtables/return behavior | command translation, titles, debugger | ABI layout drift; inlined fast paths bypassing out-of-line translation; wrong refcount ownership |
| Command-list translation | D3D12X ABI, resource database, descriptors, shader metadata | host command lists, semantic operation stream, pass/draw/dispatch IDs | submission engine, texture manager, RT manager, replay/debugger | eager translation using stale resource state; indirect arguments unresolved; unsupported operations dropped |
| Descriptor virtualization | memory write watches, resource lifetime DB, host heap capacity | canonical slot state, host heap mirrors, dynamic tables, null/clamped slots | shader binding, command translation, submission engine | raw CPU writes not seen before submission; dynamic table exhaustion; host slot reuse before fence retirement |
| Shader translation | shader containers, host feature probe, descriptor model, memory indexing model | host DXIL, binding metadata, wave classification, cache keys | pipeline creation, command translation, debugger | cache key misses environment; approximate wave policy hidden; shader translation at first-use stalls |
| Texture/layout manager | XMem, write watches, layout calculator, compression model, host resource cache | staging data, host textures, upload copies, readback state | descriptors, command translation, submission, residency | plane loss; whole-texture refresh; upload after use; tiled-format mismatch; GPU write copy-back missing |
| Submission engine | command translation, fences, memory visibility, residency, host queue | ordered submissions, completion epochs, copy-back/settlement work | presentation, fences, memory, descriptor retirement, storage interactions | reordering visible writes; synchronous waits destroying overlap; late submission settling after fence read |
| Fence manager | submission engine, memory visibility, event/wait system | title-visible fence values, event completions, GPUVAs | title threads, queues, resource lifetimes, DirectStorage-like patterns | fence value visible before memory; lost wakeups; stale fence memory address |
| Presentation/frame scheduling | submission, fences, final-image resolver, host swapchain, Streamline | frame events, presented images, frame statistics | title pacing, performance measurements, DLSS FG | frame events out of order; FG changing latency semantics; present forcing incorrect flush behavior |
| DirectStorage | file system, XMem physical pages, worker pool, compression codecs | completed output buffers/pages, in-order status entries/fences | title streaming, texture/page mapping, memory visibility | completion signaled before destination visible; parallel workers overwrite pages; compressed-input failure ordering wrong |
| Input HLE | host XInput/keyboard/mouse, device enumeration, lifecycle | readings, timestamps, device callbacks | title input threads, automation/tests | timestamp discontinuity; fallback pad double input; disconnect lifetime race |
| Audio HLE | host WASAPI/middleware, memory/APU heap, worker threads | mixed/decoded audio, command acknowledgements | title audio/middleware, lifecycle | acknowledging commands before real work; silent unimplemented units mistaken for correct output |
| RT/BVH manager | memory visibility, shader semantics, descriptor/resource lifetime, scratch allocation | validated/rebuilt acceleration structures, traversal support state | shader execution, memory reconstruction, debugger | stale/dead BVH; overlapping scratch; invalid SBT jumps; missing pages returning zeros |
| Residency/eviction | DXGI telemetry, host heaps/resources, texture/upload dependencies | admission/eviction decisions, budget accounting | texture manager, memory, submission | evicting in-flight resources; using PC-only budget concepts as if exact Xbox semantics |
| DLSS/Streamline | correct color/depth/MV/exposure inputs, presentation, host API proxies | upscaled/generated frames, latency markers | presentation, performance measurements | masking base renderer bugs; wrong camera/jitter/MV scale; unsupported MFG treated as native feature |
| Debug/replay/validation | stable IDs from every subsystem | traces, dumps, deterministic replay, invariant violations | developers, CI, triage | observation changes timing; logs missing correlation IDs; dirty binary provenance unknown |

## 2. Critical data-flow chains

### 2.1 Texture sampled by a shader

```text
title writes texture memory
  -> XMem write-watch/hash/page journal
  -> texture dirty extent calculation
  -> layout/detile/decompression conversion
  -> staging allocation
  -> host copy command in correct command stream
  -> descriptor slot references correct host texture generation
  -> shader descriptor index resolves to occupied host slot
  -> submission fence orders upload before sample
```

Failure points:

- descriptor use is indirect/computed and never discovered;
- write happens through alias/physical-page mapping not watched;
- only plane 0 is refreshed while shader samples depth/stencil or auxiliary plane;
- upload is recorded after the sampling draw in the host list;
- host texture was evicted/reused without fence retirement;
- compression/fast-clear metadata semantics were not modeled.

### 2.2 CPU descriptor write used by a draw

```text
title writes descriptor bytes in its heap
  -> write-watch or hook observes bytes
  -> descriptor decoder validates kind/resource/address/layout
  -> canonical slot generation increments
  -> host descriptor mirror updates or remap table points to physical slot
  -> resource reference/lifetime is retained until dependent submissions retire
  -> command list bind uses correct heap/base/index encoding
  -> shader translation's indexing assumptions match heap layout
```

Failure points:

- AVX2 vector stores bypass naive write watchers;
- host heap cap forces null clamping or slot remapping;
- dynamic constant-buffer tables exhaust temporary slots;
- resource destruction is not fence-protected;
- descriptor bytes are copied raw but semantic dependencies are not updated.

### 2.3 Fence-protected resource destruction

```text
title submits GPU work using resource
  -> queue/fence epoch assigned
  -> title later observes fence value in memory
  -> title releases/destroys/reuses resource memory
  -> emulator must not release host backing before all host translations retire
  -> memory allocator may recycle physical pages only after visibility/fence constraints pass
```

Failure points:

- host resource retired later than console fence suggests because of emulation copies;
- synchronous simple submission path hides lifetime bugs that appear under asynchronous submission;
- copy-back/readback still pending when memory is reused;
- descriptor mirrors retain stale references or drop them too early.

### 2.4 Indirect dispatch/draw

```text
title builds indirect arguments in GPU-visible memory
  -> indirect buffer resource/flags validated
  -> memory visibility ensures latest argument bytes are on GPU
  -> command signature translated/validated
  -> host ExecuteIndirect or emulation path executes
  -> stride/count/offset semantics preserved
  -> argument memory remains valid through completion
```

Failure points:

- unsupported signature silently dropped;
- Xbox indirect-buffer flag semantics differ from PC;
- CPU-written arguments not uploaded;
- stride or alignment conversion wrong;
- generated draw IDs/debug correlation lost.

### 2.5 RT ray traversal through title memory

```text
BVH/scratch/instance/SBT data constructed or streamed into title memory
  -> physical pages mapped and validated
  -> shader-visible memory directory/copy updated
  -> builder/readback copies bounded to allowed destinations
  -> traversal shader uses exact wave/memory semantics
  -> faulting/missing pages are logged and repaired before use, not after
  -> fence ordering protects structure reuse/destruction
```

Failure points:

- fault-mediated reconstruction sees page one frame late;
- read miss returns zero and creates dead BVH;
- scratch regions overlap or are reused early;
- invalid SBT causes wild jumps;
- wave64 traversal reductions/permutation semantics approximated;
- RT pipelines deliberately skipped and absence mistaken for correct empty output.

### 2.6 DirectStorage texture/page streaming

```text
title enqueues batch and submits queue
  -> source file/memory opened through virtual file system
  -> worker scheduling by queue priority/weight
  -> decompression/copy into destination address or physical pages
  -> memory visibility journal records written pages
  -> texture/page consumers invalidated before use
  -> status entry written only after prior queue requests finish
  -> fence/status visibility ordered after destination writes
```

Failure points:

- status completion out of order;
- destination writes bypass XMem dirty tracking;
- decompression failure ordering wrong;
- small requests incorrectly expected to reach hardware-class throughput;
- worker memory pressure competes with GPU upload memory.

## 3. Ownership boundaries

| State | Canonical owner | Must not be owned by |
|---|---|---|
| physical page identity/free state | XMem physical-page authority | texture manager, descriptors, RT scratch allocator |
| title virtual mapping/protection | XMem virtual-memory layer | host resource cache |
| host descriptor placement | descriptor virtualization | shader translator |
| shader semantic classification | shader translation analysis | pipeline cache filename or ad-hoc env checks |
| host submission order | submission engine | individual command-list translators |
| fence value visibility | fence manager + submission engine | presentation or memory copy-back alone |
| texture content generation | texture/layout manager | descriptor mirroring |
| RT structure validity | RT/BVH manager | shader memory fault handler alone |
| DirectStorage completion order | DirectStorage queue object | worker pool |
| lifecycle state | system runtime/lifecycle bus | individual HLE modules |

## 4. Cross-cutting instrumentation contracts

Every subsystem should emit events using shared identifiers:

```text
frame_id, submission_id, list_id, pass_id, draw_or_dispatch_id,
pipeline_id, shader_id, descriptor_heap_id, descriptor_slot,
physical_page_id, virtual_range, resource_id, texture_id,
rt_structure_id, storage_queue_id, request_id, present_id
```

Minimum event streams:

1. memory operation events;
2. write-watch/hash/dirty events;
3. descriptor write/mirror/remap events;
4. shader translation/cache events;
5. pipeline creation events;
6. command record/submit/complete events;
7. texture conversion/upload/readback events;
8. fence signal/wait/value-visible events;
9. RT build/validate/fault/repair events;
10. storage submit/work/complete/status events;
11. present/frame-event events;
12. lifecycle transitions.

Without this shared correlation, intermittent corruption and hangs cannot be attributed to a causal chain.

## 5. Design rules for changing a subsystem

1. **Memory changes require consumer audit.** Any change to mapping, protection, write watch, aliasing, or lazy materialization affects descriptors, textures, RT, DirectStorage, fences, and shader memory.
2. **Descriptor changes require shader ABI audit.** Heap order, null slots, remap tables, strides, and dynamic slots are part of emitted shader assumptions.
3. **Shader translation changes require cache invalidation.** Environment flags and host features that alter translation must be cache-key inputs.
4. **Submission changes require fence and lifetime audit.** Moving work earlier/later changes when memory writes, descriptor retirement, texture upload, copy-back, and present become visible.
5. **Texture changes require memory and residency audit.** Uploads consume RAM/VRAM and may be evicted or re-uploaded while still referenced by command lists.
6. **RT changes require worst-case validation.** Invalid input must not cause host hangs, device removal, or unbounded writes.
7. **DLSS changes require base-render controls.** Every visual/performance comparison needs DLSS-off and FG-off baselines.
8. **Performance toggles need semantic labels.** Exact, approximate, diagnostic, and unsupported behavior must be separable in logs and tests.

## 6. Highest-coupling subsystems

Ranked by blast radius in the current architecture:

1. **XMem/memory visibility** — touches almost everything.
2. **Submission/fence ordering** — determines whether other subsystems' correct data is visible at the right time.
3. **Descriptor virtualization + shader binding** — deeply coupled through heap layout and indexing.
4. **Shader wave/control-flow translation** — affects compute correctness, RT, barriers, hangs, and performance.
5. **Texture memory conversion** — high data volume, correctness and memory-pressure coupling.
6. **RT memory reconstruction** — combines memory, shaders, validation, scratch lifetime, and host stability.
7. **DirectStorage** — memory/page invalidation and completion ordering.
8. **Presentation/DLSS** — user-visible timing, but should be downstream of correct rendering.

A patch touching any of the first four should automatically trigger invariant tests in `CORRECTNESS_INVARIANTS.md` and performance controls in `PERFORMANCE_MODEL.md`.
