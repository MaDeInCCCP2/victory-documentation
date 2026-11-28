# Implementation Checklist

This checklist is staged so each milestone has testable exit criteria. Do not advance by using approximate features to hide missing correctness work.

## Stage 0 — Evidence, provenance, and safety

- [ ] Create a local evidence index with exact file paths, versions, hashes, and access restrictions.
- [ ] Record source licensing/confidentiality constraints; prohibit copying proprietary code or long text.
- [ ] Define build provenance format: source commit, dirty-diff hash, binary hash, feature flags, environment schema.
- [ ] Establish sandboxing policy for running native title code.
- [ ] Implement crash/log collection before any title execution.
- [ ] Create golden microtest harness independent of game content.

Exit criteria: every experiment can be reproduced and every claim can be traced to local evidence.

## Stage 1 — Host preflight and instrumentation

- [ ] Probe CPU: x86-64, AVX2, core count, topology.
- [ ] Probe D3D12: feature level, shader model, wave lanes, binding tier, descriptor limits, atomics, mesh, RT, enhanced barriers.
- [ ] Probe DXGI memory budgets and adapter identity/driver.
- [ ] Implement optional WARP/software adapter diagnostics.
- [ ] Implement stable frame/submission/list/draw/dispatch/resource IDs.
- [ ] Implement structured logs and machine-readable counters.
- [ ] Implement TDR/device-lost detection and dump capture.

Exit criteria: host capabilities are reported exactly; all later subsystem decisions consume the probe.

## Stage 2 — PE loader and native runtime bootstrap

- [ ] Parse PE32+ headers, sections, imports/exports, relocations, exceptions, TLS.
- [ ] Allocate and map title image memory at required/preferred addresses where possible.
- [ ] Implement import-resolution policy table with HLE/host/title/stub/fail actions.
- [ ] Log unresolved imports and stub invocations.
- [ ] Implement TLS callbacks and thread bootstrap.
- [ ] Implement title DLL loading order and path isolation.
- [ ] Implement patch registry with provenance and enable/disable controls.
- [ ] Implement exception/crash boundary.

Exit criteria: a test PE can start threads, call controlled imports, use TLS, and terminate cleanly with no silent missing imports.

## Stage 3 — XMem and unified-memory foundation

- [ ] Implement physical-page allocation/free IDs independent of virtual mappings.
- [ ] Implement map/unmap/remap/scatter operations.
- [ ] Implement console page-size classes and low-memory constraints.
- [ ] Implement write watches and/or page dirty detection.
- [ ] Implement memory event journal.
- [ ] Implement alias-aware invalidation API for consumers.
- [ ] Implement fence-aware retirement of physical pages.
- [ ] Implement diagnostics for leaking, double-free, invalid mapping, and unmapped access.

Exit criteria: pass page alias/remap/scatter/write-watch/fence-retirement microtests.

## Stage 4 — Core HLE runtime

- [ ] Implement module/export registration with ABI versioning.
- [ ] Implement XGamerRuntime-style object/refcount/error conventions.
- [ ] Implement threads, synchronization, timers, affinity/priority mapping.
- [ ] Implement virtual file-system/device namespace.
- [ ] Implement lifecycle state machine and global lifecycle bus.
- [ ] Implement basic input facade using host devices.
- [ ] Implement basic audio output/middleware passthrough.
- [ ] Implement explicit not-implemented error policy.

Exit criteria: HLE object lifetime/error/lifecycle tests pass; no accidental host filesystem escape.

## Stage 5 — D3D12X ABI surface

- [ ] Implement console device object/vtable/refcount layout.
- [ ] Implement command queue/list allocator/object lifetimes.
- [ ] Implement resource creation/placement/alignment/flags semantics.
- [ ] Implement descriptor heap objects and CPU-visible descriptor write tracking.
- [ ] Implement pipeline-state creation ABI and shader-container acceptance.
- [ ] Implement fence objects, values, events, and GPUVA exposure.
- [ ] Implement frame scheduling/presentation entry points.
- [ ] Implement validation diagnostics beyond host D3D12 validation.

Exit criteria: ABI tests verify layout/refcount/error behavior; simple host triangle can be recorded/submitted/presented through console API path.

## Stage 6 — Basic command translation and submission

- [ ] Translate resource barriers/state transitions conservatively.
- [ ] Translate clear/copy/draw/dispatch basics.
- [ ] Implement command-list close/reset semantics.
- [ ] Implement queue ordered submission and fence completion.
- [ ] Implement host command allocation/retirement.
- [ ] Implement synchronous correctness mode first.
- [ ] Add pipelined/asynchronous mode only after fences/lifetimes pass tests.
- [ ] Implement command operation counters and unsupported-operation reporting.

Exit criteria: pass fence ordering, copy overlap, resource lifetime, submission order, and present boundary tests.

## Stage 7 — Shader container parser and simple translation

- [ ] Parse DXBC container parts and Xbox metadata.
- [ ] Extract/decompress hardware-stage microcode.
- [ ] Build GFX10 disassembler/decoder.
- [ ] Build IR and control-flow structurization.
- [ ] Emit simple DXIL for wave-independent compute/vertex/pixel shaders.
- [ ] Implement shader cache with complete keys.
- [ ] Implement validation and translation error reporting.
- [ ] Implement root constants/descriptors/sampler binding contract.

Exit criteria: golden shader microkernels produce bitwise/near-exact expected outputs on host.

## Stage 8 — Descriptor virtualization

- [ ] Decode console view/sampler descriptor formats.
- [ ] Maintain canonical slot database and generation counters.
- [ ] Mirror/remap host descriptor heaps.
- [ ] Implement null/out-of-range slot behavior.
- [ ] Implement dynamic per-draw table allocator with fence retirement.
- [ ] Implement computed-index/bindless indexing contract.
- [ ] Implement write-watch/hook coverage for raw descriptor writes.
- [ ] Implement resource retention through host dependencies.

Exit criteria: descriptor write-to-use, overwrite, vector-store, computed-index, exhaustion, and lifetime tests pass.

## Stage 9 — Advanced shader semantics

- [ ] Implement wave32 exact translation where semantics permit.
- [ ] Classify wave64 shaders: exact, paired/emulated, approximate, unsupported.
- [ ] Implement ballot/permute/reduction/shared-memory semantics.
- [ ] Implement safe group-barrier transformations.
- [ ] Implement immediate/static samplers and comparison behavior.
- [ ] Implement vertex-fetch reconstruction.
- [ ] Implement mesh shader and rectangle-list paths.
- [ ] Implement numeric/NaN/atomic policies.
- [ ] Expose per-shader exactness in logs/UI/cache metadata.

Exit criteria: wave/control-flow/numeric conformance suite passes; no hidden approximate mode in correctness builds.

## Stage 10 — Texture layout and upload pipeline

- [ ] Implement exact tiled layout/mip-tail/array/block-format math.
- [ ] Implement CPU SIMD detile/tile conversions.
- [ ] Implement optional GPU detile conversion.
- [ ] Implement write-watch/hash dirty tracking.
- [ ] Implement subresource/page dirty extents.
- [ ] Implement host texture cache and staging pool.
- [ ] Implement all required planes, including depth/stencil where used.
- [ ] Implement clear/compression semantic model.
- [ ] Implement readback/copy-back paths.

Exit criteria: golden texture layout suite passes; streamed/dynamic textures update without whole-frame flicker; plane coverage explicit.

## Stage 11 — Presentation and frame scheduling

- [ ] Implement internal frame resolver/compositor.
- [ ] Implement host DXGI present backend.
- [ ] Implement frame interval/event/statistics semantics.
- [ ] Implement deterministic frame IDs and timestamps.
- [ ] Validate interaction with fences and submission flush.
- [ ] Implement capture/compare path for visual regression.

Exit criteria: frame-event ordering tests pass; presentation does not reorder memory/fence visibility.

## Stage 12 — DirectStorage

- [ ] Implement factory/file/queue/status-array objects.
- [ ] Implement batching and submit-time start semantics.
- [ ] Implement weighted worker scheduling.
- [ ] Implement memory/file sources and address/physical-page destinations.
- [ ] Implement zlib/deflate/BCPack decode paths.
- [ ] Implement in-order completion and first-failure semantics.
- [ ] Integrate destination invalidation with memory/texture systems.
- [ ] Implement cancellation/error/pathological small-request behavior.

Exit criteria: DirectStorage ordering/error/decompression/destination-visibility suite passes.

## Stage 13 — Input and audio completeness

- [ ] Implement deterministic device enumeration/IDs/hotplug callbacks.
- [ ] Implement reading history/timestamps/error codes.
- [ ] Implement keyboard/mouse fallback policy without double input.
- [ ] Implement XMA decode where required.
- [ ] Implement APU heap/context/command queue semantics.
- [ ] Implement or explicitly scope SHAPE DSP units.
- [ ] Validate lifecycle interaction for input/audio.

Exit criteria: input event ordering/history tests pass; audio command acknowledgements match real work completion; unimplemented audio is explicit.

## Stage 14 — Ray tracing

- [ ] Inventory XDXR/DXR differences relevant to target titles.
- [ ] Implement BVH/scratch/SBT validation.
- [ ] Implement host acceleration-structure build/convert path or exact software traversal policy.
- [ ] Implement memory residency/preload policy for structures.
- [ ] Integrate wave classification for traversal shaders.
- [ ] Implement missing-page/fault behavior with correctness-fault reporting.
- [ ] Implement negative tests for dead BVH, overlapping scratch, invalid SBT, wrong-format data.

Exit criteria: invalid input cannot hang/device-remove host; supported scenes produce correct traversal visibility; approximations labeled.

## Stage 15 — Residency, performance, and memory pressure

- [ ] Implement host RAM/VRAM accounting buckets.
- [ ] Implement conservative eviction/admission control.
- [ ] Implement texture/upload/staging reuse.
- [ ] Implement shader warm-cache tooling.
- [ ] Implement asynchronous workers with bounded queues.
- [ ] Implement performance dashboards and benchmark automation.
- [ ] Validate no eviction of in-flight dependencies.

Exit criteria: stable memory ceiling; benchmark suite reproducible; optimizations do not weaken correctness invariants.

## Stage 16 — DLSS/Streamline optional layer

- [ ] Validate local Streamline/NGX binaries/signatures/licensing.
- [ ] Implement manual interface upgrade/proxy path; avoid global hooks.
- [ ] Integrate DLSS SR inputs/outputs only after base rendering is correct.
- [ ] Integrate Reflex/PCL markers if needed.
- [ ] Integrate FG as downstream optional present feature.
- [ ] Record runtime feature support; never rely on unverified unlockers.
- [ ] Add DLSS-off/FG-off visual/performance controls.

Exit criteria: base renderer remains correct with all NVIDIA features off; optional features are measurable and reversible.

## Stage 17 — Compatibility hardening and regression matrix

- [ ] Build per-title compatibility database, not hard-coded hidden hacks.
- [ ] Record application patches separately from core emulation.
- [ ] Automate visual, performance, correctness, and crash regression tests.
- [ ] Track known-good drivers and host configurations.
- [ ] Define severity levels for visual corruption, hangs, crashes, security issues.
- [ ] Maintain public/internal caveat list for unsupported behavior.

Exit criteria: every supported title/configuration has reproducible evidence and explicit limitations.

## Definition of done for any milestone

A milestone is complete only when:

1. implementation exists;
2. microtests pass in correctness mode;
3. relevant invariants are documented/test-covered;
4. performance counters exist;
5. unsupported cases fail observably;
6. evidence paths and source references are updated;
7. no proprietary code/text was copied into implementation.
