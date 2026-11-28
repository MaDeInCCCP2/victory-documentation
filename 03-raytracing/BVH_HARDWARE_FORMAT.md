# Xbox Series X|S BVH hardware format

**Scope.** Hardware-visible node formats, descriptor fields, canonical-build structures, address encoding, alignment, and lifetime rules relevant to reconstructing or translating Xbox Series X|S raytracing acceleration structures.

Confidence tags: **[D]** documented fact, **[S]** sample evidence, **[I]** inference/design interpretation, **[G]** unresolved gap.

---

## 1. Fixed-function intersection unit contract

[D] Every Xbox Series X|S Workgroup Processor (WGP) contains fixed-function BVH intersection logic associated with its texture data blocks (TDs). Each TD performs up to four ray/AABB tests per clock or one ray/triangle test per clock. There are two TDs per WGP.

[D] Documented theoretical peaks:

| Console | ray/AABB tests/s | ray/triangle tests/s |
|---|---:|---:|
| Series S | 125.0 G | 31.26 G |
| Series X | 379.6 G | 94.9 G |

These are peak intersection-unit rates, not achievable end-to-end scene traversal rates.

[D] The shader ISA additions are `image_bvh_intersect_ray` and `image_bvh64_intersect_ray`, differing in address width. The 32-bit form addresses up to 32 GiB because node pointers encode 64-byte units. HLSL exposes the operation as `__XB_BvhIntersectRay`; a helper `__XB_BvhMakeDescriptor` also exists.

[D] Instruction inputs are a BVH descriptor in scalar resource registers plus per-lane node pointer, ray extent, origin, direction, and inverse direction. Outputs are four VGPRs whose interpretation depends on node type and descriptor mode.

[D] There is no cross-lane uniformity requirement for node address or node type. Lanes in one wave can concurrently request triangle, FP16-box, and FP32-box tests. Inactive lanes are largely free; they can be inactive through the exec mask or by using specified NaN/Inf encodings in ray inputs.

[D] Intersection tests use single-precision arithmetic internally and are documented as watertight.

[I] Do not assume host ray hardware reproduces identical edge/tie behavior. A compatibility implementation that depends on exact self-intersection or shared-edge behavior needs a software golden model and differential tests.

---

## 2. BVH descriptor

[D] The BVH descriptor is 128 bits. Its documented layout is:

| Bits | Field | Meaning |
|---:|---|---|
| 39:0 | BVH base address | Base address encoded in 256-byte units; physical base must be 256-byte aligned |
| 54:40 | unused | must be zero |
| 62:55 | box growing amount | unsigned integer number of ULPs added during ray-box tests |
| 63 | box sorting enabled | whether ray/AABB child hits are returned sorted by distance |
| 105:64 | size | number of BVH nodes minus one; used for bounds checking |
| 119:106 | unused | must be zero |
| 120 | triangle return mode | mode 0 triangle id/status; mode 1 barycentric numerator data |
| 122:121 | unused | must be zero |
| 123 | big pages | documented as required to be 1 on Xbox because GPU pages are at least 64 KiB |
| 127:124 | type | must be `0x8` |

[S] The BVHIntrinsic sample independently constructs essentially this descriptor and annotates it as base address in 256-byte units, size in 64-byte units minus one, box-growing ULP count, sorting, triangle-return mode, big-page bit, and type 8. It then passes the descriptor to `__XB_BvhIntersectRay`.

[G] There is a sample/documentation tension: the sample's shader helper accepts a `size` argument and the C++ side appears to pass the resource byte width, while comments describe `BvhSize / 64 - 1`. The canonical hardware document explicitly says node count minus one. Treat the hardware document as normative; do not copy the sample's sizing expression without verifying against a matching GDK/driver. A too-large size may merely weaken bounds checking, which would explain why the sample can appear to work.

[I] For emulation, descriptor decoding should preserve both interpretations in diagnostics but implement the documented node-count-minus-one model first. If a title relies on weak bounds checking, exact failure behavior is already undefined-ish and should not become a compatibility feature unless proven necessary.

---

## 3. Node pointer encoding

[D] A 32-bit node pointer consists of:

- bits 2:0 — node/test type;
- bits 31:3 — node address in 64-byte units relative to the BVH base address.

Thus:

```text
byte_offset_from_bvh_base = (node_pointer >> 3) * 64
node_type                = node_pointer & 7
```

[D] All hardware node types are at least 64-byte aligned. `0xffffffff` is used as the invalid/miss child value in returned child-pointer slots.

Hardware-visible low-bit values:

| Value | Meaning |
|---:|---|
| 0 | test triangle 0 in a triangle node |
| 1 | test triangle 1 |
| 2 | test triangle 2 |
| 3 | test triangle 3 |
| 4 | test four FP16 AABBs |
| 5 | test four FP32 AABBs |
| 6 | reserved at the raw hardware-instruction level |
| 7 | reserved at the raw hardware-instruction level |

[D][S] DevDays 2024 slide 55 labels type 6 as an instance node and type 7 as procedural AABB geometry in the XDXR software node namespace. Older BVHIntrinsic sample code labels 6 reserved and 7 user/reserved. This is not necessarily contradictory: raw hardware does not implement those operations as fused tests, so XDXR traversal software can use otherwise reserved pointer tags for nodes it handles outside the instruction.

[I] Never issue `image_bvh_intersect_ray` semantics for types 6 or 7 in a software reimplementation without first modeling XDXR traversal. Type 6/7 nodes are control/metadata nodes, not direct hardware test primitives.

---

## 4. Hardware node formats

### 4.1 Triangle node — raw hardware format

[D] A triangle node is 64 bytes and stores five FP32 vec3 vertex positions followed by one 32-bit metadata/remap word:

| Byte range | Content |
|---|---|
| 0-11 | V0.xyz |
| 12-23 | V1.xyz |
| 24-35 | V2.xyz |
| 36-47 | V3.xyz |
| 48-59 | V4.xyz |
| 60-63 | triangle id or barycentric remap word |

Raw hardware connectivity is fixed:

1. triangle 0 = `{V0,V1,V2}`;
2. triangle 1 = `{V1,V3,V2}`;
3. triangle 2 = `{V2,V3,V4}`;
4. triangle 3 = `{V2,V4,V0}`.

One instruction tests one selected triangle, not all four. The low bits of the node pointer choose the triangle.

### 4.2 XDXR's two-triangle leaf specialization

[D] The hardware document explicitly notes that XDXR chose to use only two triangles per leaf and store metadata in the remaining entries. The builder document repeats that XDXR leaf nodes contain up to two triangles.

[D] DevDays 2024 slide 54 presents the practical XDXR leaf shape conceptually as four vertex positions plus an 8-bit flags field, a 24-bit geometry index, two triangle indices, and barycentric remap data. This exactly fits 64 bytes when packed as:

- 48 bytes for four `float3` positions;
- 4 bytes containing flags + geometry index;
- 8 bytes for two 32-bit triangle/primitive indices;
- 4 bytes for barycentric remap data.

[I] The most consistent interpretation is:

- XDXR normally uses only hardware triangles 0 and 1, which together cover a pair of triangles sharing an edge in vertices V0-V3;
- the storage formerly needed for V4 becomes metadata;
- the final word remains barycentric remap/control data rather than a simple base triangle id in mode 1;
- “quad” means a paired representation of triangles 0 and 1, not arbitrary use of all four hardware triangles.

[I] Treat this combined layout as high-confidence inference from the hardware document plus DevDays slide, not as a fully public byte-for-byte specification. Do not write a production parser solely from this inference without validation against known-good BVHs.

### 4.3 Triangle return modes

[D] In triangle return mode 0, outputs are:

- `t_num` and `t_denom`; hit distance is their quotient;
- triangle id metadata plus triangle index;
- boolean hit status.

[D] In triangle return mode 1, outputs are:

- `t_num` and `t_denom`;
- `i_num` and `j_num` barycentric numerators, normalized by division by `t_denom`;
- hit status is inferred by comparing `t_num / t_denom` with ray extent rather than returned as a separate boolean.

[D] In mode 1 the last word is used for per-triangle vertex-order remap bits. Each triangle has two two-bit fields selecting which hardware-order vertices the returned I/J barycentric weights are relative to. There are unused/free nibble fields in that word.

[D] Because the triangle-id field is repurposed for remapping in mode 1, applications needing primitive identity must retrieve it from separate metadata. XDXR's leaf metadata supplies primitive indices for this purpose.

[I] For host translation, do not expect Xbox barycentrics to use the same vertex order as the original index buffer unless the remap metadata is applied. A mismatch produces correct hit positions but incorrect interpolated normals/UVs/tangents.

### 4.4 FP16 AABB node

[D] FP16 AABB nodes are 64 bytes:

- bytes 0-15: four 32-bit child node pointers;
- bytes 16-63: four boxes, each min xyz FP16 followed by max xyz FP16, 12 bytes per box.

All four boxes are tested in one instruction.

### 4.5 FP32 AABB node

[D] FP32 AABB nodes are 128 bytes:

- bytes 0-15: four 32-bit child node pointers;
- bytes 16-111: four boxes, each min xyz FP32 followed by max xyz FP32, 24 bytes per box;
- bytes 112-127: 16 bytes free/reserved for implementation use.

### 4.6 Box-hit return data

[D] If sorting is disabled, output lanes/slots correspond to child 0-3 in original order. A hit returns the child pointer; a miss returns `0xffffffff`.

[D] If sorting is enabled, outputs are child pointers ordered closest to farthest. Misses are represented by `0xffffffff` in tail positions.

[D] Sorting distance can stop being discriminating when ray origins are inside multiple boxes: all entry distances may be zero. XFest 2022 uses this to explain why large overlapping instance bounds are especially harmful.

[I] Traversal implementations should not treat sorted order as a proof of scene organization or closest-hit correctness. It is only local child ordering for one node.

---

## 5. Canonical acceleration-structure API structs

The canonical structs are an input abstraction for `BuildRaytracingAccelerationStructureFromCanonicalBVH`; they are **not** identical to final hardware memory layout.

[D] `D3D12XBOX_RAYTRACING_CANONICAL_ACCELERATION_STRUCTURE_NODE` is a tagged union of triangle, FP16 AABB, and FP32 AABB data. Node type constants include triangle, FP16 AABB, FP32 AABB, and quad.

[D] `D3D12XBOX_RAYTRACING_CANONICAL_TRIANGLE_NODE_DATA` contains:

- five vertex positions (`float[5][3]`);
- four primitive indices;
- four pairs of small remap indices;
- a geometry index documented as up to 24 bits.

[D] Canonical FP16/FP32 AABB data contain four child pointers, four child-triangle indices used when children are triangle nodes, and four boxes. The FP32 canonical data additionally contains four `UINT` entries corresponding to unreserved/free space in hardware FP32 nodes.

[D] `BuildRaytracingAccelerationStructureFromCanonicalBVH` accepts a root node, arrays/counts of interior and leaf nodes, a standard build descriptor, and optional postbuild descriptors. The driver lays out the hierarchy in its internal/hardware format and handles auxiliary XDXR structures. The same API is used internally by the CPU BVH builder.

[S] OfflineRT's `bvhtoyxbox.cpp` converts an external hierarchy into these canonical nodes. It demonstrates:

- distinction between single triangle and preformed quad leaf inputs;
- use of `0xff` as an unused primitive/triangle-index sentinel;
- remap values chosen according to triangle rotation;
- FP32 canonical interior nodes even when the source hierarchy is logically BVH2/BVH4;
- validation of leaf counts before submission.

[I] Canonical-build input is the best documented interception point for understanding guest topology. If a title uses this API, an emulator can often reconstruct a semantic tree directly without parsing final XDXR memory. For ordinary driver-built BVHs, canonical nodes are not available unless the emulator separately reconstructs them from geometry inputs.

[G] The canonical enum assigns integer values that do not equal hardware pointer low-bit encodings in an obvious one-to-one way. Treat canonical enum values as API tags only.

---

## 6. Geometry, primitive, quad, and split-triangle identity

[D] Offline statistics define `NumTriangles` as unique source triangles; triangles split by the offline builder still count once. `NumLeaves` counts leaf nodes, while `NumLeafBounds` can exceed it because split triangles can be reachable through multiple parent AABBs.

[D] XDXR leaf nodes store at most two triangles. A ratio of triangles/leaves near 2 indicates good packing; ratios near or below 1 suggest poor quadification, split duplication, disconnected input topology, or unsuitable index ordering.

[D] Geometry index is limited to 24 bits in canonical/XDXR leaf metadata. Primitive indices are 32-bit fields in canonical input, but the final compressed/derived in-memory representation is not fully documented.

[D] Slide evidence refers to a `QUAD_BIT` in leaf flags. Preformed quads can have this bit set. “Late pairing/late quadding” introduced later can share two triangles in one leaf while retaining distinct interior-node references to individual triangles; such leaves do not necessarily use the same flag representation.

[G] Exact bit assignments inside the 8-bit leaf flags, including `QUAD_BIT`, are not given in the inspected documentation.

[I] For semantic reconstruction, key identity should be `(geometry_index, primitive_index, triangle_within_leaf, split/bounds instance)` rather than raw leaf-node address. Node addresses change under compaction, rehydration, updates, and host rebuilding.

---

## 7. Instance and procedural nodes

[D] Raw hardware docs mark node types 6 and 7 reserved. DevDays 2024 slide 55 calls 6 `INSTANCE` and 7 `AABB_GEOMETRY` in XDXR's node-type enum.

[I] This strongly suggests that XDXR traversal software recognizes these child-pointer tags and performs instance transformation or procedural handling outside the fixed-function box/triangle test. The exact memory pointed to by such nodes is implementation-specific.

[G] Missing or undocumented details include:

- instance-node memory layout;
- transform encoding and inverse transpose handling;
- BLAS pointer encoding inside an instance node;
- procedural primitive count/AABB layout and hit metadata;
- multibox structures referenced by the standalone no-multibox header variant;
- root/header/metadata layout preceding or following hardware nodes.

[I] These gaps are the principal reason byte-level reinterpretation of complete Xbox BVHs is not currently a safe general host translation strategy.

---

## 8. Alignment, memory ordering, and lifetime

### Alignment

- **[D]** BVH descriptor base address: 256-byte aligned.
- **[D]** Individual hardware nodes: 64-byte aligned.
- **[D]** Acceleration-structure resource addresses in the standard D3D12 build/copy API: 256-byte aligned.
- **[D]** SBT base addresses: 64-byte aligned; shader-record strides 32-byte aligned.
- **[D]** Instance-desc memory in normal DXR input: 16-byte alignment for individual instance descriptions.

### Lifetime and validity

[D] Offline BVHs are valid only for the GDK version they were built against. A server-side offline build using a different GDK than the runtime/test environment is a documented hang/correctness scenario.

[D] BVH memory, scratch memory, source geometry, index buffers, instance descriptions, SBTs, and referenced BLAS memory must remain live and correctly synchronized for the entire build/traversal lifetime.

[D] Dehydrated BVHs are intentionally incomplete. `QueryBVHStatsCPUX` returns an error for dehydrated or incomplete BVHs, and traversal before rehydration is invalid.

[D] Acceleration-structure destination memory is in `D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE`; build scratch is in unordered-access state. Instance/geometry input memory has normal shader-read state requirements.

[I] In a unified-memory emulator, “the byte pointer exists” is not enough. The implementation must prove that the correct version of the bytes is visible at the correct GPU timeline point. Fault-mediated reconstruction that is a frame late is especially dangerous because a BVH is an interdependent pointer graph, not a texture that can simply be refreshed next frame.

---

## 9. Software decoding sketch for a fallback implementation

[I] If byte-level traversal ever becomes necessary as a fallback, the decoder should be structured conservatively:

1. Validate descriptor base alignment, type nibble, big-page bit, size units, and node alignment.
2. Decode node pointers into `(64-byte node index, type tag)`.
3. For type 0-3, read a 64-byte triangle node and select the hardware triangle. In XDXR mode, expect only TRI0/TRI1 semantics and decode metadata separately.
4. For type 4/5, read child pointers and boxes; apply box-growing/sorting semantics; return invalid for missed children.
5. For type 6/7, stop and invoke a separate XDXR software-node decoder; do not treat them as boxes/triangles.
6. Implement watertight edge/tie behavior using a golden reference such as the BVHIntrinsic software approximation, while remembering the sample itself says it is only approximate.
7. Maintain exact primitive/geometry/remap metadata in parallel rather than overloading final output pointers.

This is a compatibility fallback, not a performance path.

---

## 10. Sample evidence

### BVHIntrinsic

[S] `BVHIntrinsic` demonstrates direct use of `__XB_BvhIntersectRay` and manual stack traversal. Key evidence:

- node pointer conversion uses 64-byte units and low 3 type bits;
- stack depth 28 DWORDs per thread was experimentally sufficient for that content;
- the sample uses wave-sized groupshared stack layout and notes LDS capacity as an occupancy limiter;
- the triangle traversal updates the ray extent to the nearest hit found so far;
- because overlapping AABBs exist, first hit is not automatically closest;
- the voxel scene stores application data in otherwise free child-pointer bits, showing that traversal metadata can be embedded in unused pointer space when a custom format controls the tree;
- the software emulation is explicitly approximate, not a bit-perfect hardware model.

### OfflineRT canonical conversion

[S] OfflineRT demonstrates external hierarchy construction, conversion to canonical nodes, and use of `BuildRaytracingAccelerationStructureFromCanonicalBVH`. This validates the canonical structure as a real interoperable input path rather than dead reference documentation.

---

## 11. Unresolved gaps and acquisition priorities

Highest-value missing/uncertain data:

1. **[G]** `XDXRStandaloneTraverse*.hlsli` implementations, which would reveal exact node/header interpretation and traversal invariants.
2. **[G]** Full XDXR BVH header/root metadata layout.
3. **[G]** Instance-node and procedural-node byte formats.
4. **[G]** Exact leaf flag bits and encoding of triangle/primitive/geometry metadata in final memory for each GDK generation.
5. **[G]** Multibox representation used by offline BVHs.
6. **[G]** Definitive descriptor size-field units and edge behavior across GDK versions.
7. **[G]** Exact changes introduced by post-March-2024 GDK versions.

---

## 12. Primary evidence anchors

- `...\features\graphics\newfeatures\raytracing\rt-hardware-design.md`:
  - lines 18-39 hardware/TD/instructions;
  - lines 41-61 inputs;
  - lines 65-80 descriptor;
  - lines 82-128 node types and triangle connectivity;
  - lines 130-178 triangle returns/remap;
  - lines 180-243 box formats/returns/extra properties.
- `...\gc\reference\graphics\d3d12_xs\structs\d3d12xbox_raytracing_canonical_*` — canonical input structures.
- `...\gc\reference\graphics\d3d12_xs\interfaces\ID3D12GraphicsCommandList4\methods\id3d12graphicscommandlist4_buildraytracingaccelerationstructurefromcanonicalbvh.md` — canonical-build entry point.
- `...\tools\tools-console\shadercompiler\dxc-xbox-intrinsics.md`, Xbox Series X|S Ray Tracing section around lines 1530-1537 — HLSL intrinsics.
- DevDays 2024 `G07.EN_Xbox_Raytracing_Performance.XboxDevDays2024.pptx`, slides 54-55 — practical XDXR leaf shape and node-type namespace.
- `2026.10-GDKX-SamplesOnly\GDKSamples\Graphics\BVHIntrinsic\BVHIntrinsic\Assets\Shaders\Common.hlsli` — sample descriptor, node-pointer, and approximate software implementation.
- `2026.10-GDKX-SamplesOnly\GDKSamples\Graphics\BVHIntrinsic\BVHIntrinsic\readme.md` — traversal behavior and sample caveats.
- `2026.10-GDKX-SamplesOnly\GDKSamples\Graphics\OfflineRT\RTBuilder\External\bvhtoy\bvhtoyxbox.cpp` — canonical conversion evidence.
