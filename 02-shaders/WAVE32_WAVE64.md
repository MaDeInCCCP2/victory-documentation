# Wave32 and Wave64 Semantics

## 1. Core distinction

Xbox Series X|S shader code can execute as wave32 or wave64:

- **wave32**: 32 logical lanes execute in lockstep;
- **wave64**: 64 logical lanes execute in lockstep.

The underlying SIMD hardware is 32 lanes wide. Wave64 is implemented over that substrate as a logical double-width wave. It is not a native 64-lane vector operation completed in one SIMD cycle.

Wave width is observable to shaders through lane count, lane index, wave ballots, reductions, permutes, occupancy, divergence granularity, and performance. Treating wave width as an invisible implementation detail is a correctness bug.

## 2. Hardware implementation model

A WGP contains multiple SIMD32 units. A wave32 maps naturally to one SIMD32 instruction issue. A wave64 consists of low and high 32-lane halves. Vector operations are effectively performed once for each half while scalar-uniform operations remain wave-wide.

This has several consequences:

- scalar instructions can serve all 64 logical lanes;
- vector instructions cost approximately two half-wave executions;
- cross-lane hardware mechanisms may be naturally 32 lanes wide;
- occupancy limits are counted in waves, but lane capacity differs by mode;
- branch divergence has 64-lane lockstep granularity for wave64.

Some register allocation and compiler metadata distinguish normal VGPRs from resources shared between the two halves of a wave64. Compilers can exploit this in high-pressure situations. Such sharing is an implementation optimization and does not create a general cross-lane shared-memory abstraction visible to HLSL.

## 3. Occupancy behavior

Wave32 and wave64 have different occupancy tradeoffs:

- The hardware may be able to host an odd number of wave32 instances when resources permit, while wave64 instances consume paired-width resources more coarsely.
- A wave32 shader can sometimes achieve more scheduling opportunities because there are more independently schedulable waves.
- A wave64 shader can sometimes cover more logical threads with fewer waves, reducing per-wave overhead and making wide wave operations more efficient.
- Maximum resident wave count does not directly equal maximum resident lane count in all cases; compare waves and threads separately.

High occupancy is not automatically better performance. More resident waves can increase cache pressure or memory divergence. Conversely, fewer wide waves can reduce atomic or reduction overhead if wave intrinsics dominate.

## 4. Divergence and scheduling

Divergence occurs when lanes take different lane-dependent paths. In wave32, divergence is committed in units of 32 lanes. In wave64, the unit is 64 lanes.

Example: if lanes 0–31 all take one path but lanes 32–63 split across two paths, wave32 may execute the low half efficiently as an independent wave if the shader had been compiled as wave32, whereas wave64 must carry both halves through the divergent control structure.

Wave32 also tends to spread expensive operations more evenly because memory, export, transcendental, and similar operations are issued in smaller lane groups. Wave64 can cluster those costs.

However, wide wave operations can do more work per operation. Algorithms using wave-wide reductions, ballots, compaction, prefix operations, or atomic elimination may benefit from wave64 because one operation covers twice as many lanes.

## 5. Wave intrinsics and lane masks

High-level wave operations expose a logical wave width. Correct implementation requires exact active-lane sets.

Important cases:

- `WaveGetLaneCount()` or equivalent reports 32 or 64.
- `WaveGetLaneIndex()` is in the logical wave.
- Ballot-style operations return bits only for valid logical lanes; bits beyond the lane count must be zero/ignored.
- Reductions combine active lanes participating in the operation, not inactive lanes.
- First-lane operations choose the lowest-index active lane according to the operation’s semantics.
- Helper-lane-including and helper-lane-excluding variants can produce different results in pixel shaders.

The width of the data type used to represent a ballot is not itself the wave width. A 128-bit ballot container can hold a wave32 or wave64 result with upper unused bits clear.

## 6. The wave64 low/high half hazard

The most important implementation detail is that some low-level cross-lane operations naturally operate within 32-lane halves.

For permute-style operations, lane indices can be interpreted modulo or within a half depending on the instruction. A sequence that looks like it permutes across a 64-lane wave may actually permute independently within lanes 0–31 and lanes 32–63. Byte-permute/index-scaling behavior and collision behavior are similarly instruction-specific.

Consequences:

- A host GPU with 32-lane subgroups cannot implement wave64 permutes by assuming one 64-wide native shuffle exists.
- Pairing two independent host warps does not automatically provide correct ordering or cross-half communication.
- Low/high half behavior must be preserved even if the high-level wave intrinsic conceptually spans all 64 lanes.
- Compiler-generated reduction sequences may rely on exact half-wave behavior for performance but still implement logical wave64 results through additional steps.

Before translating any cross-lane instruction, classify it as:

1. lane-local;
2. within a fixed 32-lane half;
3. full logical wave64;
4. uniformizing/scalarizing;
5. memory/crossbar-backed with collision semantics.

For the LDS-crossbar-backed permute family (these operations use the crossbar path but do not consume groupshared storage), be especially careful with index scaling and collisions. The hardware-style operation interprets the supplied lane index in a byte-address-like form rather than as an abstract lane number; implementations commonly multiply the logical lane index by four before use. The operation may be half-wave-local in wave64. In the scatter-style form, multiple source lanes can select the same destination lane; the colliding winner is architecturally unpredictable even if particular hardware measurements favor one lane. Active destination lanes not written by the operation read zero. Inactive destination lanes preserve their prior register contents, and inactive source lanes do not publish values. Do not lower these operations to an unordered parallel host shuffle unless collision and zero-fill behavior have been modeled.

Byte-permute operations have different routing semantics from word/dword permutes. Treat each opcode family independently and build truth-table tests for lane 0, lane 31, lane 32, lane 63, duplicate indices, inactive lanes, and out-of-range indices.

## 7. Pixel quads, helper lanes, and derivatives

Pixel shaders use 2×2 quads for derivatives. Wave32 contains eight quads and wave64 sixteen quads when fully populated. Quad-relative lane ordering must match the guest architecture.

Derivatives are quad-local, not wave-wide. Increasing wave width does not make a derivative cross quad boundaries. Helper lanes can be active for derivative correctness even when they do not write visible pixels.

Whole-quad operations or modes can reactivate helper lanes for instructions that need complete derivative neighborhoods. Wave operations that include helper lanes can observe different values from operations that exclude them.

When translating to a host API:

- preserve quad neighbor order;
- do not map guest lanes arbitrarily for performance;
- use host derivative operations only when their quad arrangement is equivalent or compensate manually;
- distinguish helper-lane-aware wave operations from normal wave operations.

## 8. Compute threadgroups

Threadgroup size is independent of wave width but interacts with it. A group of 64 threads may be:

- two wave32 waves; or
- one wave64 wave.

Both cases share the same logical groupshared memory and barriers, but they have different numbers of independently scheduled waves and different wave-intrinsic widths.

Small or irregular threadgroups can leave lanes unused. In wave32 mode, an 8×4 group is one full wave. In wave64 mode, the same 32-thread group is only half of a wave. Conversely, a 64-thread group fills one wave64 but requires two wave32s.

Barrier behavior also changes: one wave64 does not need to synchronize with another wave for its own lanes, whereas two wave32s in a threadgroup do. The compiler accounts for this. The emulator must not change wave width without updating barrier and cross-lane semantics.

## 9. Why wave32 is often preferred

Wave32 is often the performance default choice on RDNA2-class hardware because:

- it matches native SIMD width;
- it can reduce divergence waste;
- it creates more independent scheduling units;
- it can begin execution sooner in some launch situations;
- it distributes expensive operations more evenly;
- LDS banking naturally aligns with 32-lane access patterns.

But wave64 can still be preferable when:

- wave-wide reductions/ballots dominate;
- fewer atomics or compaction steps matter;
- more lanes per wave reduce per-wave fixed overhead;
- cache behavior is insensitive to additional resident waves;
- the shader was authored and tested around wave64 assumptions.

An emulator should initially prioritize correctness. If the original shader is wave64, translating it as though it were wave32 without proof can change wave intrinsics, lane indices, reduction results, atomic counts, and sometimes rendering output.

## 10. Mapping wave64 to 32-lane host GPUs

Most modern host PC GPUs expose 32-lane subgroups or vendor-dependent subgroup sizes. There is no universal fast 64-lane subgroup. Four implementation strategies exist.

### Strategy A: exact serial two-half emulation

Represent each wave64 as two half-wave state sets. Execute each guest vector instruction for the low half and high half in sequence inside one emulation frame. Scalar instructions execute once. Cross-half operations can access both half-state sets because they are part of the same logical emulation object.

Advantages:

- highest fidelity;
- preserves lockstep and cross-lane semantics;
- does not depend on co-resident host warps.

Disadvantages:

- heavy register/memory overhead;
- may be much slower;
- requires a custom execution model rather than direct host subgroup mapping.

### Strategy B: paired host warps

Use two host warps to represent the halves and coordinate them through shared memory plus synchronization.

This can approximate hardware parallelism but has serious hazards:

- independent host warp scheduling;
- extra barrier cost;
- potential deadlock if warps diverge or are not co-resident;
- memory ordering complexity;
- no exact lockstep guarantee.

Use only with careful cooperative scheduling proof.

### Strategy C: semantic wave64 lowering within one host warp

Assign each host lane responsibility for two guest lanes, typically one low-half and one high-half lane. Perform vector operations as two virtual lane steps. Implement wave operations by combining per-lane pairs and local shuffles.

This is often the most practical high-fidelity GPU translation because all state for the logical wave resides in one host warp. It sacrifices half the effective lane parallelism but avoids inter-warp synchronization.

### Strategy D: split into independent wave32s

Compile or emulate as two wave32 waves. This is valid only if analysis proves there are no semantics that span the halves:

- no logical wave64 ballots/reductions/permutations;
- no scalar state or uniform behavior that must remain synchronized across halves;
- no barrier/atomic/count differences observable by the program;
- lane indices are not used in a way that depends on high-half numbering.

Because such proof is difficult for arbitrary shaders, this should be an optimization, not a default.

## 11. Translation rules

1. Record the wave width in the shader-variant cache key.
2. Model lane indices using logical guest numbering.
3. Never implement wave64 ballot/reduction as a 32-lane host ballot/reduction alone.
4. Determine whether each permute is half-width or full-width before lowering.
5. Preserve helper lanes separately from active output lanes.
6. Treat scalar values as common to both wave64 halves.
7. Do not silently remove barriers because a wave64 becomes a single wave; the threadgroup structure still matters.
8. Expose emulated wave width in debugging tools so mismatches are visible.

## 12. Validation tests

A minimum wave-width test suite should include:

- lane index and lane count reporting;
- ballot with controlled active masks;
- reductions with odd/even lane subsets;
- first-lane operations after divergence;
- cross-lane permutes within and across halves;
- byte permutes with duplicate destination indices;
- helper-lane inclusion/exclusion in pixel shaders;
- derivatives at quad boundaries;
- compute threadgroups of 31, 32, 33, 63, 64, 65, and 128 threads;
- divergent loops whose uniformity differs between low and high halves;
- atomic counting differences between wave widths.

Failure in any of these tests usually produces intermittent corruption rather than deterministic compile errors, so they should be part of continuous emulator validation.
