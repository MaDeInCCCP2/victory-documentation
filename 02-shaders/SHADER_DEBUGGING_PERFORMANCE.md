# Shader Debugging and Performance Analysis for Emulators

## 1. Objectives

Shader debugging in an emulator has two distinct goals:

1. prove that translated behavior matches the guest machine code and pipeline environment;
2. understand why the translated shader is slow or why the original shader was designed the way it was.

These goals require different tooling. Correctness debugging focuses on state, lane masks, memory, and control flow. Performance analysis focuses on issue rates, occupancy, memory locality, register pressure, dependencies, and host-backend overhead.

## 2. Build a reliable debugging identity chain

Every shader variant should carry a stable chain of identity:

```text
HLSL/source identity (if known)
  -> compiler version and options
  -> shader hash
  -> container artifact
  -> hardware-stage object
  -> pipeline-resolved/patched variant
  -> translator IR version
  -> host shader object
```

A 16-byte shader hash is useful, but preserve provenance. Hash modes differ: one form identifies binary equivalence, while another incorporates source/options/compiler identity. Do not assume two artifacts with different hashes are functionally different or two with equal hashes are byte-identical without knowing the mode.

Hash-named external debug artifacts are especially important when shader binaries have been stripped of names, reflection, DXIL, and root signatures.

## 3. Debug data model

Shader debug data can range from slim to full:

- **Slim data** is primarily source plus compilation settings. It is compact but requires exact compiler/version reproduction to regenerate detailed machine mappings.
- **Full data** contains more complete debug mappings and is larger/slower to produce.

For emulator development, do not depend on reproducing proprietary debug files. Instead, build your own mapping table during translation:

- guest byte offset;
- disassembly text;
- decoded opcode;
- IR node;
- generated host line/instruction range;
- pipeline variant;
- original source mapping if available.

Even without original HLSL, this allows single-stepping at guest-ISA level and inspecting translated host code.

## 4. Correctness debugging workflow

### Step 1: isolate the exact variant

Record the shader bytes, stage, wave width, root signature, pipeline-state bits, descriptors, render targets, threadgroup/draw parameters, and memory inputs. Many “shader bugs” are actually wrong variant selection or stale cache reuse.

### Step 2: validate decoding

Disassemble the entire shader. Decode failure, implausible control-flow targets, impossible operand combinations, or a large unknown-instruction fraction means translation output is meaningless until the decoder is fixed.

### Step 3: inspect control flow and masks

Most catastrophic mismatches involve:

- incorrect execution-mask merge;
- treating lane-varying branches as uniform;
- incorrect loop exit masks;
- helper lanes wrongly included/excluded;
- wave64 half behavior flattened into a 32-lane assumption.

Instrument the IR or interpreter to dump active lanes at branches, barriers, memory operations, exports, and cross-lane operations.

### Step 4: inspect resources and descriptors

Verify base addresses, sizes, formats, strides, swizzle/tiling interpretation, mip level, array slice, sample index, sampler state, and read/write classification. Descriptor corruption can produce symptoms indistinguishable from shader corruption.

### Step 5: reduce the workload

Minimize draw/dispatch size, resource dimensions, active objects, texture inputs, and pipeline stages. Replace complex inputs with deterministic patterns. Compare memory outputs rather than final images whenever possible.

### Step 6: compare at semantic boundaries

Useful comparison points are:

- input registers after prologue/fetch;
- values before/after a suspect instruction;
- LDS contents after barriers;
- atomic return values;
- parameter exports;
- color/depth exports;
- UAV writes;
- final memory output.

Do not limit debugging to final pixels; many errors cancel visually or appear only under specific camera/frame conditions.

## 5. Numeric and exception behavior

Numerical differences can be bugs or legitimate hardware approximation differences. Establish a numeric mode per shader:

- strict integer exactness;
- controlled floating-point contraction;
- NaN propagation;
- signed-zero behavior;
- denormal handling;
- reciprocal/RSQ/log/exp/trig approximation policy;
- half-precision conversion rounding.

Diagnostic exception modes may intentionally change behavior. For example, passing through NaNs instead of clamping or treating invalid operations as faults is useful for detection but must not be mistaken for normal rendering behavior.

Memory exception diagnostics should detect:

- out-of-bounds buffer indexing;
- invalid descriptors;
- writes to read-only resources;
- invalid image formats for stores/atomics;
- misaligned or unsupported typed operations;
- scratch or LDS overflow;
- use-after-free or pipeline lifetime errors.

## 6. Hang debugging

Shader hangs often arise from:

- infinite or non-reconvergent loops;
- barrier misuse in divergent threadgroup control flow;
- ordered memory operations awaiting impossible ordering;
- corrupted descriptors causing repeated faults;
- mismatched wave-width emulation creating deadlock in paired-warp implementations;
- host subgroup synchronization divergence;
- atomics or memory ordering loops that depend on another wave making progress.

A useful hang dump should include active lane masks, program counters per logical wave, loop iteration counts, memory dependency state, barrier participation, descriptors, and host translation variant. Auto-analysis can classify waves as stuck in memory waits, barriers, branches, or host-emulation synchronization.

## 7. Static performance statistics

Useful shader statistics include:

- VGPR/SGPR counts;
- wave width;
- occupancy estimate;
- LDS allocation;
- scratch bytes per lane;
- threadgroup wave count;
- scalar/vector ALU instruction counts;
- memory operation counts;
- export/branch/LDS/atomic counts;
- instruction rate classes such as full-rate, half-rate, quarter-rate, or slower;
- longest/shortest-path and loop-conditioned instruction counts.

These are valuable for comparing translations. If the guest shader used no scratch but the host translation spills heavily, the host code may be inefficient. However, host register models differ, so compare trends rather than demanding equal counts.

## 8. Occupancy

Occupancy is the number of waves that can reside simultaneously. It is limited by combinations of:

- vector registers;
- groupshared/LDS memory;
- scratch;
- threadgroup shape;
- barrier resources;
- input/output/parameter resources;
- wave width;
- fixed-function launch constraints.

Higher occupancy improves latency hiding but does not guarantee speed. More waves can thrash caches, increase memory contention, or duplicate expensive work. A shader with lower occupancy but better memory locality or fewer VALU instructions can outperform a high-occupancy variant.

For emulation, host occupancy additionally depends on translation overhead: extra lane-state storage, emulated wave64 pairing, conservative barriers, bounds checks, and descriptor translation can all reduce resident parallelism.

## 9. Memory performance fundamentals

The console cache hierarchy uses small per-compute-section vector caches, larger intermediate caches, and shared L2. Cache lines are wider than older console generations; 128-byte locality is a useful rule of thumb. Memory instructions can carry cache-control hints, but correct behavior must not depend on exact physical cache replication in the emulator.

Performance-sensitive behaviors include:

- coalescing adjacent lane addresses;
- avoiding scattered atomics;
- using single-channel or packed loads where appropriate;
- understanding that multi-channel loads/stores can cost more;
- minimizing anisotropic/trilinear/filtering cost where semantically optional;
- reducing conversion instructions after memory loads;
- aligning compute threadgroups with cache-line footprints;
- avoiding LDS bank conflicts;
- batching memory operations without violating ordering;
- not equating load-use distance with correctness waits.

The host GPU has its own cache hierarchy. Optimize for semantic locality, not exact guest cache residency.

## 10. LDS/groupshared performance

LDS is fast on-chip storage but finite and banked. Large allocations reduce occupancy. Bank conflicts reduce effective throughput. Wave32 and wave64 differ in conflict behavior because accesses are issued in different width groups.

When translating:

- preserve threadgroup visibility and synchronization first;
- then optimize layout and vector width for the host;
- avoid introducing false sharing or unnecessary atomic access;
- account for host shared-memory capacity and bank structure;
- do not use global memory as a semantically exact replacement unless synchronization and performance implications are understood.

Scratch memory is very different from LDS. Scratch is per-lane spill storage backed by memory; high scratch usage usually indicates register-pressure problems and can be far more expensive than explicit groupshared reuse.

## 11. Instruction-cost analysis

Vector ALU throughput depends on instruction rate. Simple full-rate operations are cheap; some operations execute at half, quarter, eighth, or sixteenth rate. Packed 16-bit math can double useful work per lane when conversions do not erase the benefit.

Approximate hierarchy:

- simple integer/float add/mul/FMA and logical operations: generally cheap;
- packed 16-bit arithmetic: potentially very efficient;
- min/max/compare/select: cheap but can increase dependency chains;
- integer multiply wide/high operations, division, transcendental approximations: more expensive;
- conversions: easy to overlook and often numerous;
- memory operations: variable latency and issue cost;
- atomics/exports/barriers: potentially serializing;
- cross-lane operations: cost depends on substrate and wave width.

Static instruction count is not runtime. Loop trip counts, branch paths, divergence, cache hit rate, memory coalescing, and dependent latency determine actual cost.

## 12. Dynamic measurement methodology

Use repeatable frame/content capture and compare like-for-like variants. Measure:

- wall-clock draw/dispatch time;
- active-wave time rather than only pipeline start/end markers;
- VALU utilization;
- scalar utilization;
- texture/memory utilization;
- LDS throughput and conflicts if measurable;
- export stalls;
- cache hit/miss indicators;
- occupancy by wave count, thread count, VGPR, LDS, and scratch;
- host translation overhead.

Concurrency makes naive end-of-draw minus end-of-previous-draw measurements misleading. Draws and dispatches overlap. Prefer measurements of time waves actually execute and controlled isolated microbenchmarks.

## 13. Common original-shader performance lessons

These patterns appear repeatedly in optimized shaders:

- Large local arrays can spill to scratch and devastate occupancy.
- Moving an array to groupshared memory can reduce vector-register pressure even if occupancy does not rise.
- Occupancy improvements are not useful if they increase cache thrashing.
- Uniform floating-point math may still consume vector resources because the scalar unit is not a general floating-point ALU; CPU-side precomputation can help.
- Excess input system values can reduce pixel-shader launch rate because input registers must be initialized.
- Point sampling and direct integer-coordinate loads have different throughput characteristics.
- Redundant pipeline-state changes cause expensive context rolls; sorting by pipeline state can matter as much as shader arithmetic.
- 16-bit math helps only when a sufficiently large contiguous block of work stays in packed form without conversion churn.

An emulator cannot directly apply all game-author optimizations, but it should recognize them when interpreting why original machine code is organized a particular way.

## 14. Emulator-specific performance pitfalls

The most common translation overheads are:

- executing wave64 as two fully serialized halves without need;
- inserting memory barriers after every load/store;
- emulating all lane masks through host control flow;
- treating scalar operations as vector operations;
- translating cross-lane operations through global memory;
- performing descriptor decoding on every instruction;
- recreating host views/samplers per draw;
- conservative bounds checks on accesses already proven safe;
- bloated register state for virtual lane pairs;
- cache fragmentation from overspecialized pipeline keys.

Optimize only after measuring. A correct but slow translator with good profiling data is far easier to improve than a fast translator with unknown correctness holes.

## 15. Recommended emulator tooling

A strong shader-analysis interface should provide:

- container/hardware-stage browser;
- ISA disassembler with byte offsets;
- decoded operand and dependency view;
- pipeline-state/ABI view;
- register-pressure and scratch/LDS summary;
- wave-width and lane-map visualizer;
- control-flow graph with uniform/divergent labels;
- memory-access trace;
- active-lane trace;
- host IR and host disassembly comparison;
- translation cache inspector;
- deterministic replay of one draw/dispatch;
- numeric validation mode;
- performance counters separated into guest-model and host-implementation categories.

This tooling pays for itself quickly because shader emulation defects otherwise appear as unrelated flickering, missing geometry, hangs, or intermittent memory corruption.
