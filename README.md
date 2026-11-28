# Xbox Series X|S Emulator Development Documentation

This repository contains a first batch of self-contained technical documentation for implementing an Xbox Series X|S compatibility layer or emulator.

The documents are organized by subsystem:

- [GPU, D3D12.X, Memory, and Textures](01-gpu-d3d12x/INDEX.md)
- [Xbox Ray Tracing, XDXR, and BVH](03-raytracing/INDEX.md)
- [Storage, DirectStorage, Compression, and File I/O](05-storage-io/INDEX.md)
- [Debugging, PIX, GPU Hangs, and Validation](06-debugging-validation/INDEX.md)
- [DLSS, Streamline, Frame Generation, and Reflex](07-upscaling-framegen/INDEX.md)
- [Emulator Architecture and Implementation Design](08-emulator-design/INDEX.md)

This is a partial first publication batch. Some planned domains are not yet included, especially shader compilation, system runtime/loader/lifecycle, and the remaining GPU/raytracing/debugging chapters.

The documents are written as implementation-oriented technical summaries. They do not include SDK binaries, sample code, game assets, or external proprietary files.

## Reading order

1. Start with `08-emulator-design/EMULATOR_REFERENCE_ARCHITECTURE.md` for the overall design.
2. Read `08-emulator-design/CORRECTNESS_INVARIANTS.md` before implementing memory, descriptor, fence, or shader translation logic.
3. Use `01-gpu-d3d12x` for graphics and memory behavior.
4. Use `05-storage-io` for streaming and compression.
5. Use `03-raytracing` only after the base GPU/memory/shader model is understood.
6. Use `07-upscaling-framegen` for host-side NVIDIA integration.
7. Use `06-debugging-validation` when building the test and diagnostics pipeline.
