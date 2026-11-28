# Xbox Series X|S Shader Emulation Documentation

This directory is a self-contained implementation guide for emulator developers working with Xbox Series X|S shaders. It assumes a DirectX 12/HLSL baseline and a working knowledge of GPU architecture, but it does not assume access to the console SDK, vendor tools, or any private implementation.

The documents are organized so they can be read either in order or independently.

## Reading order

1. **[SHADER_COMPILER_PIPELINE.md](SHADER_COMPILER_PIPELINE.md)**  
   How HLSL becomes DXIL, how DXIL becomes final hardware shader code, how root signatures and pipeline-state creation affect compilation, and why runtime recompilation must be understood and controlled.

2. **[SHADER_BINARY_FORMAT.md](SHADER_BINARY_FORMAT.md)**  
   Container layout, standard and platform-specific parts, compression, hardware-stage extraction, shader hashes, reflection, root signatures, debug data, parameter patching, and serialized pipeline-state artifacts. Claims are explicitly separated into documented behavior, strong inference, and unknown implementation detail.

3. **[RDNA2_ISA_SEMANTICS.md](RDNA2_ISA_SEMANTICS.md)**  
   Execution model, registers, masks, scalar and vector instruction families, memory operations, synchronization counters, cross-lane operations, exports, derivatives, packed math, and numerical behavior needed to implement a correct translator or interpreter.

4. **[WAVE32_WAVE64.md](WAVE32_WAVE64.md)**  
   Differences between wave32 and wave64 execution, helper lanes, divergence, wave operations, occupancy, the wave64 low/high half structure, and the hazards involved in mapping wave64 code to 32-lane host GPU hardware.

5. **[TRANSLATION_DESIGN.md](TRANSLATION_DESIGN.md)**  
   A practical architecture for an emulator shader translator: extraction, decoding, intermediate representation, control-flow recovery, semantics lowering, host code generation, caching, validation, debugging support, and failure policy.

6. **[SHADER_DEBUGGING_PERFORMANCE.md](SHADER_DEBUGGING_PERFORMANCE.md)**  
   Debugging workflows, correctness validation, shader hash/PDB concepts, register-pressure analysis, occupancy, memory and cache behavior, dynamic profiling, and a performance-investigation methodology.

7. **[SELF_CHECK.md](SELF_CHECK.md)**  
   A factual audit of the document set: what is well established, what is uncertain, what remains implementation-defined, and what an emulator project should verify experimentally.

## Scope and terminology

These documents focus on Xbox Series X|S-class RDNA2 shader execution and the shader artifacts produced by the Xbox shader-compiler pipeline. They are written for emulation research and implementation. They are not a substitute for an ISA bit-encoding manual, a complete DirectX specification, or a hardware verification suite.

Terms are used as follows:

- **Logical shader**: a DirectX shader stage such as vertex, pixel, or compute shader as authored in HLSL.
- **Hardware shader stage**: the actual GPU stage emitted by the compiler after pipeline mapping, geometry processing, tessellation mapping, mesh/amplification processing, or compiler transformations. One logical shader can produce or participate in multiple hardware-stage variants.
- **Wave32 / wave64**: lockstep execution groups of 32 or 64 lanes.
- **Lane**: one scalar thread position within a wave.
- **Threadgroup**: the DirectX compute-shader group whose waves share groupshared memory.
- **Translator**: software that consumes console shader machine code and emits an executable form for a host GPU or interprets its semantics.
- **Host backend**: a target such as SPIR-V/Vulkan, DXIL/DirectX, Metal IR, or a native host GPU ISA.

## Emulator implementation priorities

A robust implementation should prioritize, in order:

1. **Correct control-flow and lane-mask semantics.** Most visible corruption comes from incorrect `EXEC`/active-lane behavior, helper lanes, and cross-lane operations.
2. **Memory correctness.** Resource descriptors, bounds behavior, cache coherence, atomics, ordered operations, exports, and synchronization must be conservative before they are fast.
3. **Pipeline ABI correctness.** Root signatures, shader signatures, parameter packing, tessellation and geometry-stage mapping, stream output, and pipeline-state-dependent code patching determine which instructions actually run.
4. **Numerical fidelity.** Do not permit host fast-math rewrites unless they are known not to alter the guest program’s observable behavior.
5. **Performance.** Cache translations, batch work, reduce synchronization, use native wave32 where possible, and treat occupancy as one metric rather than as the definition of speed.

## Relationship between the documents

- The compiler pipeline document explains **why binaries look the way they do**.
- The binary format document explains **where emulator inputs are found**.
- The ISA document explains **what individual instructions mean**.
- The wave-width document explains **how groups of lanes behave as one program**.
- The translation design document explains **how to convert those semantics into host code**.
- The debugging/performance document explains **how to determine whether the translation is correct and fast**.

The most important integration rule is that these layers cannot be designed independently. A translator that decodes instructions perfectly but ignores pipeline-state patching, wave width, helper lanes, memory coherence, or descriptor construction will still fail on real games.
