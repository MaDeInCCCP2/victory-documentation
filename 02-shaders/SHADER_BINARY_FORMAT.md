# Xbox Shader Binary Format and Pipeline Artifacts

## 1. Purpose and confidence model

This document describes how an emulator should understand compiled Xbox shader artifacts. Because low-level platform container details are not fully public, statements are tagged:

- **[Documented]** behavior exposed through tooling interfaces, compiler workflows, or observable documented structures.
- **[Strong inference]** behavior implied by those interfaces and compiler/pipeline interactions.
- **[Unknown / implementation-defined]** layout or semantics that must not be hard-coded without independent verification.

A production emulator should implement probing, versioning, and defensive parsing rather than assuming a fixed proprietary layout.

## 2. Container-level structure

The normal compiled shader object uses a DirectX container format descended from the DXBC container family. At a high level it is a tagged-part container:

```text
container header
  magic / version / total size / part count / integrity or hash data
  part offset table

part 0
  four-character tag
  byte length
  payload

part 1
  four-character tag
  byte length
  payload
...
```

**[Documented]** Standard DXIL-era containers can contain parts such as:

- DXIL program bitcode;
- input/output/patch signatures;
- reflection data;
- root-signature data;
- shader hash data;
- validation or feature information;
- embedded debug data and debug-file names;
- private or platform-specific data.

Common tags encountered in DXIL-era tooling include `DXIL`, `RTS0`, `STAT`, `HASH`, `ISG1`, `OSG1`, `PSG1`, `SFI0`, `ILDB`, `ILDN`, `PRIV`, `RDAT`, and validation-related tags. Exact presence depends on profile, compiler options, library versus non-library compilation, and stripping options.

An emulator parser should not rely on part ordering. It should scan the part table, validate all offsets and sizes against the total container size, tolerate unknown tags, and preserve unknown payloads in case later tooling can interpret them.

## 3. Xbox hardware shader objects

**[Documented]** Xbox shader containers can expose one or more hardware shader stages through platform container-query interfaces. Tooling can load a compiled program, count hardware shaders, and obtain for each stage:

- a stage name;
- machine-code bytes;
- platform-specific debug information;
- statistics such as register counts, occupancy, wave width, LDS size, and scratch size.

Therefore the emulator’s correct input is generally an extracted **hardware shader object**, not the outer container and not necessarily the DXIL part.

**[Strong inference]** Hardware shader objects are stored in private or platform-specific container parts, possibly in compressed form. Compression is consistent with compiler options that enable or disable compressed precompiled shader objects. The compression format and object envelope are implementation-defined.

**[Unknown / implementation-defined]** Do not assume:

- one hardware stage per logical shader;
- one contiguous uncompressed code blob at a fixed offset;
- that the first bytes of the container are executable machine code;
- that all stages share the same compression or metadata format;
- that a stage name alone fully identifies the variant.

## 4. Compression

**[Documented]** Precompiled shader objects may be compressed before being embedded in the output container. There is a compiler control to disable compression. This is meaningful for size/performance tradeoffs and for low-level inspection.

**[Strong inference]** Compression is per shader object or per embedded hardware-stage object rather than necessarily a compression layer around the entire outer container. Tooling that returns code probably decompresses as part of object extraction.

For an emulator:

1. Prefer an extraction path that yields decompressed machine-code bytes when legitimate tooling or metadata is available.
2. If manually reverse engineering, first establish the compression envelope using known inputs and multiple shader sizes; do not confuse compressed bytes with ISA bytes.
3. Treat compression version as part of the shader artifact identity.
4. Never silently ignore trailing compressed metadata; it may contain register usage, patch tables, or relocation-like data needed for correct execution.

## 5. Shader hashes

**[Documented]** Shader hashes are 16 bytes. Two hash modes are relevant:

- **Binary hash**: identical compiled outputs have identical hashes.
- **Source hash**: incorporates source and compilation identity in addition to output behavior, so different source/options can yield different hashes even for similar machine code.

The hash can appear:

- as a shader-hash container part;
- inside shader debug data;
- as a generated debug-artifact filename;
- in identifying information encoded near the start of final shader machine code.

The initial machine-code encoding is intentionally nonsemantic or implemented using nonfunctional/no-op encodings so execution is unaffected. **The exact bit-level payload encoding is implementation-defined and should not be guessed.**

Emulator use cases:

- deduplicating translation work;
- locating external debug data;
- matching a runtime shader to an offline artifact;
- detecting whether two pipeline variants truly contain identical machine code.

Caveat: a hash collision is theoretically possible, and hash mode matters. For a correctness-critical cache, compare either full bytes or a stronger independently computed digest after extraction.

## 6. Reflection, signatures, and root signatures

**[Documented]** Reflection data is normally embedded unless stripped or written externally. It exposes resource bindings, constant-buffer layouts, input/output parameters, and related metadata. It can be omitted with stripping flags and saved to an external file.

**[Documented]** Root-signature data is also normally embedded unless stripped or written externally. The root signature in the object is significant because offline hardware compilation uses it as the ABI for resource materialization.

Input/output signatures describe stage interfaces, but final machine code may implement them through packing, conversion, removal, or specialized hardware-stage routing. Reflection therefore remains semantic metadata, not a literal machine-layout description.

An emulator should use these data for:

- building resource-binding maps;
- identifying vertex input and pixel input slots;
- debugging interface mismatches;
- reconstructing constant-buffer member layouts for inspection;
- validating root-signature compatibility.

Do not use reflection alone to infer final scalar-register positions. Those positions come from the backend ABI and pipeline-state context.

## 7. Debug data and PDB concepts

**[Documented]** Shader debug data exists in at least two broad forms:

- **Full debug data**: large, slow to produce, generally undesirable for shipping game memory.
- **Slim debug data**: much smaller; essentially contains source and compilation settings. Full instruction-level debug information can be regenerated by recompiling with the same compiler version and effective options.

Debug data can be embedded or external. External data can use a manually chosen filename or a hash-derived filename. Captures can embed or reference these artifacts.

A slim artifact is not a conventional complete machine-level symbol file. It is better understood as a reproducibility capsule: source plus compiler identity/options. That means exact compiler version is semantically important.

For emulation, preserve all of the following if available:

- shader hash;
- compiler version;
- original command-line/options;
- HLSL source text and include state;
- source-to-DXIL and DXIL-to-machine-code mappings;
- external filenames or hash-based names;
- compression and stripping choices.

## 8. Hardware-stage statistics

**[Documented]** Hardware shader metadata can expose:

- number of vector GPRs and scalar GPRs;
- wave size;
- occupancy;
- threadgroup wave count;
- LDS allocation;
- per-lane scratch allocation;
- shared/extended register-allocation details on supported targets;
- user versus system/PPI scalar-register allocation details;
- GPU saturation and SIMD/CU occupancy estimates;
- utilization estimates for scalar work, vector ALU, memory, LDS atomics, export, branch, and instruction issue;
- scalar/vector memory operation counts;
- instruction counts by class and execution-rate category.

Instruction statistics may distinguish whole-program counts from unconditional, conditional, in-loop, shortest-path, and longest-path counts. Rate classes can distinguish full-rate operations from half-rate, quarter-rate, eighth-rate, and sixteenth-rate operations. Memory statistics can separately describe scalar memory, vector memory, buffer/image operations, LDS/GDS, export, branch, barrier, wait-counter, message, and control operations.

These fields are important because they tell the emulator whether the original shader was memory-backed, whether it used wave32/wave64, and how the compiler expected it to occupy the GPU. They are also useful validation signals: a translator producing wildly different register or memory behavior than the original may have introduced overhead.

Statistics are descriptive, not executable semantics. Do not require exact equality after host translation; use them as diagnostics. A host backend has different registers, scheduling hardware, and memory ordering costs, so exact numerical parity is neither expected nor desirable.

## 9. Parameter patching and pipeline-dependent code modification

**[Documented]** A compiler feature can record the locations of vertex-shader parameter export instructions. When paired with a compatible pipeline-state flag, unused vertex outputs can be deleted when the vertex and pixel stages are combined. This proves that at least one supported path exists for pipeline-dependent modification of final shader instructions.

**[Strong inference]** Such deletion is implemented by metadata tables plus instruction patching/replacement rather than by full recompilation. The table format, replacement encoding, and interaction with compressed objects are implementation-defined.

More generally, pipeline creation can adjust shader behavior for:

- input/output packing;
- unused parameter deletion;
- stage coupling;
- stream-output requirements;
- primitive topology and geometry processing;
- root-signature ABI;
- fetch/vertex-input generation;
- platform feature flags.

An emulator must apply the same logical resolution before translation. If actual patch bytes cannot be interpreted, correct emulation may require reproducing their effect semantically in the IR rather than copying the patch mechanism literally.

## 10. Serialized pipeline-state artifacts

**[Documented]** A pipeline-state artifact can be serialized offline and deserialized at runtime. Such artifacts can include final machine code, fixed-function state, metadata, integrity checks, and version data. Runtime deserialization is much cheaper than creation because it should not compile shaders.

Important properties:

- serialized output is tied to the generating compiler/runtime generation;
- instructions may have strict alignment and memory-placement requirements;
- output may be de-duplicated across many pipeline combinations;
- artifacts can contain minimal shader data because DXIL, reflection, root signatures, and debug names have been stripped;
- derived pipeline states can cheaply express supported fixed-function variations without recompiling or patching shaders.

**[Unknown / implementation-defined]** The byte layout of serialized pipeline-state packets, internal metadata records, CRC placement, and hardware-state encoding is proprietary/versioned. An emulator should not depend on bit-for-bit interpretation unless it has performed format validation across versions. It is safer to capture the runtime effect of deserialization: final state objects, code addresses, shader stage associations, and resource binding layout.

## 11. Recommended emulator parser design

Implement four independent layers:

### Layer A: outer-container parser

- validate magic/version/size/part count;
- parse part table defensively;
- extract standard parts;
- preserve unknown/private parts;
- compute independent digests.

### Layer B: hardware object extractor

- use documented metadata where possible;
- detect compression;
- recover stage name and machine-code byte range;
- extract stats/debug references;
- reject malformed length/alignment combinations.

### Layer C: semantic metadata binder

- connect stage objects to logical stages;
- recover root signature and signatures;
- connect reflection resources to root parameters;
- attach compiler hash/PDB identity;
- record wave width, LDS, scratch, and register usage.

### Layer D: pipeline resolver

- incorporate actual root signature and pipeline-state flags;
- identify hardware-stage routing;
- apply or emulate parameter patching;
- resolve pipeline-dependent variants;
- produce the final translation key.

The output of layer D is what should enter ISA translation.

## 12. Red flags in reverse engineering

Treat the following as signs that parsing is wrong:

- machine-code bytes do not begin with plausible instruction encodings;
- decode fails on a large fraction of words;
- stage names or statistics contradict observed code;
- code size is nonzero but mostly entropy-like, suggesting compression/encryption rather than ISA;
- multiple stages hash identically even though statistics differ;
- reflection resources do not correspond to memory/scalar setup instructions;
- patch offsets point outside the machine-code region;
- code alignment violates the platform’s executable alignment requirements.

A robust emulator should log these conditions and fall back to conservative capture-time inspection rather than silently translating garbage.
