# Xbox Series X|S Emulator Development Documentation

This repository contains self-contained architectural and validation documentation for implementing an Xbox Series X|S compatibility layer or emulator. It is not yet a complete bit-level ABI/ISA/format specification; mandatory proprietary or unresolved formats are explicitly marked as gaps.

The documents are organized by subsystem:

- [Cross-domain Reading Order](00-overview/READING_ORDER.md)
- [Gap Register](99-gaps/GAP_REGISTER.md)
- [GPU, D3D12.X, Memory, and Textures](01-gpu-d3d12x/INDEX.md)
- [Shader Compilation, RDNA2 ISA, and Translation](02-shaders/INDEX.md)
- [Xbox Ray Tracing, XDXR, and BVH](03-raytracing/INDEX.md)
- [System Runtime, Loader, Lifecycle, Input, Audio, and Networking](04-system-runtime/INDEX.md)
- [Storage, DirectStorage, Compression, and File I/O](05-storage-io/INDEX.md)
- [Debugging, PIX, GPU Hangs, and Validation](06-debugging-validation/INDEX.md)
- [DLSS, Streamline, Frame Generation, and Reflex](07-upscaling-framegen/INDEX.md)
- [Emulator Architecture and Implementation Design](08-emulator-design/INDEX.md)

The main shader/compiler, system-runtime, debugging, and validation documents are included. Some proprietary byte-level formats and hardware implementation details remain explicitly marked as uncertain where independent verification is required.

The documents are written as implementation-oriented technical summaries. They do not include SDK binaries, sample code, game assets, or external proprietary files.

## Reading order

1. Start with `00-overview/READING_ORDER.md`, then use `08-emulator-design/EMULATOR_REFERENCE_ARCHITECTURE.md` for the overall design.
2. Read `08-emulator-design/CORRECTNESS_INVARIANTS.md` before implementing memory, descriptor, fence, or shader translation logic.
3. Use `01-gpu-d3d12x` for graphics and memory behavior.
4. Use `02-shaders` before implementing shader decoding or translation.
5. Use `04-system-runtime` for CPU, memory, loader, lifecycle, input, audio, and networking behavior.
6. Use `05-storage-io` for streaming and compression.
7. Use `03-raytracing` only after the base GPU/memory/shader model is understood.
8. Use `07-upscaling-framegen` for host-side NVIDIA integration.
9. Use `06-debugging-validation` when building the test and diagnostics pipeline.
