# Xbox Series X|S GPU Architecture (Scarlett / RDNA-family)

Deep-dive for emulator/compatibility-layer developers. Summarized from local NDA corpus; see `EVIDENCE_MAP.md` for exact source paths per claim. Primary source: `2026.10-GDKX-MarkdownDocsOnly/features/graphics/overviews/gpu-overview.md` ("GPU overview" below), plus the ATG 2021 Scarlett deck and DevDays 2024 writeups.

> Confidentiality note: this is a paraphrase/summary, not verbatim documentation. Numbers cited as "theoretical" are hardware-spec figures from the docs, not measured application performance.

## 1. Identity, naming, and positioning

- "Scarlett" is the Xbox Series X|S platform generation. The Series X GPU/SoC is **Anaconda**; the Series S is **Lockhart**. Both share *the same architecture* — Microsoft states the same code runs on both, with only performance-level differences (GPU overview, "Introduction"/Fig.1 discussion).
- The design is AMD RDNA-family hardware described with Microsoft-specific terminology. Microsoft's **WGP** (Work Group Processor) is logically equivalent to **two Xbox One CUs**, i.e. roughly one RDNA "workgroup processor"/dual-CU. SIMD width is 32 lanes natively.
- There is **no ESRAM** on Series X|S (it was already removed on Xbox One X). Watch out: some older cross-gen GDK docs (e.g. `d3d12x-differences-from-pc.md`) still mention ESRAM — that text is Xbox One-era legacy and does not apply to Series X|S.

## 2. Hierarchy and block diagram model

From the GPU overview document (Table 1 terms + Figures 1–2):

```
GPU
└── 2 Shader Engines (SE)                 [Series X: 2 SE = 4 SA total; Series S: 2 SA total]
    └── Shader Array (SA)                 [X: 4, S: 2]
        ├── WGPs (variable count per SA)  [X: 26 total, S: 10 total]
        ├── 1 Primitive Assembler (PA)
        ├── 1 Scan Converter (SC)
        ├── 1 Shader Export (SX)
        └── 2 Render Backends (RB) per SA [X: 8 total, S: 4 total]
```

Pipeline flow (GPU overview, Fig. 2): CP reads commands from DRAM → issues draws to GE (Geometry Engine) or dispatches to SPI → SPI distributes wave work to WGPs → SX gathers exported positions/colors → PA culls/sets up primitives → SC rasterizes in quads → SPI launches PS waves → SX exports pixel data → RBs write color/depth. **All DRAM traffic routes through the L2 cache.** Address translation is done by UTC (Unified Translation Cache) at L2/L1/L0 levels. GDS (64 KB global data share) backs `ds_ordered_count`/ordered-append atomics.

### Per-WGP contents (GPU overview, "Work Group Processor")

| Block | Count/size per WGP |
|---|---|
| SIMD32 units (each with SQ sequencer + ALUs) | 4 |
| TA (texture address) + TD (texture data/filter+format convert) pairs | 2 |
| L0 vector caches (a.k.a. TCP/V cache) | 2 × 16 KB |
| Instruction cache (I$) | 32 KB |
| Scalar constant cache (K$) | 16 KB |
| LDS (local data share) | 128 KB |

LDS note: the docs describe LDS as 128 KB per WGP organized as 32 banks per CU-half (64 banks total), each CU-half accessing its own 32 banks. Occupancy accounting treats it as 64 KB per dual-SIMD CU. TD units also contain the fixed-function **ray intersection engines** (ray-AABB / ray-triangle) used by XDXR; TA issues the BVH memory requests.

## 3. Theoretical performance (GPU overview, Table 2)

| Metric | Series X (Anaconda) | Series S (Lockhart) |
|---|---|---|
| Clock | 1825 MHz | 1563 MHz |
| WGPs | 26 | 10 |
| Vector issue rate | 104 instr/clk | 40 instr/clk |
| FP32 FLOPs | 12.1 TFLOP/s | 4.0 TFLOP/s |
| Primitive rate (post-cull) | 4 prims/clk = 7.3 G/s | 2 prims/clk = 3.1 G/s |
| Vertex rate | 4 verts/clk = 7.3 G/s | 2 verts/clk = 3.1 G/s |
| Ray–AABB test | ~379.6 G/s | ~125.0 G/s |
| Ray–triangle test | ~94.9 G/s | ~31.3 G/s |
| Pixel fill | 58.4 Gpx/s (116.8 with RB+) | 25.0 Gpx/s (50.0 with RB+) |
| HiZ cull rate | 1 tile/clk × 8 DB | 1 tile/clk × 4 DB |
| Z sample cull | 16 samples/clk × 8 DB | 16 samples/clk × 4 DB |
| L1 total | 512 KB (128 KB × 4 SA) | 256 KB (2 SA) |
| L2 | 5 MB | 2 MB |
| Position cache | 64 KB × 4 SX = 256 KB | 64 KB × 2 SX = 128 KB |
| Parameter cache | 1 MB | 512 KB |
| GDS | 64 KB | 64 KB |

Fetch rates per WGP scale with 2 TDs: point/bilinear ≤64bpp 4 threads/clk/TD; bilinear >64bpp or trilinear ≤64bpp 2; trilinear >64bpp 1. `Load()` rates are much higher than sampling rates (16–32 threads/clk/TD depending on component count) — ATG 2021 slide 119: `Load()`/`[]` is up to 4× faster than point sampling for small formats on Scarlett (no difference on Xbox One), because sampling cost scales with VGPRs written and filtering.

Memory subsystem (per console, physical): Series X — 16 GiB GDDR6, 320-bit bus, **20 memory channels, 256-byte interleave**: 10 GiB at 560 GB/s ("GPU optimal") + 6 GiB at 336 GB/s ("standard"). Series S — 10 GiB GDDR6, 128-bit bus, **8 channels**: 8 GiB at 224 GB/s + 2 GiB at 56 GB/s (DevDays 2024 T05 slides 4–6). Title-usable amounts are lower; see `MEMORY_RESIDENCY.md`.

## 4. SIMD execution: waves, registers, occupancy

- **wave32 is native**. wave64 is a compatibility mode where vector ops issue as lower/upper 32-lane halves (GPU overview; ATG slides 120–123). PS/CS launch rate is 1 wave32/clk/SPI vs 0.5 wave64; MS is 0.5/0.25.
- Register file per SIMD: **1024 VGPRs + 2560 SGPRs** (Xbox One: 256/512). Each VGPR = 32 lanes × 32-bit. A wave may use at most 256 VGPRs per thread; allocation granularity is blocks of 8 for wave32, 4 for wave64. **128 SGPRs are statically allocated per wave**, so SGPR count never affects occupancy.
- Occupancy: 4–20 waves/SIMD for wave32, 2–20 for wave64, depending on VGPRs/LDS. Peak thread occupancy per SIMD: 20×32 = 640 threads (wave32) vs 20×64 = 1280 threads (wave64).
- Threadgroup barrier resources: at most **32 multi-wave threadgroups per WGP** (the `s_barrier` resource). A threadgroup of only 2 waves caps at 64 waves/WGP instead of 80.
- Scratch spills are slow; compiler define `__XBOX_PER_THREAD_SCRATCH_SIZE_LIMIT_IN_BYTES=0` turns silent spilling into a compile failure (KB/RDNA2 summary; shader compiler docs).
- **PS input cost**: on Scarlett only the IJ barycentric coordinates are "free" at wave launch. Each additional pair of input VGPRs (system values or user interpolants) steps the PS launch rate down (1–2 SVs = ½ rate, 3–4 = ⅓, …; ATG slides 115–117). `SV_Position.zw` use also disables VRS unless routed via attribute (`__XBOX_SV_POS_ZW_VIA_ATTRIBUTE`).
- CS launch-rate micro-detail: hitting 64 threads launched/clock requires threadgroup size ≥ 128 threads (forces successive waves onto the same WGP) — only relevant for extremely short shaders (ATG slide 125).
- 16-bit math: two fp16 values pack per VGPR; packed V_PK_* ops; dot2-f32-f16 accumulate; conversion instructions are not free (ATG slides 100–107).

## 5. Cache hierarchy and memory model

Cache line is **128 bytes** on all GPU caches (Xbox One: 64). Caches are **physically tagged** on Scarlett (virtually tagged on Xbox One). GPU overview Table 10/Fig. 10 + `gpu-synchronization-scarlett.md`:

| Cache | Size | Location | Notes |
|---|---|---|---|
| L0/TCP/V$ | 16 KB ×2 | per WGP | vector memory (VMEM) accesses; write-through to L1/L2 |
| K$ | 16 KB | per WGP | scalar constant cache, read-only, client of L1 |
| I$ | 32 KB | per WGP | shader instructions, read-only |
| L1 | 128 KB | per SA | **read-only**; line split in two 64-byte sectors with independent valid bits (partial hits) |
| L2 | 5 MB (X) / 2 MB (S) | whole GPU | backing store for everything; contains DCC compressor/decompressor modules; dedicated metadata (LM) region |
| LM (metadata) | 8 KB per texture cache channel | in L2 | DCC keys, CMask, HTile metadata for shader access |
| CB caches | ~51 KB aggregate | 2 per SA | color data + metadata (CMask/DCC/FMask) |
| DB caches | ~43 KB aggregate | 2 per SA | depth/stencil + HTile metadata |

Cache policy control: shader memory instructions carry GLC/SLC/DLC bits encoding L0/L1 policies: HIT_LRU, HIT_EVICT, MISS_EVICT (forced miss — HLSL `globallycoherent` enforces this). Writes: MISS_LRU (write-through, line valid only if fully written) or MISS_EVICT. Unlike Xbox One, Series X|S supports **uncached memory pages** — the access policy is a page-table attribute; uncached requests bypass cache tags entirely (GPU overview, "Memory and Cache").

Coherency consequences (sync doc): L0/L1 must be invalidated on write→read transitions; L2 writeback is deferred as long as possible; CB/DB caches writeback+invalidate when a resource stops using them, and texture copies are worst-case because the copy may or may not use CB/DB. L2 flush is "rarely necessary" on Scarlett, unlike Xbox One. **Range flush is supported in L1/L2** (Xbox One had none).

## 6. Command processor (CP)

GPU overview "Command Processor" + sync doc:

- Command buffers are **PM4 packet streams**. Each `ID3D12GraphicsCommandList` API call is translated by the user-mode driver into PM4 packets. The micro-engine (ME) of CPG/CPC programs hardware registers from the packets.
- **CPF** (fetcher) fetches packets; **CPG** manages **two graphics pipes — one system-reserved, one for titles**; each pipe has a ring-buffer command queue (the "primary ring buffer"). A DIRECT-type `ID3D12CommandQueue` virtualizes the title graphics pipe.
- **CPC** manages **four compute pipes, each with 8 internal hardware queues**, exposed as COMPUTE-type command queues (dispatch-only, no draws). These run in parallel with CPG = "async compute". Series X|S pipe selection details (queue desc struct): pipes 0 and 2 are lower priority, pipes 1 and 3 higher priority; queue indices per pipe: pipe0: 0–5, pipe1: 0–2, pipe2: 0–3, pipe3: 0–3.
- Internal blocks: **PFP** (pre-fetch parser — index buffer fetch, indirect arguments, predication), **ME** (micro-engine — draws/dispatches, flush control, CPDMA slots), **CE** (constant engine — RAM for per-draw constants, copies them to L2 and stalls draws until ready), **CPDMA** (copy engine inside CP, can copy memory↔registers synchronously or asynchronously), MEC (ME for compute). CPG also has an internal DMA engine for register/L2/memory transfers.
- **GPU contexts**: 8 hardware contexts hold graphics register state; 1 reserved for system → **max 7 title contexts in flight**. Any packet that changes graphics register state forces allocation of a fresh context at the next draw; a context is freed only when its draws retire end-of-pipeline. If all 7 are outstanding, the CP stalls at top-of-pipe. This is the "context roll" mechanism — states that roll contexts include PSO input-signature-affecting state (e.g. number of PS inputs) and some global state like stencil reference (DevDays 2024 GR08 "Context rolls"). Sorting draws by PSO `ContextHash` and avoiding redundant state sets is the recommended mitigation.
- Series X|S note: `D3D12XBOX_GRAPHICS_SHADER_LIMITS_DESC::MaxWavesWithLateAllocParameterCache` controls how many VS waves can launch before parameter-cache space physically exists ("late VS alloc").

## 7. Geometry, rasterization, pixel pipeline

- **Geometry Engine (GE)**: fetches indices via dedicated DMA, includes tessellator, reuses up to 30 duplicate vertices. Three pipelines: **Back-Compat**, **Legacy Graphics** (old pipeline on new hardware), **NGG** (Next Generation Geometry). NGG "fast launch" mode bypasses index processing/tessellator — launch rate becomes SPI-bound instead of GE-index-bound; mesh shaders use this mode. NGG always involves the GS hardware stage: "primitive shader" runs as a merged-GS stage. Xbox mesh shader max group size is **256** (PC: 128).
- **PA**: culls zero-area/back-face/small-primitive/frustum, clipping, viewport transform. **Small primitive filter** culls triangles covering no sample point — disabled under conservative rasterization.
- **SC**: rasterizes in supertiles of 4×4 tiles, each tile 8×8 pixels, then 2×2 quads. Crossbar lets any PA feed any SC. Conservative rasterization supported.
- **SPI**: allocates VGPRs/LDS/barriers/scratch, initializes SGPR/VGPR state, launches waves. Can initialize 2 VGPRs/clk for PS launches.
- **SX / parameter cache**: position cache 64 KB per SX; parameter cache 1 MB (X) / 512 KB (S) = 64K float4 entries. VS occupancy limited by whichever fills first: if ≤4 float4 vertex parameters per position, position cache is the limiter; more, the parameter cache limits. Write throughput: 64 DWORDs/clk (X), 32 (S); export 4 (X) / 2 (S) vertices/clk. Exporting more than four float4 from VS makes parameter cache writes a bottleneck (DevDays GR08). Space allocates in multiples of 2 float4s (odd counts waste).
- **DB (depth block)**: hierarchical Z (HiZ) with **HTile** metadata — 32 bits per 8×8-pixel tile encoding zMax/zMin/zRange/zMask (+stencil/VRS variants). zMask encodes number of compressed "Z planes" (see table in `TEXTURE_LAYOUT_COMPRESSION.md`). Early-Z/Late-Z/Re-Z: Early-Z disabled when PS writes SV_Depth/SV_Coverage/SV_StencilRef/UAV, alpha test, alpha-to-coverage, or depth-only-with-full-writemask edge cases; **Re-Z** (test before *and* after shader) is selectable per-shader via `__XBOX_PS_USE_RE_Z` or force-modes via `__XBOX_FORCE_PS_ZORDER_*` / `D3D12XBOX_PIXEL_SHADER_OPTIONS_DESC`. Re-Z locks DB tiles and can bottleneck the DB, but is a net win with async compute soaking idle SIMD time (ATG slides 43–45).
- **CB (color block)**: blending (incl. dual-source), format conversion, MSAA compression (CMask/FMask), fast clear with post-fill, fast-clear-eliminate on read transition. 2x/4x/8x MSAA + EQAA (lossy, up to 16 samples mapped onto fewer stored fragments).
- **RB+**: doubles pixel fill for opaque ≤32bpp writes aligned to 4×2 pixel blocks. Auto-disabled by: `D3D12XBOX_PIPELINE_STATE_FLAG_DISABLE_RB_PLUS`, any MRT >32bpp, blending, sample-rate PS, non-trivially-accepted 4x/8x MSAA, SV_Coverage, Z import, 1x2 VRS (other coarse rates halve RB+ benefit), CMask enabled simultaneously with VRS.
- **DPBB** (deferred primitive batch binning): bins rasterized pixels sharing one PS into screen tiles sized to RB+ cache lines, reducing memory re-access and DCC recompression. Tunable via `D3D12XBOXInitializeDefaultDpbbState` + per-draw state (ATG slide 91 gives recommended depth-only-pass settings).

## 8. Compression metadata hardware (summary; details in TEXTURE_LAYOUT_COMPRESSION.md)

- **DCC** (delta color compression): lossless; 8-bit key per 256-byte surface block (= one CB color-cache line), block split into 4×64-byte sectors, key bits encode sector-run compression; fast-clear states have special key codes. Scarlett enhancements: L2-resident compressor/decompressor, texture-compatible compressed reads (max compressed block 128 B in TC mode), DCC on swap chains scanned out directly, overwrite combiner tracks full-block overwrites, dedicated L2 metadata cache. DCC and CMask are mutually exclusive.
- **CMask**: 4-bit nibble per 8×8 tile — fast-clear bits + FMask bitplane count (MSAA) or per-subtile fast clear (non-MSAA); some encodings repurposed for VRS hint export on Scarlett.
- **HTile**: per-8×8-tile depth compression metadata with z-plane compression, stencil and VRS encoding variants.

## 9. Feature inventory relevant to emulation

Hardware raytracing (XDXR; TA/TD intersection engines), VRS tier 1+2 (shading-rate image transcoded into HTile by CP microcode!), mesh shaders/NGG fast launch, sampler feedback (SFS), BCPack/rANS + zlib hardware decompression units (2 parallel units, combined write >6 GB/s, driven via DirectStorage), two title display planes with independent resolution/color space/refresh composited in linear space by display HW, HDMI 2.1 (4K@120, VRR, ALLM), R9G9B9E5_SHAREDEXP as writeable RT/UAV format (RB+-eligible), DPP (data-parallel cross-lane ops in 8/16-thread groups), wave intrinsics.

## 10. Emulator-relevant takeaways

1. Nothing in the shader-visible programming model *requires* you to reproduce WGP/SIMD/cache structure — but **performance-affecting title decisions** (wave32 vs wave64 codepaths, VGPR budgets baked into compiled shaders, occupancy assumptions) are baked into title content, so the host must tolerate worst-case register pressure.
2. The pieces that *are* semantic (must be modeled): PM4-level synchronization *concepts* as exposed through the API (fences, partial flushes, barrier actions), GPU page tables/page mappings, swizzle layouts, compression-metadata *lifecycle* (fast clear eliminates, decompress transitions) insofar as titles observe them through reads, display-plane compositing rules, and frame pacing.
3. Pieces that are pure performance artifacts (can be ignored for correctness): context rolls, RB+, DPBB, cache policies/GLC bits, parameter/position cache pressure, occupancy — except that titles measure GPU time via `GetFrameStatisticsX` and adapt (dynamic resolution!), so timing feedback cannot be wholly fabricated without behavioral side effects.
4. The CP's split into graphics/compute pipes with hardware queues explains the API surface: one graphics queue, multiple compute queues with pipe/index selection, dispatch-only compute queues, DMA command lists.
