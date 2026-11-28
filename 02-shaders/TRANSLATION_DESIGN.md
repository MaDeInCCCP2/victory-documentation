# Shader Translation Architecture for an Xbox Series X|S Emulator

## 1. Design goal

The translator must convert final guest GPU shader machine code into host-executable shader code while preserving execution semantics, pipeline ABI, memory behavior, wave behavior, and debuggability. It is not sufficient to translate arithmetic instructions. Real correctness depends on control flow, lane masks, descriptors, pipeline-state patching, memory ordering, and stage interfaces.

A useful guiding rule is:

> Translate the resolved hardware-stage shader variant, not the HLSL, not merely the embedded DXIL, and not the first code blob found in the container.

## 2. Input acquisition

The translator input should be a structured object containing:

- hardware-stage name/type;
- exact machine-code bytes;
- compression/extraction provenance;
- wave width;
- register/LDS/scratch statistics if known;
- shader hash and independently computed digest;
- root signature actually used;
- input/output signatures and reflection;
- pipeline-state fields affecting stage coupling or code patching;
- compiler version/debug identity if known;
- render target, vertex input, tessellation, geometry, stream-output, or compute launch context as appropriate;
- any serialized pipeline-state metadata available at runtime.

The input object should be immutable once translation begins. Any patch or variant resolution creates a new object or explicit overlay.

## 3. Recommended pipeline

```text
guest shader container / serialized pipeline state
   |
   v
container and hardware-object extraction
   |
   v
pipeline/ABI resolution and patch application
   |
   v
ISA decode
   |
   v
low-level machine IR
   |
   v
control-flow recovery + SSA/dataflow analysis
   |
   v
semantic canonicalization IR
   |
   v
host-oriented lowering
   |
   v
host IR/code generation
   |
   v
host driver compilation
   |
   v
persistent variant cache
```

Do not skip directly from bytes to host text. A durable IR is what makes validation, debugging, optimization, and multiple host backends feasible.

## 4. Stage and pipeline resolution

Before decoding, resolve the execution environment:

- Which physical hardware stage is this?
- Is it standalone or part of a combined/derived stage?
- Which shader-stage outputs are consumed?
- Are unused parameter exports deleted?
- Which input packing or signature packing mode was active?
- Is a fetch/vertex-input prologue external or embedded?
- Does the root signature use a memory-based parameter ABI?
- Are resources in registers, descriptor tables, or memory-based parameter blocks?
- Does fixed-function state affect texture format interpretation or export behavior?

If exact proprietary patching is unknown, implement the semantic effect. For example, if a parameter export is unused and deleted, the translator can eliminate the corresponding output after interface matching rather than reproducing byte patching.

## 5. ISA decoder

The decoder should produce a typed instruction stream with:

- opcode family and precise operation;
- operand register class, width, index, and lane behavior;
- literal/constant operands;
- input/output modifiers;
- cache-control flags;
- memory descriptor operands;
- wait-counter effects;
- branch targets and execution-mask effects;
- export type and channel masks;
- instruction length and original byte offset.

It should reject malformed encodings rather than guess. Every decoded instruction should retain its byte offset for diagnostics and source-level correlation.

Use a versioned ISA definition table. Do not assume that one RDNA2 encoding revision covers every console compiler generation.

## 6. Intermediate representation strategy

A two-level IR is recommended.

### 6.1 Low-level machine IR

This close-to-hardware IR represents:

- scalar versus vector registers;
- lane masks and condition masks;
- memory operations with explicit dependency tokens;
- waits and ordering constraints;
- exports;
- cross-lane operations;
- special registers;
- raw control flow and branch targets.

This IR is ideal for exact semantics and debugging.

### 6.2 Semantic canonical IR

After analysis, lift the program into a cleaner SSA-like form:

- structured control flow where recoverable;
- explicit values rather than physical register numbers;
- explicit lane-uniform versus lane-varying types;
- memory operations annotated with address space, coherence, alignment, and bounds semantics;
- explicit wave width and lane-count operations;
- explicit derivative/quad operations;
- explicit stage input/output interface.

This IR is suitable for host lowering.

Avoid choosing an IR that cannot represent nonuniform control flow, subgroup width mismatch, precise memory ordering, or multiple side-effect classes. A purely arithmetic SSA IR is insufficient.

## 7. Control-flow recovery

Control flow recovery should classify branches as:

- uniform scalar branches;
- lane-varying branches;
- loops with uniform or lane-varying exits;
- compiler-generated reconvergence scaffolding;
- unreachable or dead paths;
- long jumps created by complex predication.

For direct host structured-shader generation, recover canonical `if`, loop, break, continue, and switch forms. If structuring fails, fall back to a mask-based interpreter-style dispatch loop for that shader rather than emitting incorrect control flow.

A validator should prove that:

- every lane eventually reaches a valid exit or well-defined loop state;
- side effects occur under the correct active mask;
- cross-lane operations are performed with the required lane participation;
- barriers are uniform at the threadgroup level as required by the guest model.

## 8. Lane and wave lowering

Represent wave width explicitly in the IR. Do not hard-code 32.

For wave32 guest code on a 32-lane host subgroup-capable backend, many operations can map directly. For wave64, use one of the strategies in `WAVE32_WAVE64.md`, normally exact paired-lane or two-half lowering unless expensive proof permits splitting.

Wave operations should lower through explicit intrinsic nodes rather than being expanded too early. This preserves optimization choices for different host backends:

- direct subgroup operation;
- subgroup plus combine step;
- shared-memory emulation;
- serialized two-half emulation.

The IR must distinguish active lanes, helper lanes, output lanes, and lanes participating only because of whole-quad semantics.

## 9. Memory and resource translation

Resource access is the hardest integration point.

### 9.1 Descriptors

Guest buffer/image/sampler descriptors are opaque binary records consumed by ISA instructions. The emulator should not expose raw guest descriptors to the host. Instead:

1. track descriptor creation and mutation in guest memory/register state;
2. decode semantic fields: base address, size, format, tiling/swizzle, mip dimensions, array aspects, usage, compression metadata, and sampler state;
3. create or bind equivalent host resources/views/samplers;
4. translate guest format conversion and swizzle semantics into host-compatible equivalents or shader-side conversion.

Tiling/compression metadata generally should not be reproduced bit-for-bit on host hardware. It affects performance and memory layout, but the semantic color/depth data is what matters. If a guest operation reads compression metadata explicitly, emulate that as data rather than relying on host compression.

### 9.2 Address spaces

Maintain separate conceptual address spaces:

- global device memory;
- groupshared/LDS;
- per-lane scratch;
- constant/parameter memory;
- shader output/export interface;
- internal FIFOs or hardware queues if exposed.

Host Vulkan/D3D/Metal memory models do not map one-to-one. Conservative translation is initially preferred: stronger barriers, coherent resources, and bounded accesses.

### 9.3 Atomics and ordering

Implement atomics with host atomic operations of matching width and type where possible. For unsupported widths or ordered operations, use serialized helper structures or explicit lock-free/locked emulation. Ordered append/count operations must enforce their documented ordering protocol rather than approximate it as ordinary atomic addition.

Model wait counters as dependency constraints in the IR. Host languages usually synchronize memory returns implicitly within a thread, so many waits vanish, but cross-wave visibility, barriers, and atomics still require explicit ordering.

### 9.4 Bounds behavior

Guest games may rely on exact out-of-range behavior for loads, stores, texture coordinates, or descriptor indexing. Determine whether the original API guarantees zero-fill, clamp, undefined behavior, or fault behavior in each case. Do not apply one universal policy.

## 10. Stage-interface translation

### Vertex/input interfaces

Recreate fetch behavior from input layout and vertex buffer bindings. A guest shader may depend on a generated fetch shader or embedded fetch logic. The emulator must reproduce the semantic values entering the user shader, regardless of how the original hardware split the work.

### Inter-stage parameters

Match producer exports to consumer inputs semantically. Apply packing, interpolation mode, system-value routing, unused output deletion, and format conversion before host shader generation. Generate interface glue in the host shader when the host requires explicit locations/types.

### Pixel exports

Translate render-target writes, depth/stencil/coverage outputs, discard behavior, and dual-source or multisample behavior according to the resolved pipeline. Host output ordering and masks may differ; explicit glue is safer than assumptions.

### Compute

Thread IDs and group IDs map naturally, but wave width may not. Groupshared size, barriers, atomics, and memory visibility must be exact.

## 11. Numeric correctness

Host shader compilers often default to permissive floating-point optimization. The translator must explicitly constrain them:

- disallow reassociation;
- disallow automatic fast reciprocal/sqrt substitution;
- control FMA contraction;
- preserve NaN and signed-zero tests;
- use exact integer semantics;
- use precise conversion operations;
- implement guest approximation instructions with measured error characteristics or deterministic emulation.

Where host hardware cannot exactly match a transcendental approximation, implement a polynomial/table approximation only after characterizing acceptable error. Visual correctness sometimes tolerates tiny differences; simulation, hashing, encryption-like filtering, or deterministic accumulation may not.

## 12. Host backends

### SPIR-V/Vulkan

Advantages include explicit memory model constructs, subgroup operations, compute flexibility, and broad driver support. Challenges include subgroup-size variability, strict structured control flow, precise FP controls, and feature-dependent integer/atomic widths.

### DXIL/DirectX

Advantages include close HLSL semantic correspondence and mature resource models. Challenges include host OS/driver coupling, subgroup width abstraction, and exact memory/cache control mismatch.

### Metal or other backend

Useful for non-Windows hosts but often requires more manual lowering of subgroup operations, memory ordering, and resource binding. Validate texture format and atomic support carefully.

### Native host ISA

Potentially fastest but highest maintenance. It should be considered only after the semantic translator is correct through portable IR backends.

## 13. Translation caching

Use persistent caching at two levels:

1. **Decoded/resolved shader variant cache**: extraction and pipeline resolution work.
2. **Host-compiled pipeline cache**: backend-specific driver output.

A cache key should include:

- full machine-code digest or trusted original hash plus byte comparison policy;
- hardware stage and wave width;
- root-signature ABI;
- resource binding/rebinding model;
- input/output signature resolution;
- relevant pipeline-state bits;
- translator version;
- host backend version/feature set;
- numeric correctness mode;
- emulation feature flags affecting memory or wave behavior.

Do not include unstable pointers or irrelevant fixed-function bits. Version the cache format and provide corruption recovery.

## 14. Debuggability and observability

A good translator is also a debugging tool. Preserve:

- guest byte offsets;
- guest disassembly;
- decoded instruction operands;
- IR values derived from each instruction;
- host source lines generated from each IR node;
- HLSL/source mappings when debug data exists;
- shader hash and compiler version;
- pipeline variant identity.

Useful runtime views include:

- active-lane masks;
- scalar/vector register state;
- memory descriptors;
- LDS contents;
- scratch allocations;
- export values;
- wave width;
- unresolved or approximated instructions.

Implement a translator validation mode that emits extra host-side checks for NaN propagation, out-of-bounds addresses, unsupported cache policies, invalid lane indices, and unexpected divergence.

## 15. Validation strategy

Validation should be layered:

1. **Decoder tests**: exact byte streams produce exact typed instructions.
2. **Semantic unit tests**: small handcrafted machine-code sequences test masks, memory, wave ops, exports, atomics, derivatives, and control flow.
3. **Differential tests**: guest and emulator execute equivalent workloads and compare output buffers/images.
4. **Golden-image tests**: rendering scenes produce stable approved images.
5. **Stress tests**: divergent loops, high register pressure, scratch, LDS bank patterns, mixed atomic widths, and unusual threadgroup sizes.
6. **Fuzzing**: random byte streams must never crash the decoder or produce invalid memory access in tooling.
7. **Cache validation tests**: stale/incompatible cache entries are detected.

The highest-value tests target cross-lane behavior, memory ordering, pipeline ABI, and helper lanes because those failures are hardest to see in simple arithmetic tests.

## 16. Failure policy

Do not silently approximate unknown semantics. Classify every unsupported item as one of:

- fatal correctness blocker;
- safe conservative emulation;
- known approximation with visual risk;
- performance-only fallback;
- unimplemented but unreachable path.

When possible, fall back to an interpreter for a single difficult shader rather than disabling an entire game scene. Log enough information to reproduce the exact variant offline.

## 17. Performance architecture

After correctness, optimize in this order:

1. persistent translation caching;
2. deduplication of identical shader variants;
3. direct wave32 mapping and efficient wave64 lowering;
4. elimination of redundant barriers/waits;
5. descriptor/view caching and bindless or table-based host resource access;
6. host register-pressure reduction;
7. reduction of serialization around atomics/ordered operations;
8. specialization only for pipeline bits that truly affect generated code;
9. asynchronous translation with safe fallback;
10. backend-specific optimization.

Do not sacrifice deterministic correctness for small shader-performance gains. A shader that is 10% faster but intermittently corrupt is not a viable emulator feature.
