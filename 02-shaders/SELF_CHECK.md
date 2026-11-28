# Self-Check and Confidence Audit

This file records the factual confidence level of the shader documentation set and highlights what an emulator project should verify independently.

## Well-established statements

The following are treated as reliable within this document set:

- Xbox Series X|S shader compilation uses a DXC-style HLSL/DXIL frontend and a platform backend capable of producing final GPU machine code offline.
- DXIL is not the final hardware execution contract.
- Root signatures function as shader-resource ABIs; mismatches can require recompilation.
- Shader containers use tagged-part packaging and can contain DXIL, reflection, root signatures, hashes, signatures, debug information, and platform/private hardware-stage data.
- Hardware shader objects can expose stage names, code, debug metadata, and statistics.
- Shader hashes are 16 bytes and can appear in containers, debug artifacts, filenames, and identifying shader-code information.
- Reflection, root signatures, debug data, and DXIL can be stripped or externalized.
- Serialized pipeline states are version-sensitive and can greatly reduce runtime compilation/memory use.
- Xbox Series X|S GPUs use RDNA2-family WGP/SIMD32 organization.
- Wave64 is a logical 64-lane mode over 32-lane hardware and has low/high-half behavior that matters for cross-lane operations.
- Occupancy is constrained by VGPRs, LDS, scratch, threadgroup shape, barriers, and related resources; occupancy alone is not performance.
- Vector memory operations are asynchronous and are synchronized through counter-based waits.
- LDS implements groupshared memory and atomics; GDS ordered operations have strict ordering/deadlock hazards.
- Pixel quads, helper lanes, interpolation, and derivatives require exact lane-order handling.
- Compiler options can affect wave width, register pressure, scratch, packing, texture-coordinate placement, memory scheduling, and unused parameter deletion.

## Strong but implementation-dependent statements

These are reasonable engineering conclusions but should be validated against concrete artifacts before being treated as format truth:

- Compression is per embedded hardware shader object rather than always a whole-container transformation.
- Pipeline-dependent unused-parameter deletion is implemented through metadata-directed instruction patching or equivalent byte replacement.
- Initial shader-code hash identification uses nonsemantic/no-op-like encodings; the exact payload layout is proprietary.
- Some stage-combination and root-signature adaptation paths patch existing machine code while others require full recompilation.
- Shared-VGPR behavior in wave64 is a compiler/hardware allocation optimization and does not expose a general cross-lane memory model to shaders.

## Unknown or intentionally unspecified

The following were deliberately **not** presented as fixed formats:

- exact bit-level ISA encodings and opcode maps;
- exact private hardware-object compression algorithm and envelope layout;
- exact serialized pipeline-state packet layout;
- exact patch-table layout for parameter deletion;
- exact bit packing of all resource descriptors;
- exact hardware hash-payload placement in no-op instructions;
- precise numerical lookup tables or rounding behavior for every transcendental/approximation instruction;
- exact physical bank mapping and conflict timing for all LDS modes;
- exact cache-policy bit meanings for every memory opcode and generation;
- exact behavior of undocumented corner cases involving ordered count operations.

These require artifact analysis, a target-specific ISA encoding reference, or hardware experiments.

## Internal consistency checks performed

- Wave width is consistently treated as semantic state, not merely a performance hint.
- Occupancy is consistently described as a resource constraint, not as a universal performance objective.
- DXIL is consistently described as useful but insufficient for final-hardware translation.
- Pipeline/root-signature resolution is consistently placed before ISA translation.
- Compression/private binary layout is not asserted as fully known.
- Host fast-math is consistently discouraged unless proven safe.
- Wave64 mapping to a 32-lane host is consistently described as a correctness problem, not a trivial subgroup width conversion.

## Recommended verification program

Before relying on these documents for a production emulator, build tests or artifact analysis for:

1. exact container part tags and hardware-object extraction across multiple compiler versions;
2. compression boundaries and decompressed code alignment;
3. shader hash extraction and comparison against external debug names;
4. root-signature mismatch behavior with stripped and unstripped DXIL;
5. serialized pipeline-state versioning and code alignment;
6. parameter-patch behavior for unused vertex outputs;
7. wave32/wave64 cross-lane instruction truth tables;
8. helper-lane and whole-quad activation behavior;
9. wait-counter ordering under adversarial memory patterns;
10. atomic/ordered-count behavior under contention;
11. numerical error bounds for approximation instructions;
12. cache-control behavior and whether conservative host coherence is sufficient;
13. LDS conflict behavior for wave32 and wave64;
14. exact descriptor field decoding for all resource types used by target games.

## Known limitations of this document set

- It is a semantic and architectural guide, not a bit-encoding manual.
- It does not enumerate every opcode.
- It does not provide a complete resource-descriptor bit layout.
- It does not reproduce proprietary binary schemas.
- It does not include game-specific shader databases or compatibility profiles.
- It does not replace differential hardware testing.

The most important unresolved implementation risk is the exact proprietary hardware-stage object and serialized-pipeline format. The most important correctness risk is wave64/cross-lane/helper-lane behavior. The most important performance risk is conservative memory synchronization combined with serialized wave64 emulation.
