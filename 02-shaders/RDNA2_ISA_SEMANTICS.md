# RDNA2 Shader ISA Semantics for Emulator Implementation

## 1. Scope

This document describes the semantic execution model needed to translate or interpret Xbox Series X|S shader machine code. It intentionally focuses on behavior rather than opcode bit encoding. A real implementation still needs an encoding table for the exact target revision, but encoding without semantics is insufficient.

Xbox Series X|S GPUs use an RDNA2-family architecture. The native SIMD width is 32 lanes. The architecture can execute shaders in wave32 or wave64 mode. Wave64 is a logical 64-lane wave implemented over the 32-lane hardware substrate; it is not evidence of a native 64-wide vector unit.

## 2. Machine structure relevant to shaders

A simplified execution hierarchy is:

```text
GPU
  shader engine(s)
    shader array(s)
      work-group processor (WGP), logically comparable to two older CUs
        four SIMD32 units
        instruction cache and constant cache
        local data share (LDS)
        texture/address/data paths and L0 cache
```

Important shader-visible resources per SIMD/WGP include:

- vector general-purpose registers (VGPRs);
- scalar general-purpose registers (SGPRs);
- execution masks and condition state;
- groupshared memory backed by LDS;
- instruction and constant caches;
- vector memory pipeline;
- scalar memory pipeline;
- export pipeline;
- branch/message/barrier logic.

The exact physical configuration differs between console models, but semantic behavior should be modeled at the wave, threadgroup, and memory levels rather than by hard-coding console-specific counts.

Useful scale factors for understanding compiler statistics are:

- a WGP contains four SIMD32 units and is logically comparable to two older compute units;
- the larger console model exposes 26 WGPs and the smaller model exposes 10 WGPs, distributed across shader arrays;
- vector issue capacity is therefore 104 wave32 vector instructions per clock on the larger model and 40 on the smaller model at the SIMD level before accounting for instruction-rate class or memory bottlenecks;
- each SIMD physically exposes a much larger register pool than one wave can use, allowing multiple waves to be resident;
- architectural vector-register numbers are limited to 256 per wave even though the physical pool is larger.

These counts explain throughput scaling but should not be embedded into translation correctness. The translator should use them only for cost modeling and diagnostics.

## 3. Waves, lanes, and threadgroups

A **lane** is one scalar thread position in a wave. A **wave** executes a single instruction stream. Vector instructions conceptually apply to all active lanes in parallel; scalar instructions compute one value for the wave as a whole.

A compute threadgroup contains one or more waves. All waves in a threadgroup can communicate through groupshared memory and barriers. Waves in different threadgroups do not share that LDS allocation.

A pixel shader is launched in 2×2 pixel quads because derivative operations and texture sampling rely on neighboring pixel positions. Some lanes may be helper lanes: they execute to support derivatives or coverage behavior but do not produce visible pixel output.

Lane numbering is architecturally significant. Wave operations, permutes, ballots, first-lane operations, derivatives, and debugger views all expose it. An emulator must establish and preserve the guest lane order.

## 4. Register classes

### 4.1 Vector registers

VGPRs are per-lane registers. Architecturally visible vector register numbers are limited (commonly 256 architectural registers), while the physical register file is shared among resident waves. High VGPR use reduces occupancy.

A vector register operand denotes a different 32-bit value in every lane. Consecutive registers form vectors for 64-bit or wider values. Packed 16-bit operations interpret the low and high halves of a 32-bit register as separate lanes of data within the same thread.

### 4.2 Scalar registers

SGPRs are per-wave registers. They are ideal for values uniform across the wave: descriptors, constants, loop limits, branch conditions, and resource base addresses. A wave receives a static allocation of scalar register state. SGPR count therefore does not normally scale occupancy in the same way as VGPR count, but scalar pressure can increase instruction count or spills.

The scalar unit is fundamentally integer/control oriented. It is not a general high-performance floating-point scalar ALU. Uniform floating-point calculations may be vectorized, expanded, or moved through scalar memory/constant paths depending on compiler choices.

### 4.3 Special state

Important architectural state includes:

- **EXEC**: active-lane execution mask;
- **VCC**: vector condition/carry mask produced by comparisons and used by carry/selection operations;
- **SCC**: scalar condition bit;
- **M0**: auxiliary scalar value used by some memory, LDS, and cross-lane operations;
- mode/control state affecting floating-point behavior;
- memory-return counters and export counters;
- special scalar registers or privileged mappings for identifiers, scratch, and pipeline state.

An emulator does not need to expose physical register numbers to the guest, but it must model all semantically visible state.

## 5. Execution masks and divergence

`EXEC` determines which lanes participate in vector operations and side effects. Scalar branch operations test scalar-uniform conditions and can modify `EXEC`. Nonuniform control flow causes divergence: some lanes execute one path while others are masked off. Reconvergence occurs when the compiler/hardware rejoin the paths.

Correct semantics require:

- inactive lanes do not perform memory stores, atomics, exports, or other side effects;
- inactive lanes generally do not update architectural vector results visible to active code;
- comparisons produce per-lane masks that can be combined with `EXEC`;
- helper lanes may participate in computation even if their outputs are discarded;
- operations requiring whole quads may temporarily activate otherwise inactive helper lanes.

The hardware uses an execution-mask stack or equivalent mechanism for nested control flow. For translation, it is usually better to recover structured control flow and explicitly represent lane masks than to emulate the raw stack literally on a host GPU. Interpreters can model the stack directly.

## 6. Instruction families

The ISA is divided into several broad families. Names vary slightly by encoding revision, but the semantics are stable.

### 6.1 Scalar ALU and control instructions

Scalar instructions operate on one value per wave. Families include:

- scalar integer arithmetic and logical operations;
- scalar comparisons;
- scalar moves and bit manipulation;
- scalar memory loads;
- conditional/unconditional branches;
- execution-mask manipulation;
- waits, barriers, messages, cache control, and end-program.

Scalar branches are central to control flow. A uniform branch can skip code for the entire wave. A nonuniform branch requires mask manipulation and divergence.

### 6.2 Vector ALU instructions

Vector instructions operate per lane. Common classes include:

- integer add/subtract/multiply and carry operations;
- bitwise logical operations, shifts, bitfield operations, min/max;
- floating-point add/mul/fma/min/max;
- conversions between integer, float, half, and packed representations;
- comparisons and boolean mask generation;
- selects and conditional moves;
- reciprocal, square root, exponential, logarithm, trigonometric and other approximation/legacy operations;
- lane read/write and cross-lane data movement;
- interpolation instructions.

Many floating-point operations support operand modifiers such as negation or absolute value and output modifiers such as scaling or clamping. Packed 16-bit operation encodings are more restricted; do not assume every modifier available on scalar/32-bit forms exists there.

### 6.3 Packed math

RDNA-class hardware can pack two 16-bit values into one 32-bit lane. Packed instructions perform the same operation on both halves. Benefits include reduced instruction count and sometimes reduced register pressure.

Important semantic rules:

- packed operations are not automatic vectorization across shader lanes; they are SIMD within a lane;
- conversions between 16-bit and 32-bit forms cost instructions;
- dot-product operations can accumulate into wider precision;
- bitwise operations can sometimes be performed as ordinary 32-bit logical operations if the operand replication pattern is correct;
- limited input/output modifiers change performance and exact translation options.

The emulator must preserve half-precision rounding, denormal, NaN, and accumulation behavior where visible.

### 6.4 Vector memory: buffer, image, flat/global/scratch

Memory instructions use resource descriptors and addresses. Broadly:

- **Buffer operations** access linear or structured buffer resources. Format conversion depends on descriptor/instruction type. Atomics are supported for appropriate forms.
- **Typed buffer operations** use typed formats and have different conversion/atomic constraints.
- **Image operations** access texture storage without filtering, including UAV-style loads, stores, and atomics.
- **Sample operations** use texture and sampler descriptors to perform filtered texture reads.
- **Flat/global/scratch operations** use address-space-like forms for generic memory and per-lane scratch.

Vector memory operands are split conceptually into control/descriptor data, per-lane addresses, and per-lane store data. Resource descriptors are often 128 bits for buffers/samplers and 256 bits for images/textures, though emulator code should treat exact bit packing as platform ABI.

Memory instructions are asynchronous at issue. They increment a pending-operation counter; returned data decrements it. The shader must execute an appropriate wait before consuming results.

### 6.5 Scalar memory

Scalar memory instructions load uniform data such as constants and descriptors. They are efficient because one load serves the whole wave. They use scalar memory return tracking rather than vector memory tracking.

### 6.6 LDS/GDS operations

LDS instructions implement groupshared memory access and many atomics. Important semantics include:

- per-threadgroup visibility;
- banked storage and possible bank conflicts;
- explicit offset/index arithmetic;
- atomic read-modify-write behavior;
- synchronization through barriers and memory-ordering operations.

GDS is globally shared on-chip storage with specialized ordered operations. Ordered count/append operations have strict ordering and completion requirements. Incorrect handling can deadlock hardware or produce nonportable ordering assumptions. An emulator should implement ordered operations as a serialized, well-defined protocol rather than a race-prone approximation.

### 6.7 Export instructions

Graphics shader stages write results through export instructions. Export types include:

- position exports;
- interpolant/parameter exports;
- render-target/color exports;
- depth/stencil/coverage-related outputs;
- stream-output or stage-specific data depending on pipeline mode.

Export operations are tracked separately from ordinary memory. A wait or pipeline dependency may be required before dependent behavior. Parameter export instructions are also the target of pipeline-dependent unused-parameter deletion.

### 6.8 Interpolation and derivatives

Pixel shaders receive barycentric/interpolation state from fixed-function hardware. Interpolation instructions combine attribute data with barycentric coordinates. Semantics depend on interpolation mode: linear, noperspective, centroid/sample, constant, packed formats, and system-value routing.

Derivative operations are quad-based. They depend on neighboring lanes in a 2×2 pixel quad, not arbitrary wave lanes. Correct quad layout is essential. Some instructions or modes activate helper lanes/whole quads so derivatives are well defined.

### 6.9 Cross-lane operations

Cross-lane behavior exists in several forms:

- read a value from a selected lane into a scalar/uniform result;
- write a value into a selected lane;
- permute or exchange lanes;
- data-parallel primitive (DPP) row/column/neighbor operations;
- wave ballots, first-active-lane operations, and reduction sequences built from primitive operations;
- LDS-backed or crossbar-backed byte/word permutes.

A crucial hardware detail is that wave64 is implemented as two 32-lane halves for many cross-lane mechanisms. Some permute operations naturally operate within a 32-lane half rather than across all 64 logical lanes. See `WAVE32_WAVE64.md` before implementing any wave intrinsic.

### 6.10 Synchronization and wait counters

The architecture exposes separate outstanding-operation counters, commonly conceptualized as:

- vector memory count;
- LDS/GDS or local-memory count;
- export count.

A wait instruction waits until the corresponding count falls to or below an encoded threshold. It does not necessarily mean “all memory everywhere is complete” unless the threshold and counter class imply that.

For emulation, exact hardware timing is unnecessary, but dependency semantics are mandatory:

- a load result may not be consumed before its wait;
- atomics must be atomic with respect to the emulated memory space;
- ordering among independent waves must match the guest memory model;
- barriers must synchronize both execution and visibility of groupshared writes;
- release/acquire-like cache-control behavior must be conservative.

On strongly ordered host APIs it is tempting to insert barriers everywhere. This is correct but slow. A better translator performs dependency analysis and emits host memory barriers only when guest ordering requires them.

## 7. Cache-control semantics

Memory instructions can carry cache-policy bits. Conceptually:

- group/L0-level control affects the closest vector cache;
- device/L1-level control affects intermediate caching;
- system/L2-level control affects coherence or bypass behavior.

Exact bit names and policy mappings are implementation-specific, but the semantic distinction is important. They may request volatile/uncached reads, write-through/write-back behavior, eviction hints, or coherence invalidation.

An emulator on a host API often cannot reproduce cache policies exactly. The safe translation is stronger coherence than the guest requires. Optimization can come later after access patterns are proven not to rely on stale or bypassed cache behavior.

## 8. Control flow and branching

The compiler frequently transforms high-level control flow into:

- uniform scalar branches;
- predicated vector select operations;
- masked vector paths;
- short-circuited compares;
- loop structures with scalar or vector exits;
- reconvergence points chosen for performance.

A translator must distinguish:

- scalar-uniform control flow, which can map directly to host uniform branches;
- lane-dependent control flow, which requires structured per-lane semantics or mask emulation;
- compiler-inserted bookkeeping, which may not correspond to HLSL source structure.

Do not assume a branch is uniform merely because it uses scalar branch machinery; verify the provenance of the condition. Conversely, do not pessimistically treat scalar branches as divergent, or host performance will collapse.

## 9. Numerical behavior

Correct emulation requires explicit policy for:

- fused multiply-add formation and contraction;
- rounding modes;
- flush-to-zero and denormal handling;
- NaN propagation and payload irrelevance;
- signed zero;
- min/max behavior with NaNs;
- reciprocal/RSQ/log/exp/trig approximation precision;
- integer overflow wraparound;
- integer division by zero behavior if exposed;
- half-precision conversion rounding.

Do not enable host fast-math globally. Host compilers may otherwise reassociate arithmetic, remove NaN checks, contract or split FMAs differently, or replace precise operations with approximations. The guest ISA’s exact operation sequence is the semantic reference, subject only to documented instruction-level approximation behavior.

## 10. Occupancy and resource allocation semantics

Occupancy is the number of waves resident simultaneously. Major limits include:

- VGPR allocation;
- LDS allocation;
- threadgroup size and wave count;
- scratch usage;
- barrier resources;
- fixed-function input/export resources;
- wave launch width and mode.

Register allocation affects occupancy but not the semantic result. Scratch usage does affect memory behavior and performance. The compiler can spill registers to memory or use LDS-assisted spill strategies. For translation, scratch must be represented as per-lane memory with correct lifetime and indexing even if the host backend chooses different physical storage.

## 11. Stage-specific semantic notes

### Vertex-like stages

Input assembly, fetch generation, parameter cache allocation, position exports, and user interpolant exports are all pipeline-ABI-sensitive. Vertex code may be transformed into mesh-like processing in some geometry modes.

### Pixel shaders

Pixel shaders have quads, helper lanes, interpolation instructions, input system values, exports for color/depth/coverage, and rasterizer-dependent launch ordering. Some system values consume launch-rate resources even if semantically simple.

### Compute shaders

Thread IDs, group IDs, wave layout, groupshared memory, barriers, atomics, and memory ordering dominate correctness. Wave width affects lane IDs and wave intrinsics but not logical thread IDs.

### Mesh/amplification/raytracing stages

These introduce additional launch and payload semantics. Do not treat them as plain compute shaders merely because they look compute-like internally. Their inputs, outputs, payload visibility, and hardware-stage mapping differ.

## 12. Minimum correct implementation checklist

A decoder/translator is minimally credible when it can:

1. decode every instruction in real captured shaders or fail explicitly;
2. model `EXEC`, `VCC`, `SCC`, and lane numbering;
3. represent scalar versus vector values without implicit mixing;
4. implement wait-counter dependencies conservatively;
5. preserve atomicity and memory ordering;
6. implement LDS allocation, barriers, and bank/index behavior semantically;
7. reproduce quad derivatives and helper-lane behavior;
8. implement cross-lane operations for both wave widths;
9. handle exports and stage input/output packing;
10. control host floating-point rewrites;
11. expose clear unsupported-instruction errors rather than silently approximating.

Performance optimization should begin only after these are correct.
