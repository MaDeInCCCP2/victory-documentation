# Reading Order for Emulator Development

This guide orders the documentation so implementers build the correct mental model before attempting hardware-facing subsystems. It is self-contained: each referenced document is present in this repository.

## Phase 0 — Correctness rules

1. [Correctness Invariants](../08-emulator-design/CORRECTNESS_INVARIANTS.md) — non-negotiable memory, fence, descriptor, shader, texture, indirect-command, storage, lifecycle, and presentation semantics.
2. [Regression Test Strategy](../06-debugging-validation/REGRESSION_TEST_STRATEGY.md) — read when available in the validation batch; until then use the validation guidance embedded in the domain chapters.
3. [Subsystem Interaction Matrix](../08-emulator-design/SUBSYSTEM_INTERACTION_MATRIX.md) — dependency chains that prevent isolated implementation mistakes.

## Phase 1 — Platform and runtime foundation

Read these before GPU work because executable loading, memory ownership, thread behavior, lifecycle state, and exception behavior determine what the rest of the emulator may assume:

1. [CPU, Threading, and ABI](../04-system-runtime/CPU_THREADING_ABI.md)
2. [Memory System](../04-system-runtime/MEMORY_SYSTEM.md)
3. [Loader and Executable Model](../04-system-runtime/LOADER_EXECUTABLE_MODEL.md)
4. [Lifecycle and PLM](../04-system-runtime/LIFECYCLE_PLM.md)
5. [Exceptions and Crashes](../04-system-runtime/EXCEPTIONS_CRASHES.md)
6. [Runtime Services, Input, Audio, and Networking](../04-system-runtime/RUNTIME_SERVICES_INPUT_AUDIO_NETWORK.md)
7. [HLE Implementation Guide](../04-system-runtime/HLE_IMPLEMENTATION_GUIDE.md)

## Phase 2 — GPU, memory, synchronization, and textures

1. [GPU Architecture](../01-gpu-d3d12x/GPU_ARCHITECTURE.md)
2. [D3D12.X API](../01-gpu-d3d12x/D3D12X_API.md)
3. [Memory and Residency](../01-gpu-d3d12x/MEMORY_RESIDENCY.md)
4. [Barriers, Synchronization, Submission, and Presentation](../01-gpu-d3d12x/BARRIERS_SYNC_SUBMISSION.md)
5. [Texture Layout, Swizzling, and Compression](../01-gpu-d3d12x/TEXTURE_LAYOUT_COMPRESSION.md)
6. [Host Translation Notes](../01-gpu-d3d12x/HOST_TRANSLATION_NOTES.md)

## Phase 3 — Shader compilation and translation

1. [Shader Compiler Pipeline](../02-shaders/SHADER_COMPILER_PIPELINE.md)
2. [Shader Binary Format](../02-shaders/SHADER_BINARY_FORMAT.md)
3. [RDNA2 ISA Semantics](../02-shaders/RDNA2_ISA_SEMANTICS.md)
4. [Wave32 and Wave64](../02-shaders/WAVE32_WAVE64.md)
5. [Translation Design](../02-shaders/TRANSLATION_DESIGN.md)
6. [Shader Debugging and Performance](../02-shaders/SHADER_DEBUGGING_PERFORMANCE.md)
7. [Shader Self-Check](../02-shaders/SELF_CHECK.md)

Do not treat shader translation as a text-to-text instruction substitution problem. Control flow, lane masks, helper lanes, descriptor construction, memory visibility, pipeline ABI, and numerical behavior are part of correctness.

## Phase 4 — Storage and streaming

1. [DirectStorage Model](../05-storage-io/DIRECTSTORAGE_MODEL.md)
2. [Compression, XBTC, and MDU](../05-storage-io/COMPRESSION_MDU.md)
3. [File-system and High-rate I/O](../05-storage-io/FILESYSTEM_IO_PERFORMANCE.md)
4. [Emulator Storage Architecture](../05-storage-io/EMULATOR_STORAGE_DESIGN.md)
5. [Packaging, XVC, and XBTC](../05-storage-io/PACKAGING_XVC_XBTC.md)
6. [Storage Testing](../05-storage-io/TESTING_STORAGE.md)

## Phase 5 — Ray tracing

Implement base memory, command submission, synchronization, and shader correctness first. Then read:

1. [XDXR API Model](../03-raytracing/XDXR_API_MODEL.md)
2. [BVH Hardware Format](../03-raytracing/BVH_HARDWARE_FORMAT.md)
3. [BVH Build Pipeline](../03-raytracing/BVH_BUILD_PIPELINE.md)
4. [Inline and Standalone Traversal](../03-raytracing/INLINE_TRAVERSAL.md)
5. [Host RT Translation](../03-raytracing/HOST_RT_TRANSLATION.md)
6. [RT Performance and Debugging](../03-raytracing/RT_PERFORMANCE_DEBUGGING.md)

Ray tracing is a memory-correctness problem as much as a shader problem. Invalid BVH memory, scratch aliasing, stale instance data, or missing dependency closure often produces device loss rather than a clean miss.

## Phase 6 — Host upscaling and generated frames

Only after native rendering is correct:

1. [Streamline Architecture](../07-upscaling-framegen/STREAMLINE_ARCHITECTURE.md)
2. [DLSS Super Resolution](../07-upscaling-framegen/DLSS_SR_INTEGRATION.md)
3. [Frame Generation and Multi Frame Generation](../07-upscaling-framegen/FRAME_GENERATION_MFG.md)
4. [Reflex and PCL](../07-upscaling-framegen/REFLEX_PCL.md)
5. [Host Hooking and Security](../07-upscaling-framegen/HOST_HOOKING_SECURITY.md)
6. [Validation Matrix](../07-upscaling-framegen/VALIDATION_MATRIX.md)

Generated frames are never evidence that base rendering, shader translation, memory ordering, or presentation timing is correct.

## Phase 7 — Debugging and validation

1. [PIX Workflows](../06-debugging-validation/PIX_WORKFLOWS.md)
2. [GPU Hangs, HIX, Shader Debugging, and DRED](../06-debugging-validation/GPU_HANG_HIX_DRED.md)
3. [Crash Dumps, Symbols, and Module Provenance](../06-debugging-validation/CRASH_DUMP_SYMBOLS.md)
4. [BVT and Submission Validation](../06-debugging-validation/BVT_SUBMISSION_VALIDATION.md)
5. [Samples for Emulator Tests](../06-debugging-validation/SAMPLES_FOR_EMULATOR_TESTS.md)
6. [Regression Test Strategy](../06-debugging-validation/REGRESSION_TEST_STRATEGY.md)

The final three documents belong to the validation batch currently being completed. Until they are published, use the testing sections in the GPU, shader, storage, runtime, and emulator-design chapters.

## Phase 8 — Integration architecture

1. [Emulator Reference Architecture](../08-emulator-design/EMULATOR_REFERENCE_ARCHITECTURE.md)
2. [Host NVIDIA Mapping](../08-emulator-design/HOST_NVIDIA_MAPPING.md)
3. [Performance Model](../08-emulator-design/PERFORMANCE_MODEL.md)
4. [Implementation Checklist](../08-emulator-design/IMPLEMENTATION_CHECKLIST.md)
5. [Risk Register](../08-emulator-design/RISK_REGISTER.md)

## Implementation-order rule

A practical implementation order is:

1. loader, process model, memory manager, threads, exception plumbing;
2. command queues, fences, virtual-memory mapping, object lifetime;
3. basic buffers, descriptors, root signatures, and compute shader translation;
4. graphics pipeline and texture detiling;
5. presentation and frame pacing;
6. DirectStorage and compression;
7. lifecycle, input, audio, networking, and crash artifacts;
8. ray tracing;
9. optional host upscaling/frame generation;
10. performance optimization and compatibility-specific workarounds.

Do not invert this order. Upscaling, frame generation, ray tracing, or high-end performance work cannot compensate for incorrect memory lifetime, synchronization, shader masks, or storage completion behavior.
