# Consolidated Gap Register

This register separates intentional proprietary unknowns from architectural work still required before a boot-compatible emulator can be built.

## Critical implementation blockers

| Gap | Impact | Required next artifact |
|---|---|---|
| GFX10/Xbox shader ISA bit encodings, hardware-object compression, patch tables, serialized PSO layout | Shader translation cannot be implemented bit-exactly | `SHADER_FORMAT_SPEC.md` with opcode maps, container schemas, vectors, and reverse-engineering protocol |
| D3D12.X binary ABI: IIDs, vtables, method prototypes, structure layouts, enum values, exact errors | Native title code cannot bind/call objects correctly | `D3D12X_ABI_REFERENCE.md` or licensed-header-derived clean-room tables |
| Unified-memory host mechanics: write detection, copy-back, GPU-timeline remapping, aliasing, poisoning | Central memory correctness remains architectural rather than implementable | `UNIFIED_MEMORY_HOST_DESIGN.md` with exact protocols and exact/approximate modes |
| HLE module/import/interface catalog | Loader cannot bind real title imports | versioned `HLE_API_CATALOG` for runtime, input, audio, networking, users, saves, packages |
| Texture swizzle equations and descriptor bit layouts | Texture upload/sampling cannot be byte-exact | `TEXTURE_DESCRIPTOR_FORMATS.md` with equations, metadata planes, descriptors, vectors |
| Native execution safety, safe suspension, sandboxing, coherent register capture | Lifecycle/security architecture unresolved | `NATIVE_EXECUTION_AND_SAFETY.md` |
| XVC mounting, BCPack bitstream, shuffle/fixup algorithms | Normal compressed retail content cannot be ingested directly | `CONTENT_INGESTION_ROADMAP.md` and clean-room/acquisition plan |
| XDXR inline headers, shader identifiers, node/procedural/multibox formats | Complete real-title RT translation blocked | `XDXR_API_AND_CAPTURE_REFERENCE.md` |
| Audio API ownership/version matrix, including XMA/Opus/XAPU/SHAPE roles | Audio compatibility scope unclear | `AUDIO_API_MODEL.md` |

## Important unresolved semantics

- DirectStorage exactly-half auto-submit boundary is documented here as strict-greater-than-half per the corrected working rule, but should still be hardware-validated because platform documentation wording is inconsistent.
- HTile, DCC, CMask, and compression metadata are architecturally documented but not bit-exact.
- Plane compositing color-space behavior needs measurement or licensed confirmation.
- Exact serialized RTPSO provenance and shader-identifier meaning remain unresolved.

## Intentional exclusions

- Xbox Live/multiplayer service implementation is out of scope unless separately specified.
- SDK binaries, proprietary sample code, game assets, and protected text are not included.
- DLSS/Frame Generation remain optional host integrations and are not required for base compatibility.
