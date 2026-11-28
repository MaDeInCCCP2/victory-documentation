# Sample-Inspired Behaviors for Emulator Tests

This document converts the behaviors demonstrated by Xbox console samples into an emulator test catalog. It does not require the reader to possess the samples and does not copy their code. Each entry describes the behavior, what an emulator should test, and the expected observable semantics.

The samples are evidence of what real developers were encouraged to do. They are not themselves a conformance suite. Recreate tests independently whenever possible; use reference hardware only where exact hardware-visible behavior cannot be known or synthesized confidently.

## How to read the priority and evidence labels

Priorities:

- **P0** — bring-up or correctness-critical; failure breaks broad classes of titles.
- **P1** — high-value subsystem coverage; failure affects common engines or important features.
- **P2** — specialized coverage; implement after core compatibility is stable.

Independence labels:

- **[I]** — can be recreated independently as a synthetic emulator test with well-defined expected behavior.
- **[I/R]** — can be recreated independently, but comparison against reference hardware is needed to establish exact timing, numeric, compression, edge-case, or performance behavior.
- **[R]** — reference hardware or a reference-hardware capture is effectively required for a trustworthy golden result.

A test marked **[I]** still benefits from hardware comparison when available. The label means the test is meaningful without it.

---

## 1. Priority map

| Priority | First behaviors to cover |
| --- | --- |
| P0 | basic graphics pipeline, texture upload, compute, fences, command ordering, memory mapping/aliasing, descriptor binding, shader control flow, FIFO DirectStorage completion, lifecycle state machine, exception dispatch |
| P1 | indirect execution, MSAA, dynamic resources, async compute overlap, texture layouts/compression, wave32/wave64 intrinsics, atomics/LDS, frame pacing/present, RT builds/SBT, zlib/DirectStorage batching, suspend/resume invalidation |
| P2 | sampler feedback/PRT streaming, ROV, VRS, mesh-shader amplification, hardware decompression formats, advanced audio offload, DLI cadence, multiplayer session services, hardware data breakpoints |

---

## 2. GPU and presentation behaviors

### 2.1 Static triangle bring-up — P0 [I]

**Inspired behavior:** a static vertex buffer is created, a graphics pipeline is built, one draw writes a triangle, and the result is presented.

**Test:** create the minimum legal device/queue/list/pipeline/resource sequence. Use a fixed color transform and a deterministic viewport. Render one triangle without textures, descriptors beyond the minimum root state, or dynamic allocation.

**Expected semantics:** exactly one triangle appears at predictable clip-space positions; command-list close/execute/reset ordering is legal; the present operation occurs only after rendering dependencies; no validation error, leaked resource, or stale frame occurs on repeated frames.

**Why it matters:** this exercises object creation, root state, command recording, submission, render-target state transitions, and presentation without hiding failure behind complex content.

### 2.2 Textured quad and sampler state — P0 [I]

**Inspired behavior:** a textured quad demonstrates resource creation, upload, shader-resource binding, sampler selection, and filtered sampling.

**Test:** use a small texture with unique colors at texel centers and edges. Sample with point, bilinear, clamp, wrap, border, mip nearest, and mip linear modes. Include odd texture dimensions and mip tails.

**Expected semantics:** sampled output matches a software reference within an explicitly stated tolerance; edge behavior follows sampler mode; mip selection is deterministic; upload is complete before first sample; no stale previous-frame data appears.

### 2.3 Compute on graphics and asynchronous compute queues — P0 [I]

**Inspired behavior:** a Mandelbrot-style compute workload updates a texture from both graphics-queue and compute-queue submissions.

**Test:** write disjoint texel regions from the two queue types, then read back and compare exact values. Repeat with overlapping regions only when a fence or barrier establishes ordering.

**Expected semantics:** independent work may overlap, but all writes are complete before the consumer; same-queue order is deterministic; cross-queue unordered overlap is not treated as ordered; fence waits gate visibility rather than merely sleeping for a fixed time.

### 2.4 Dynamic resource indexing — P1 [I]

**Inspired behavior:** shader-model dynamic resources access `ResourceDescriptorHeap[]` and `SamplerDescriptorHeap[]` directly.

**Test:** bind a table of resources with different sizes/formats and index it using uniform, per-draw, per-pixel, and computed values. Include deliberate null and out-of-range cases in a debug configuration.

**Expected semantics:** the index used by shader logic selects the same resource on the host; updates to heap slots before a draw affect that draw; later overwrites do not retroactively affect earlier completed draws; unsupported or invalid indices fail observably in validation mode.

### 2.5 Instancing and input assembly — P0 [I]

**Inspired behavior:** instanced rendering draws repeated geometry with per-instance data.

**Test:** draw several instances with distinct transforms encoded in instance buffers, plus edge cases: zero instances, one instance, instance stride changes, start-instance offsets, and vertex-buffer frequency mismatches.

**Expected semantics:** instance IDs, vertex IDs, offsets, and input rates are stable; one misconfigured rate does not shift every subsequent vertex; draw arguments remain within buffer bounds.

### 2.6 MSAA modes, sample visualization, and resolve — P1 [I/R]

**Inspired behavior:** aliased geometry is rendered under multiple MSAA modes with zoomed views of resolved colors, nearest samples, a selected sample, and all samples.

**Test:** render high-frequency edges at all supported sample counts. Read back or visualize per-sample values before resolve and compare with resolved output.

**Expected semantics:** sample count and positions match the selected mode; coverage affects only covered samples; resolve uses the correct color/depth semantics; no cross-sample leakage occurs. Exact sample positions and compression interactions may require reference-hardware captures.

### 2.7 Mesh-shader minimal pipeline — P1 [I]

**Inspired behavior:** a minimal mesh-shader pipeline replaces the traditional input-assembler path.

**Test:** emit one meshlet with fixed primitives and compare output against the same geometry rendered conventionally. Vary group/thread IDs, primitive counts, vertex counts, and payload presence.

**Expected semantics:** output primitive/vertex ordering is deterministic; threadgroup limits are enforced; payload data arrives intact; empty groups produce no work; no input-assembler behavior is accidentally assumed.

### 2.8 Amplification culling of meshlets — P2 [I]

**Inspired behavior:** an amplification shader uses meshlet metadata to decide how many mesh-shader groups to launch and passes a payload.

**Test:** supply meshlets with known visibility states and verify dispatch count, payload routing, culled/visible ordering, and empty dispatch behavior.

**Expected semantics:** invisible meshlets produce no downstream work; each launched child receives the intended payload; launch counts cannot exceed declared limits; ordering assumptions are explicit rather than accidental.

### 2.9 ExecuteIndirect direct and GPU-generated arguments — P0/P1 [I]

**Inspired behavior:** many mesh instances are drawn either by individual direct draws or one indirect call; GPU compute can cull instances and compact the indirect argument buffer.

**Test:** compare direct-draw and indirect-draw output. Generate indirect arguments on CPU and GPU, including zero surviving instances, all surviving instances, maximum count, and unaligned or stale arguments in negative tests.

**Expected semantics:** visible output and draw count match the argument buffer; GPU-generated compaction is complete before execution; zero-count commands are legal no-ops; argument memory remains live through completion; corrupted arguments are detected by emulator validation before they create unbounded work.

### 2.10 Indirect signatures with state-changing commands — P1 [I]

**Inspired behavior:** indirect execution is not limited to draws; command signatures can include shader-resource constants and other command types.

**Test:** build one signature at a time and cover draw, indexed draw, dispatch, constant update, root descriptor update, and mixed legal sequences. Measure with stride values equal to, larger than, and invalidly smaller than record size.

**Expected semantics:** records stride correctly; state-changing commands apply at the correct command boundary; unsupported signature combinations are rejected or faithfully emulated, never partially executed.

### 2.11 Rasterizer-order views and order-independent transparency — P2 [I/R]

**Inspired behavior:** raster-order views implement order-independent transparency and are compared with atomic-based blending and sorted alpha blending.

**Test:** render overlapping translucent fragments in controlled orders. Compare ROV output with a mathematically sorted reference for simple cases, then stress interleavings.

**Expected semantics:** ROV critical sections preserve fragment ordering where required; atomic fallback results are consistent; host emulation that serializes more strongly must not change final color. Exact performance characteristics require host measurement, not Xbox assumptions.

### 2.12 Variable-rate shading — P2 [I/R]

**Inspired behavior:** a screen-space shading-rate image reduces invocation rate for expensive pixels and visualizes rate assignment.

**Test:** render a simple scene with different rates per tile or region and count pixel-shader invocations with instrumentation. Verify combiners, shading-rate image values, and clamping.

**Expected semantics:** one invocation writes the correct region of influence; rate transitions occur at documented tile granularity; visual output matches a reference model. Hardware-specific tile sizes and rate support need per-host capability detection.

### 2.13 Pixel binning and coherence-sensitive compute — P2 [I]

**Inspired behavior:** pixels are sorted by IDs so later compute waves process coherent pixel groups.

**Test:** generate keys with a known distribution, run binning, then inspect output ordering and counts. Include duplicate keys, empty bins, maximum bin count, and macro-tile-local mode.

**Expected semantics:** every input pixel appears exactly once in output; counts sum exactly; local mode never crosses macro-tile boundaries; atomics and wave reductions produce deterministic counts regardless of scheduling.

### 2.14 Pipelined postprocess across frames — P1 [I]

**Inspired behavior:** postprocess for one frame overlaps geometry work for the next frame, with present issued from asynchronous compute.

**Test:** record a synthetic dependency graph for two frames. Verify that overlapping regions have no unordered data dependency and that present occurs after the postprocess that produces the presented image.

**Expected semantics:** overlap is permitted only across truly independent resources; fences carry frame identity correctly; no frame token or present is consumed before its dependencies; disabling overlap does not alter final pixel output.

### 2.15 Frame pacing, frame periods, and statistics — P0/P1 [I]

**Inspired behavior:** configurable CPU/GPU workloads show how update, render, graphics, compute, buffer count, frame period, and event offset affect presentation margin.

**Test:** implement deterministic fake workloads and verify the frame scheduler. Cover 30/40/60/120 Hz nominal intervals, late CPU work, late GPU completion, dropped/tearing cases, and frame-period changes.

**Expected semantics:** frame events are monotonic; tokens flow from wait to submission to present; statistics are keyed to the correct frame; old tokens become invalid across lifecycle or mode changes; no hidden unbounded runahead occurs.

### 2.16 Multiple refresh rates and display-plane behavior — P1 [I/R]

**Inspired behavior:** refresh-rate selection demonstrates 30/40/60/120 Hz output, HDR/refresh preference, and hardware compositing concepts.

**Test:** synthetic present calls should cover background plane only, overlay plane only, both planes, omitted plane, scaling rectangles, rotation, colorspace changes, and immediate vs interval-aligned presentation.

**Expected semantics:** omitted planes become transparent for that present; plane ordering and color conversion are deterministic; frames display in submission order per plane. Exact scanout, HDMI mode, VRR, and hardware LUT behavior require reference hardware.

### 2.17 Dynamic resolution feedback loop — P1 [I]

**Inspired behavior:** resolution is modulated in response to recent performance to maintain frame rate.

**Test:** inject controlled GPU delays and verify the feedback loop selects legal render sizes, updates viewport/scissor and postprocess inputs consistently, and does not oscillate unboundedly.

**Expected semantics:** resolution changes occur only at frame boundaries or documented safe points; dependent render targets and descriptors are consistent; statistics used for feedback are correctly frame-aligned.

### 2.18 GPU hang negative scenarios — P0 [I/R]

**Inspired behavior:** a hang testbed demonstrates infinite shader loops, circular fences, unsignaled fences, invalid descriptors, corrupt command buffers, huge direct/indirect workloads, missing scratch, root-signature mismatch, unpaired barriers, memory violations, and a benign false-positive workload.

**Test:** recreate each fault as a small negative test. The emulator should detect, classify, contain, and generate a useful artifact without destabilizing the host GPU.

**Expected semantics:** a truly infinite shader is stopped by the emulator watchdog and classified; fence waits record address/expected/current values; corrupt descriptors are rejected in validation mode or reported as guest faults in hardware-faithful mode; false positives do not terminate emulation. Exact console hang-dump equivalence requires reference artifacts, but behavior classification can be independently tested.

---

## 3. Memory, paging, and synchronization behaviors

### 3.1 Fixed, read-only, shared, and bank-switched memory — P0 [I]

**Inspired behavior:** memory-bank examples allocate at fixed addresses, change protection, rotate banks, and create multiple virtual banks sharing one physical backing location.

**Test:** map two virtual addresses to the same physical page, write through one and read through the other; apply different protections; rotate mapping order; replace one mapping while preserving the other.

**Expected semantics:** aliases observe the same bytes subject to protection; unmapping one alias does not invalidate the other; replacing a mapping does not confuse the physical-page owner; protection faults occur at the correct access time.

### 3.2 Reserved-range substitution — P0 [I]

**Inspired behavior:** a virtual range is reserved ahead of time and later replaced with committed memory having specific graphics accessibility, cache attributes, and page size.

**Test:** reserve/split/replace exact and misaligned ranges. Include graphics and non-graphics intent, 4K/64K/2M granularity, and attempts to replace nonmatching ranges.

**Expected semantics:** exact replacement succeeds; incompatible partial or overlapping replacement fails; graphics-capable reservations occupy GPU-addressable space; final protection/cache state is the replacement state, not stale reservation metadata.

### 3.3 Memory statistics and pressure — P0 [I]

**Inspired behavior:** working-set snapshots are taken before and after operations to measure component memory use.

**Test:** allocate and free objects of known size/page class and compare ledger deltas. Include physical-page allocations, virtual reservations, page tables, file mappings, kernel-object equivalents, and failed allocations.

**Expected semantics:** successful allocations decrease the correct budget; failed allocations do not; destruction returns budget after real dependency retirement; fragmentation can fail contiguous large-page allocation even when total free bytes are sufficient.

### 3.4 Low-memory descriptor/PSO placement — P0 [I]

**Inspired behavior:** console graphics systems require some shader-visible metadata in low 32-bit-addressable memory.

**Test:** allocate descriptor-like and pipeline-state-like memory in the low region until exhaustion, then verify fallback behavior is a correct failure rather than silent high-memory placement.

**Expected semantics:** low-region allocations are inside the required range; exhaustion is reported; descriptors never encode truncated addresses; moving or remapping such memory invalidates dependent objects correctly.

### 3.5 XG-memory-style transient aliasing — P1 [I]

**Inspired behavior:** legacy memory helpers reuse physical pages among temporary resources within a frame and relinquish mappings for reuse.

**Test:** create two transient render-target-like allocations that share backing under explicit producer/consumer ordering. Write A, consume A, retire it, reuse backing as B, and verify B does not observe A except where deliberate aliasing is part of the test.

**Expected semantics:** reuse is legal only after dependency retirement; undefined initial contents are not assumed zero; aliasing barriers produce correct visibility; resource identity is not merely a virtual address.

### 3.6 GPU-timeline page remapping — P0/P1 [I/R]

**Inspired behavior:** partially resident textures and dynamic resources use GPU-timeline copying of page mappings, including incrementing pages, repeated constant pages, null pages, and skipped ranges.

**Test:** build a page pool with uniquely patterned pages. Apply all mapping range kinds and read back through resource views. Repeat with a constant fill page, invalidation, and out-of-order/scattered pages.

**Expected semantics:** map/repeat/unmap/skip behavior is exact; destination offsets advance correctly; TLB/dirty consumers are invalidated before later sampling; source pool lifetime violations are diagnosed. Exact pipeline flush cost and TLB behavior are hardware-specific.

### 3.7 Write-combined and cacheability transitions — P1 [I/R]

**Inspired behavior:** graphics memory can be write-combined, cached, coherent, or GPU-uncached, and conversion is expensive.

**Test:** write through CPU mappings in full-line, partial-line, overlapping, and randomized patterns; consume via emulated GPU; convert cache attributes and repeat.

**Expected semantics:** correct bytes are visible at the synchronization point; ordering does not depend on speculative host caching; conversion has an explicit synchronization/cost marker; partial-write performance warnings do not alter correctness.

### 3.8 Cross-engine fences — P0 [I]

**Inspired behavior:** synchronization examples use graphics, compute, and copy/DMA engines with fences to establish producer/consumer ordering.

**Test:** producer writes a memory pattern on one queue; consumer reads it on another after waiting. Vary same-queue, cross-queue, cross-pipe, and CPU wait paths.

**Expected semantics:** fence signal implies completion of ordered memory effects; wait never passes early; unrelated queues are not serialized accidentally; wait timeout and already-completed paths behave consistently.

### 3.9 Fence memory locations and custom synchronization — P0 [I]

**Inspired behavior:** titles may write synchronization values directly to memory and register custom fence locations for diagnostics.

**Test:** signal 32-bit and 64-bit values into memory, poll them from CPU, and create waits with masks, expected values, timeouts, and deliberately never-signaled values.

**Expected semantics:** value publication is atomic at the required width; wait behavior matches equality/mask semantics; never-signaled waits do not corrupt the emulator scheduler; diagnostic output reports address, expected value, mask, current value, and object/custom name when available.

### 3.10 CPU/GPU command-memory visibility — P0 [I/R]

**Inspired behavior:** command memory can be written while execution is being prepared or even before close/kickoff; writing while the GPU consumes it is a known hang/corruption pattern.

**Test:** write command-like byte patterns into write-combined memory, submit, then mutate before, during, and after execution in separate tests.

**Expected semantics:** legal pre-submission writes are visible exactly once; illegal concurrent mutation is detected in strict mode or reproduces a controlled fault in faithful mode; the emulator never reads beyond the intended command stream because of stale length/cache state.

### 3.11 Enhanced barrier semantics — P0/P1 [I]

**Inspired behavior:** modern titles use sync/access/layout as separate axes rather than a single monolithic resource state.

**Test:** cover shader write to shader read, render-target write to texture read, copy dest to shader read, unordered access to copy source, discard transitions, aliasing transitions, and partial subresource transitions.

**Expected semantics:** dependent reads see complete writes; missing barriers are diagnosed; discard makes previous contents unavailable to logical consumers; compression/layout transitions happen at the correct point; host implementation may serialize more but must not expose stale data.

### 3.12 No implicit submission-boundary synchronization — P0 [I]

**Inspired behavior:** console behavior does not provide the same implicit cross-command-list access guarantees that some desktop assumptions imply.

**Test:** write in one command list and read in the next submitted command list both with and without the correct barrier. Execute as separate submissions and as a batched submission.

**Expected semantics:** correct explicit barriers are required and enforced; adding accidental host synchronization must not hide missing-barrier bugs in validation mode; same-queue ordering alone is not reinterpreted as cache coherence.

---

## 4. Shader and control-flow behaviors

### 4.1 Shader compilation artifacts and reflection — P0 [I]

**Inspired behavior:** shader compilation examples contrast compiler interfaces, embedded/external symbols, hash-derived debug filenames, reflection data, and root signatures.

**Test:** parse shader containers with reflection present, stripped, external, compressed, and malformed. Correlate resource declarations with root-signature slots.

**Expected semantics:** unknown sections never crash the parser; reflection is metadata rather than final machine ABI; hash/debug identity is preserved; missing reflection is a distinct state from empty reflection; malformed offsets are rejected safely.

### 4.2 Compute append/consume particle simulation — P1 [I]

**Inspired behavior:** compute shaders and append buffers implement a particle simulation rendered efficiently.

**Test:** use atomic append/consume counters, randomized lifetimes, overflow/underflow edges, and multiple dispatch rounds. Compare final particle count and sorted output against a CPU oracle.

**Expected semantics:** every append has one unique slot; counter wrap/overflow behavior is explicit; no particles vanish or duplicate under contention; barriers between simulation and render are correct.

### 4.3 Histogram with LDS and atomics — P1 [I]

**Inspired behavior:** an optimized histogram uses groupshared accumulation before global reduction.

**Test:** images with all pixels in one bin, uniform distribution, adversarial bank-conflict patterns, and nonuniform threadgroup sizes. Vary bin count and atomic width.

**Expected semantics:** bin counts sum exactly to pixel count; LDS initialization and barriers are correct; global atomics happen once per group/bin as designed; wave size does not change results.

### 4.4 Single-pass and multi-pass mip generation — P1 [I]

**Inspired behavior:** one implementation generates mips across passes without heavy groupshared use; another uses groupshared memory and wave intrinsics for a single-pass reduction.

**Test:** odd dimensions, power-of-two dimensions, mip tail, sRGB/linear formats, and boundary texels. Compare against a CPU filtering oracle or explicitly defined box filter.

**Expected semantics:** boundary samples are clamped/handled as specified; groupshared reuse is barrier-safe; wave reductions include exactly the active lanes; no uninitialized groupshared data leaks into edge mips.

### 4.5 Wave width reporting and ballots — P0 [I/R]

**Inspired behavior:** mesh and compute samples discuss waves as fixed-size execution units; console shaders can use wave32 or wave64.

**Test:** shaders report lane count/index and write ballots for controlled active masks. Cover full, empty edge, odd/even, low-half-only, high-half-only, and divergent masks.

**Expected semantics:** wave width is the guest width, not the host width; lane numbering is logical and stable; inactive lanes do not contribute; bits beyond the wave width are zero or ignored as specified; wave64 emulation combines halves correctly. Exact hardware masks require reference comparison for edge cases.

### 4.6 Wave reductions, first lane, and cross-half permutes — P0 [I/R]

**Inspired behavior:** performance samples rely on wave intrinsics for reductions, compaction, and packing.

**Test:** implement truth-table microkernels for reduction operations, first-active-lane selection, lane permutes, byte permutes, duplicate destination indices, and inactive lanes. Include lanes 0, 31, 32, and 63.

**Expected semantics:** reductions include only participating active lanes; first-lane selection uses the lowest active logical lane; half-local permutes do not cross halves unless documented as full-wave operations; duplicate/collision behavior is exact or explicitly rejected as unsupported.

### 4.7 Divergent control flow and barriers — P0 [I/R]

**Inspired behavior:** wave utilization and occupancy samples depend on divergence behavior, even when they do not expose it directly.

**Test:** branch by lane index, loop with nonuniform trip counts, early-return subsets, cross-wave producer/consumer groupshared patterns, and barriers inside uniform vs nonuniform control flow.

**Expected semantics:** side effects occur only under the correct active lane mask; reconvergence matches semantics; threadgroup barriers synchronize memory and execution; no host deadlock is introduced by translation; unsupported patterns are rejected instead of transformed unsafely.

### 4.8 Pixel quads, helper lanes, and derivatives — P0/P1 [I/R]

**Inspired behavior:** graphics samples implicitly depend on derivatives for texture sampling, edge detection, and postprocessing.

**Test:** render patterns that make derivative magnitudes obvious at quad boundaries, triangle edges, discarded pixels, and helper-lane positions. Compare derivative-aware wave operations with normal wave operations.

**Expected semantics:** derivatives are quad-local; helper lanes contribute to derivatives but not visible output; lane order within quads is correct; derivative values do not cross unrelated quads.

### 4.9 Numeric exception behavior — P0 [I/R]

**Inspired behavior:** shader debugging examples use floating divide-by-zero and other numeric exceptions to demonstrate live exception detection.

**Test:** execute arithmetic producing NaN, positive/negative infinity, signed zero, divide by zero, overflow, underflow, denormals, invalid conversions, and min/max with NaNs. Compare bit-level outputs.

**Expected semantics:** default masked behavior follows the guest ISA contract; strict/debug mode can trap or log exceptions; host fast-math must not remove NaN checks or reassociate arithmetic; any approximation is documented. Exact transcendental and edge behavior requires hardware goldens.

### 4.10 Meshlet packing and wave utilization — P2 [I]

**Inspired behavior:** instancing packs several partially filled meshlets into one threadgroup to avoid dead lanes.

**Test:** meshlets of sizes 1, 31, 32, 33, 63, 64, 65, and maximum size; verify threadgroup partitioning and output indices.

**Expected semantics:** no input meshlet is dropped or duplicated; packed instances remain independently identifiable; wave-utilization optimization does not alter logical thread IDs or output ordering.

---

## 5. Texture layout, compression, and streaming behaviors

### 5.1 Swizzled texture upload and mip tails — P0 [I/R]

**Inspired behavior:** texture-layout documentation and compression samples rely on console-specific tiling, mip-tail packing, and swizzle selection.

**Test:** generate byte-identifiable texture content. Cover linear and block swizzle families, small/large blocks, mip tails, arrays, cubes, volumes, BC formats, odd sizes, and console-model-specific pipe-XOR variants.

**Expected semantics:** detiled output is bit-exact against the layout oracle; mip order and array-slice order are correct; metadata planes are skipped or interpreted correctly; unknown modes fail loudly. Exact bit interleaving for some modes requires reverse-engineered or hardware-validated constants.

### 5.2 Fast-block BC compression comparison — P2 [I]

**Inspired behavior:** runtime BC1/BC3/BC5 compression is compared with offline compression.

**Test:** use deterministic images and compare runtime compressor output against an independent encoder. This is an asset-pipeline test, not a core emulator compatibility test.

**Expected semantics:** output is deterministic; endpoint/index encoding follows BC format rules; quality differences are measurable. The emulator itself need not implement title content tooling unless it executes such title code.

### 5.3 Hardware texture decompression path — P1 [I/R]

**Inspired behavior:** compressed texture data is decoded by the console memory-decompression hardware and may be swizzled during decompression.

**Test:** if the emulator implements the codec, compare decompressed output bit-for-bit with trusted vectors. If not implemented, verify that requests fail with a clear unsupported-feature diagnostic rather than corrupting memory.

**Expected semantics:** compressed-source alignment, destination size, intermediate size, output swizzle mode, and error behavior are exact. BCPack bitstreams require legitimate reference vectors or hardware comparison; do not invent compatibility from visual similarity.

### 5.4 Texture shuffling for compression ratio — P2 [I]

**Inspired behavior:** BC1/BC3/BC4/BC5 data is deinterleaved in specific ways before zlib compression, then unshuffled after decompression.

**Test:** use position-coded bytes and verify exact permutation/inverse permutation for all documented modes and edge sizes.

**Expected semantics:** byte permutation is exact; grouped/intermediate output is not confused with final texture output; visual inspection is not accepted as proof because plausible images can hide byte-order errors.

### 5.5 Sampler feedback and min-mip streaming — P1 [I/R]

**Inspired behavior:** sampler feedback records which mips/tiles are sampled; a streaming system uses that information plus DirectStorage to make texture tiles resident.

**Test:** move a synthetic camera across a large tiled texture. Record feedback, choose tiles, inject load completion, and sample before/after residency transitions.

**Expected semantics:** feedback corresponds to actual sampled footprint; min-mip fallback behavior is correct when detailed tiles are absent; residency changes are atomic at defined boundaries; DirectStorage completion invalidates texture caches before use. Exact feedback-map granularity requires reference validation.

### 5.6 CMask/HTile visible semantics — P2 [I/R]

**Inspired behavior:** samples decode color and depth compression metadata, prime hierarchical depth, and use compression metadata for optimization.

**Test:** independently test user-visible fast-clear and partial-write semantics: fast clear, partial overwrite, transition to shader read, discard, depth pretest priming, and multisample variants.

**Expected semantics:** unwritten fast-cleared regions read as the clear color; written regions read as written data; transitions never expose garbage as valid color/depth; metadata-specific reads are either faithfully emulated or unsupported. Exact metadata bit encoding requires reference hardware or protected sample-derived vectors and is not required merely for correct final color in most titles.

---

## 6. Raytracing behaviors

### 6.1 Minimal raytracing pipeline and SBT — P1 [I]

**Inspired behavior:** a minimal raytracing example creates a state object, acceleration structures, shader binding table, and dispatch.

**Test:** one triangle, one ray-generation record, one miss record, one hit group. Verify alignment, record stride, payload copying, shader identifier replacement, dispatch dimensions, and zero dimensions.

**Expected semantics:** host SBT handles are freshly generated; guest local record data is preserved; table lifetime extends through dispatch completion; invalid IDs/addresses produce controlled emulator faults rather than wild host GPU behavior; zero dimension launches no rays.

### 6.2 Global/local root arguments and inline comparison — P1 [I]

**Inspired behavior:** a lighting example uses global root arguments plus per-record local data and includes an inline-raytracing variant.

**Test:** identical scene rendered through pipeline shaders and inline traversal. Compare hit/miss, primitive IDs, lighting values, and payload behavior.

**Expected semantics:** local data applies only to the correct shader record; global state remains consistent; inline and pipeline paths agree within explicitly defined numeric tolerance; unsupported Xbox-specific extensions degrade to explicit diagnostics.

### 6.3 Procedural geometry intersection — P1/P2 [I/R]

**Inspired behavior:** procedural geometry demonstrates intersection shaders and triangle floor geometry.

**Test:** axis-aligned boxes, transformed instances, rays inside/outside boxes, edge hits, miss cases, and mixed procedural/triangle scenes.

**Expected semantics:** intersection shader invocation, hit distance, primitive identity, and any-hit/closest-hit flow are correct; procedural primitive flags unsupported by the guest platform are rejected; edge ties are deterministic or documented as implementation-dependent.

### 6.4 Acceleration-structure build flags and sizes — P1 [I]

**Inspired behavior:** a content experiment varies build flags and shows effects on traversal performance and acceleration-structure size.

**Test:** build identical geometry with fast-build/fast-trace/update/compaction variants. Verify prebuild size queries match chosen parameters and that update mode is legal only when allowed.

**Expected semantics:** mismatched prebuild parameters fail validation; build inputs remain live; scratch is unique per concurrent build or correctly synchronized; compaction preserves geometry identity and hit results; illegal refit/update combinations fail cleanly.

### 6.5 Batched BLAS/TLAS builds — P1 [I]

**Inspired behavior:** batched builds overlap many small acceleration-structure builds and can mix BLAS and TLAS work.

**Test:** batch multiple builds with unique scratch, then deliberately overlap scratch in negative validation. Include empty batch, one build, many tiny builds, and mixed update/full builds.

**Expected semantics:** all outputs are independent; ordering/fencing follows the batch contract; scratch overlap is detected; one invalid input does not silently corrupt unrelated outputs.

### 6.6 Offline/serialized RT pipelines — P1/P2 [I/R]

**Inspired behavior:** offline tooling serializes raytracing pipeline state and acceleration structures to reduce runtime compilation and improve BVH quality.

**Test:** represent serialized artifacts as versioned opaque inputs. Test correct version, wrong version, truncated payload, missing semantic metadata, and identifier regeneration.

**Expected semantics:** version mismatch is detected before use; inability to reconstruct semantic shader state is a compatibility error, not silent black screen; serialized host-opaque data is never executed directly as host machine code. Exact proprietary payload interpretation requires reference material and may remain unknown.

### 6.7 Dehydration/rehydration — P2 [I/R]

**Inspired behavior:** compressed or dehydrated BVHs are rehydrated using original vertex/index data, sometimes in-place and sometimes in batches.

**Test:** create a semantic fixture in which vertex data changes before and after rehydration. Cover CPU-visible input, GPU input, in-place operation, missing residency, and batched operation.

**Expected semantics:** output reflects the correct version of geometry; input residency is validated at command recording where required; in-place lifetime does not invalidate readers; rehydration is batched without data races. Exact dehydrated bit format requires reference data.

### 6.8 BVH intrinsic traversal semantics — P1/P2 [R]

**Inspired behavior:** a low-level sample demonstrates direct use of hardware BVH intersection instructions and software reference traversal concepts.

**Test:** if implementing software fallback, compare ray-box ordering, triangle results, barycentrics, instance transforms, edge cases, and lane deactivation against reference captures.

**Expected semantics:** hit/miss and IDs are prioritized over exact internal node ordering; ordering-sensitive any-hit side effects are either reproduced or classified approximate. This area is hardware-format sensitive and generally requires reference hardware or high-quality reference traces.

---

## 7. Storage, DirectStorage, and package streaming behaviors

### 7.1 Minimal DirectStorage load — P0 [I]

**Inspired behavior:** initialize DirectStorage, open a file, enqueue one read, submit, and wait for completion.

**Test:** files of size 0, 1, 15, 16, 4095, 4096, 4097, and several MiB. Use aligned and unaligned offsets.

**Expected semantics:** exact byte ranges land in destination; bytes outside destination are unchanged; completion occurs only after visibility; file close drains outstanding operations; no implicit completion exists before submit.

### 7.2 Status-array batching — P0 [I]

**Inspired behavior:** batches of requests use status entries for CPU polling and error reporting.

**Test:** place status entries at positions not aligned with submission batches; reset/reuse slots; include one failing read among successes.

**Expected semantics:** a status entry completes only after all prior queue entries; `E_PENDING` and final HRESULT semantics are correct; first-failure reporting and reset boundaries are exact; status entries consume queue slots.

### 7.3 Fence and event notification — P0 [I]

**Inspired behavior:** reads can signal an `ID3D12Fence` or set a waitable event.

**Test:** interleave reads, statuses, fence signals, and event entries in one queue. Verify GPU-consumable completion and CPU sleeping behavior separately.

**Expected semantics:** notification ordering is queue-position FIFO; fence values are monotonic; events signal only when their position is reached; notification failure does not rewrite storage read ordering.

### 7.4 Multiple queue priorities — P1 [I/R]

**Inspired behavior:** several queues run at low/normal/high/real-time priority.

**Test:** run long streams on competing queues and measure byte-weighted throughput. Separately test that a blocked queue head does not block unrelated queues.

**Expected semantics:** no cross-queue FIFO is implied; priority affects bandwidth distribution approximately as documented; real-time minimizes latency but does not reorder within the queue. Exact ratios are performance behavior and need host-specific calibration rather than exact console parity.

### 7.5 Cancellation — P0/P1 [I]

**Inspired behavior:** cancellation uses tag masks to cancel pending requests.

**Test:** cancel entries in unsubmitted, submitted, active, decode, writeback, and complete states using deterministic worker gates. Test masks, values, repeated tags, and post-cancellation reuse.

**Expected semantics:** cancellation is best-effort and immediate; completion still occurs in FIFO position; cancellation is not an error; output is unusable/poisoned by contract; resources cannot be reused until completion visibility.

### 7.6 In-memory and file-based decompression — P1 [I/R]

**Inspired behavior:** zlib hardware decompression is demonstrated for file-sourced input and memory-sourced input; software decompression is the fallback elsewhere.

**Test:** generated RFC 1950 zlib vectors: stored, fixed Huffman, dynamic Huffman, long-distance matches, truncated streams, corrupt checksums, and chained output sizes.

**Expected semantics:** valid streams are bit-exact; corrupt streams produce deterministic asynchronous errors; alignment and size rules are enforced; memory queues obey real-time requirements. Hardware-equivalent throughput is not required for correctness.

### 7.7 Recommended streaming pattern — P1 [I]

**Inspired behavior:** maximum performance comes from reuse of queues, moderate-size reads, batched submission, and notifications grouped by asset readiness.

**Test:** compare one notification per request vs per 4/8/16/64 requests, queue reuse vs recreation, and small vs medium reads. This is primarily a performance regression test.

**Expected semantics:** semantic output identical in all modes; queue-slot accounting remains correct; notification overhead is measurable; no unbounded queue growth or memory use occurs.

### 7.8 Intelligent Delivery and streaming installation — P1 [I]

**Inspired behavior:** installation chunks are visualized as they download; features, recipes, tags, language chunks, and hardware-specific chunks select what installs.

**Test:** represent a package as a chunk graph. Exercise launch-set-only start, background installation, language selection, hardware selection, feature install/remove, update-in-progress, and dynamic reordering.

**Expected semantics:** launch requires only launch set; absent nonlaunch files produce correct pending/unavailable status; activating a feature selects exactly its tagged chunks; removal does not remove shared chunks still needed; update chunks are unavailable while being replaced.

### 7.9 Legacy streaming-install behavior — P1 [I]

**Inspired behavior:** older streaming samples expose launch-before-complete installation and progress monitoring.

**Test:** start with only launch content, then make chunks available in controlled order while the title polls file existence/status.

**Expected semantics:** chunk status transitions are monotonic for a given operation; partial files are not exposed as complete; file-open behavior distinguishes absent, pending, and present; background installation continues across focus/lifecycle rules only when platform semantics say so.

---

## 8. Lifecycle, users, and persistence behaviors

### 8.1 PLM event ordering — P0 [I]

**Inspired behavior:** a lifecycle sample logs timestamps, thread IDs, callback names, and state transitions while system experiences are entered and exited.

**Test:** drive running → constrained → running, running → suspending → suspended → resuming → running, and termination paths. Instrument every subsystem callback order.

**Expected semantics:** transitions are ordered and globally consistent; callbacks occur once per transition; constrained is not suspended; no subsystem resumes before the central state permits it; termination can occur without complete cooperative cleanup.

### 8.2 Suspend budget overrun — P0 [I]

**Inspired behavior:** lifecycle guidance warns that excessive suspend work leads to termination.

**Test:** test hook deliberately delays suspend completion beyond the configured budget.

**Expected semantics:** the emulator terminates or force-freezes the guest according to policy, emits a lifecycle-timeout artifact, and does not deadlock indefinitely.

### 8.3 Graphics suspend/resume — P0 [I]

**Inspired behavior:** rendering must be quiesced, frame scheduling invalidated, and frame state re-established after resume.

**Test:** suspend during continuous rendering, presentation, async compute, copy, and fence waits.

**Expected semantics:** graphics calls during suspended state fail or are rejected predictably; pending presentation is flushed or invalidated; old frame tokens/statistics are invalid after resume; new frame intervals/events must be established before successful use.

### 8.4 Time across suspension — P0 [I]

**Inspired behavior:** title-visible timestamp time excludes time spent suspended while wall time continues.

**Test:** suspend for a controlled interval and compare title time, wall time, frame time, and network timeout calculations.

**Expected semantics:** simulation delta does not spike because of suspended time; wall-clock APIs still reflect real elapsed time where appropriate; frame pacing does not continue as though display frames occurred.

### 8.5 Audio, network, input, and user invalidation — P0/P1 [I]

**Inspired behavior:** lifecycle guidance requires endpoints, sockets, sessions, input focus, user pairing, and privileges to be revalidated after resume.

**Test:** suspend while audio is playing, network requests are active, controller input is streaming, and multiple users/controllers are present. Mutate host state during suspension.

**Expected semantics:** stale objects fail cleanly; new objects are created only after reinitialization; input focus loss is visible; user/controller changes are not assumed static; no audio backlog or network replay explosion occurs.

### 8.6 Save continuity and partial writes — P1 [I]

**Inspired behavior:** save samples exercise containers, blobs, file-based saves, local storage, and Win32 file I/O integration.

**Test:** interrupt save operations before, during, and after suspend; write container and file variants; simulate full storage and abrupt termination.

**Expected semantics:** committed state is atomic at the documented granularity; partial writes are detectable; providers are reacquired after resume; scratch storage is not treated as durable; corruption never silently overwrites the last good save.

### 8.7 Quick Resume-style snapshot — P1 [I]

**Inspired behavior:** preserved title images can resume after long real-world intervals, but lifecycle-invalid objects still require reinitialization.

**Test:** serialize memory/object metadata/thread state/time offsets, restore, and verify invalidated object classes. Restore after compatible and incompatible configuration changes.

**Expected semantics:** memory content survives; frame/network/audio/input objects are revalidated; package/build/console identity mismatch invalidates restore or selects compatibility policy; host handles are recreated rather than serialized.

### 8.8 Deep-link activation — P2 [I]

**Inspired behavior:** protocol activation carries URI data directly into a specific game area.

**Test:** cold start, warm start, suspended-title restore, malformed URI, oversized URI, and activation while another modal system UI is active.

**Expected semantics:** activation data is delivered exactly once to the correct instance; malformed data does not crash parsing; cold and warm paths converge on the same game state; lifecycle state determines whether activation is immediate or queued.

---

## 9. Input, audio, and networking behaviors

### 9.1 Gamepad enumeration and timestamped readings — P0/P1 [I]

**Inspired behavior:** input samples enumerate devices, detect connect/disconnect, expose multiple gamepads, buttons, triggers, sticks, motion sensors, vibration, haptics, polling, callbacks, device information, lighting, and timestamps.

**Test:** virtual devices with deterministic reports. Cover connect, disconnect, multiple simultaneous devices, preferred-device fallback, stale device generation, poll mode, callback mode, timestamp ordering, and vibration command acceptance.

**Expected semantics:** readings are immutable timestamped stream positions; disconnect is ordinary and deterministic; first-active-device fallback behaves as documented; stale objects fail; timestamps are monotonic within a device stream.

### 9.2 Sequential input and keyboard/mouse — P1 [I]

**Inspired behavior:** samples demonstrate sequential input history, keyboard/mouse state, relative mouse control, and cursor clipping.

**Test:** inject event sequences with known timestamps and query older/newer positions. Include focus loss, clipped cursor bounds, relative motion overflow, and simultaneous keyboard/gamepad input.

**Expected semantics:** sequential traversal never reorders events; focus loss stops normal foreground input; relative and absolute mouse modes are distinct; input is not unnecessarily quantized to frame boundaries.

### 9.3 Dynamic Latency Input cadence — P2 [I/R]

**Inspired behavior:** the platform predicts title input-read cadence and supplies fresh controller data shortly before reads.

**Test:** fake reads at stable 60/120/125 Hz, inconsistent jitter, too-high cadence, and long pauses. Instrument predicted delivery and confidence state.

**Expected semantics:** stable cadence improves freshness; inconsistent cadence disables prediction; cadence above supported range disables it; disabling is safe and visible. Exact wireless/controller behavior requires hardware.

### 9.4 XAudio-style playback and streaming — P1 [I]

**Inspired behavior:** samples play a WAV file, stream a WAV file, use positional audio, and apply custom effects.

**Test:** short one-shot sound, streaming buffer rotation, underrun, looping, seek, positional attenuation, effect insertion, and abrupt stop.

**Expected semantics:** sample positions are exact; streaming does not reuse a buffer before completion; loop/seek boundaries do not off-by-one; positional parameters are deterministic; underrun behavior is explicit rather than random noise.

### 9.5 Spatial audio static and dynamic sources — P2 [I/R]

**Inspired behavior:** spatial-audio samples use a static bed plus moving dynamic objects with height channels.

**Test:** fixed object positions and scripted movement. Verify object activation, deactivation, endpoint reset, and channel-mask behavior.

**Expected semantics:** objects enter/leave the render pipeline deterministically; position updates occur at defined audio quantum boundaries; no stale dynamic object continues after destruction. Exact perceptual spatialization is host/hardware dependent and should not be a bit-exact compatibility gate.

### 9.6 Hardware-offloaded DSP-style commands — P2 [I/R]

**Inspired behavior:** convolution reverb and FFT operations are submitted to an audio DSP offload API with aligned buffers and asynchronous completion.

**Test:** alignment valid/invalid, output sizes, queued command batches, completion aggregation, disconnect while commands are outstanding, reset/seek transients, and fatal-device recovery.

**Expected semantics:** pointers meet alignment requirements or fail validation; completion occurs once per command; outstanding writes cannot target freed memory; disconnect drains or invalidates safely; response timing may aggregate but ordering remains defined. Exact DSP numeric output requires reference vectors.

### 9.7 Network initialization ordering — P0/P1 [I]

**Inspired behavior:** networking samples demonstrate waiting for platform network initialization before initializing HTTP, WebSocket, QUIC, sockets, security, or middleware.

**Test:** configurable initialization delays. Attempt API use before initialization, during initialization, after initialization, and after suspend resets initialization.

**Expected semantics:** early use fails deterministically; callbacks fire on state transitions; initialization is required again after resume; no arbitrary timeout or crash occurs merely because startup is slow.

### 9.8 HTTP, WebSocket, QUIC, and middleware lifecycle — P1 [I]

**Inspired behavior:** simple HTTP/WebSocket samples, a QUIC echo example, and middleware-integration guidance emphasize correct startup, teardown on suspend, and reinitialization on resume.

**Test:** local loopback fixtures for request/response, echo streams, connection close, certificate/security failure, cancellation, suspend mid-request, and reconnect after resume.

**Expected semantics:** in-flight operations abort or complete according to lifecycle contract; no host network object is reused through a stale guest handle; errors propagate distinctly; teardown does not block the suspend budget.

### 9.9 Multiplayer session scenarios — P2 [I/R]

**Inspired behavior:** end-to-end multiplayer samples cover lobby/game sessions, invites, friends joining, matchmaking tickets, host migration, and gameplay state replication.

**Test:** service-level simulation rather than Internet dependency. Cover create/join/leave, minimum player counts, host departure, migration, invite payload, session visibility, timeout, and service outage.

**Expected semantics:** session state transitions are atomic and observable; host migration selects a consistent member; invites carry durable context; matchmaking cancellation/timeout is deterministic. Full platform service behavior requires service emulation scope decisions and possibly reference traces.

### 9.10 Local network discovery — P2 [I]

**Inspired behavior:** multicast DNS samples register, broadcast, discover, and resolve a local game service.

**Test:** virtual network with multiple services, name collision, interface loss, TTL expiry, and suspend/resume.

**Expected semantics:** discovery results are timestamped and expire; interface changes invalidate or refresh state; duplicate names are handled deterministically; no privileged host network dependency is required for unit tests.

---

## 10. Crash, exception, and diagnostic behaviors

### 10.1 SEH, vectored, C++, and unhandled-filter ordering — P0 [I]

**Inspired behavior:** a basic exception sample contrasts structured exceptions, vectored handlers, C++ exceptions, unhandled filters, and a recommended layered pattern.

**Test:** null write on main thread, null write on worker thread, typed C++ throw, unknown throw, breakpoint, illegal instruction, and continuation vs continued-search filter outcomes.

**Expected semantics:** dispatch order is correct; frame filters receive guest context at the faulting instruction; C++ catching does not suppress SEH paths; unhandled filters chain; unsafe continuation does not silently infinite-loop without diagnostics.

### 10.2 Helper-process crash dump — P0 [I]

**Inspired behavior:** an advanced exception pattern creates shared memory and events early, signals a helper process on crash, writes a dump out-of-process, and then continues normal platform error reporting.

**Test:** crash during normal execution, heap corruption, out-of-memory, and repeated crashes. Verify unique filenames and helper failure fallback.

**Expected semantics:** crash-time path uses preallocated/simple mechanisms; helper writes host/guest context without executing guest code; failure of the helper does not prevent final crash reporting; repeated artifacts do not overwrite each other.

### 10.3 Registered crash attachments — P0/P1 [I]

**Inspired behavior:** titles register files or small memory regions early so they are included with crash reports; files must be flushed/closed before copy.

**Test:** register existing file, missing file, still-open file, memory block, oversized block, and unregister before crash.

**Expected semantics:** early registration succeeds or fails according to contract; missing files at crash time are ignored; open-file behavior matches platform constraints; attachments are captured in crash bundle; PII/sensitive classification metadata is preserved if modeled.

### 10.4 Crash during suspend/resume — P0 [I]

**Inspired behavior:** exception handling during lifecycle transitions must avoid expensive work because the lifecycle budget is limited.

**Test:** inject crash before suspend, during suspend callback, while frozen, and during resume reinitialization.

**Expected semantics:** lifecycle state is recorded in artifact; expensive upload/dump work is suppressed or deferred according to policy; termination timeout still applies; resume never consumes stale pre-crash object state.

### 10.5 Hardware data breakpoints — P2 [I/R]

**Inspired behavior:** data-breakpoint samples use a small number of per-thread hardware debug slots to detect memory reads/writes without normal execution overhead.

**Test:** if implementing debugger compatibility, set breakpoints on guest addresses across thread migration and multiple threads. Exceed available slots and remove/reuse slots.

**Expected semantics:** breakpoint identity is per-thread or system-wide according to the API contract; slot exhaustion fails cleanly; break state includes correct access type and guest PC. Exact host debug-register behavior need not match CPU hardware count if the emulator implements a virtual model.

### 10.6 GPU and CPU crash artifacts — P0/P1 [I]

**Inspired behavior:** hang/crash samples produce artifacts containing enough information for postmortem classification.

**Test:** force controlled CPU exception, emulated GPU fence timeout, descriptor validation failure, command-stream corruption, and shader infinite loop. Inspect artifact completeness.

**Expected semantics:** artifact includes guest time, lifecycle state, thread list, module list, memory-map summary, active queue/fence state, command-range identity, shader identity, and a plaintext first-pass diagnosis. It is versioned and does not require confidential tooling to interpret.

---

## 11. Legacy-sample behaviors that remain important

Some older Xbox One-era samples demonstrate mechanisms that remain conceptually important even when exact hardware support changed. They are useful because titles and engines carried the design patterns forward.

| Legacy behavior | Modern emulator test meaning | Priority/label |
| --- | --- | --- |
| Explicit synchronization across graphics/compute/DMA | Cross-engine fences, memory visibility, wait-chain diagnostics | P0 [I] |
| Dynamic resources and direct CPU writes into graphics-visible memory | Unified-memory visibility, dirty tracking, upload-heap assumptions invalid | P0 [I] |
| Texture streaming with partially resident textures | GPU-timeline page remapping, mip/tile residency, feedback-driven streaming | P1 [I/R] |
| Fast resource binding/fast semantics | Descriptor mutation, shader-visible heap writes, root binding correctness | P1 [I] |
| Build-your-own command bundles | GPU-executable memory, command-buffer corruption classes, no-op packet embedding | P2 [I/R] |
| Memory memcpy/cache experiments | Write-combined versus cached behavior, copy engine versus CPU copies | P1 [I/R] |
| Legacy streaming install | launch-set and background chunk behavior | P1 [I] |

Do not reject a test merely because its originating sample targets an older console generation. Ask whether the title-visible mechanism still exists or whether engines still depend on the same memory and scheduling pattern.

---

## 12. Recommended adoption order

### Stage 1 — correctness kernel

1. Static triangle, textured quad, compute on queues.
2. Memory aliases/reserved ranges/statistics.
3. Fence visibility, cross-engine synchronization, submission-boundary rules.
4. Shader reflection/parser, ballots, reductions, divergence, derivatives.
5. DirectStorage minimal load, FIFO status, cancellation, error propagation.
6. Lifecycle suspend/resume and exception dispatch.

### Stage 2 — common engine features

1. Dynamic resource indexing and descriptor overwrite ordering.
2. ExecuteIndirect with GPU-generated arguments.
3. Texture detiling/mip tails/BC arrays.
4. Frame scheduler, presentation planes, dynamic resolution.
5. Async compute overlap and pipelined postprocess.
6. RT triangle/SBT, local root data, batched builds.
7. Streaming installation and sampler-feedback-driven texture residency.
8. Audio playback, network initialization, input device generations.

### Stage 3 — specialized fidelity

1. MSAA/ROV/VRS/mesh amplification.
2. Wave64 truth tables and numeric exception goldens.
3. Advanced RT rehydration, procedural geometry, offline serialized artifacts.
4. Compression codecs and shuffling.
5. Spatial audio/DSP offload, DLI, multiplayer services.
6. Data breakpoints and exact hardware-derived compression metadata.

This order builds broad correctness before spending effort on behaviors whose reference semantics are expensive to obtain.
