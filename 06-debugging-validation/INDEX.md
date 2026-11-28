# Debugging, PIX, GPU Hangs, and Validation

This directory explains the console debugging ecosystem and converts it into practical validation requirements for a host emulator.

## Reading order

1. [PIX Workflows](PIX_WORKFLOWS.md) — timing captures, GPU captures, GPU Trace/SQTT/SPM, counters, CPU/GPU dependency analysis, symbols, and which parts can be reused or must be replaced on host.
2. [GPU Hangs, HIX, Shader Debugging, and DRED](GPU_HANG_HIX_DRED.md) — hang artifacts, command/fence analysis, shader exceptions, live-debugging concepts, device-removal behavior, and host-reproducible subsets.
3. [Crash Dumps, Symbols, and Module Provenance](CRASH_DUMP_SYMBOLS.md) — triage/mini/heap dump behavior, exact binary/PDB matching, symbol bundles, system-module provenance, and emulator crash-artifact design.
4. [BVT and Submission Validation](BVT_SUBMISSION_VALIDATION.md) — package/loader validation facts, `.xbld` provenance implications, certification-inspired integration checks, and unknowns that must not be invented.
5. [Samples for Emulator Tests](SAMPLES_FOR_EMULATOR_TESTS.md) — behavior-first emulator test scenarios across GPU, memory, synchronization, shaders, ray tracing, storage, lifecycle, input, audio, networking, and crash handling.
6. [Regression Test Strategy](REGRESSION_TEST_STRATEGY.md) — the complete unit/golden/differential/integration/performance/stress/fault-injection test pyramid.

## Fundamental rule

Console artifacts such as `.hix` hang dumps, PIX-on-Xbox captures, and hardware counters are evidence formats produced by console hardware and Game OS. A host emulator generally cannot consume them directly. It must instead reproduce the underlying semantics: fence order, command completion, shader numeric behavior, memory protection, crash artifacts, and deterministic diagnostic state.
