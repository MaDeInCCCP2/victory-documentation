# Texture Layout, Swizzling, and Compression Metadata (Scarlett)

For emulator detiling/texture-upload implementation. Sources: `features/graphics/scarlett-tex-layouts.md`, `overviews/gpu-overview.md` (DCC/HTile), `overviews/cmask-decoding.md`, `directx/color-and-depth-compression.md`, xg_xs reference, XBTC docs, ATG 2021 slides 128–131 + DevDays T05 slides 21–26. Exact citations in `EVIDENCE_MAP.md`.

## 1. Swizzle modes — the 32-mode system

Scarlett tiling is **completely different** from Xbox One tile modes — other than linear, no shared patterns exist (scarlett-tex-layouts.md). Each resource selects one of 32 modes encoded as `XG_SWIZZLE_MODE` (xg_xs reference). Name anatomy: `{BLOCK}_{MICROTILE}[_{PIPEXOR}]`:

1. **Block size**: `LINEAR`, `256B`, `4KB`, `64KB`, or `VAR` (variable: 512 KB on Anaconda, 128 KB on Lockhart; VAR modes exist in the enum but are marked **"not yet supported"** in the xg_xs reference and are not driver-selected). Block size is in **bytes**, not texels — bigger texel formats mean fewer texels per block (inversion of the Xbox One 8×8-element rule).
2. **Microtiling pattern**: `S` (D3D12-standard-style), `D` (native Scarlett), `Z` (depth-optimized), `R` (rendertarget-optimized). S and D identical for some element sizes. Patterns differ between 2D and 3D textures and per element size.
3. **Pipe XOR**: none, `X` (pipe swizzle spanning multiple blocks), `T` (pipe swizzle confined within each block). **All X/T modes are hardware-configuration-specific — different layouts on Anaconda vs Lockhart.** ATG slide 128 is explicit: *"Don't ship textures in these formats!"* unless deliberately console-specific.

The full 32-mode table with usage/RTV/DSV/3D permissions is in `scarlett-tex-layouts.md` — essential rows:

| Mode | Role |
|---|---|
| `LINEAR` | all 1D textures; non-MSAA RTV allowed; 3D allowed; 256 B row-pitch alignment |
| `4KB_S` | **default for ordinary textures**; 3D allowed |
| `64KB_D` | default for tiled (reserved/sparse) resources |
| `64KB_R_X` | **default for render targets and UAVs; required for MSAA render targets** |
| `64KB_Z_X` | **required for depth-stencil targets and FMASK metadata surfaces**; also the *only* DSV-allowed mode |
| `256B_S/D` | small-tile modes; strong for post-process UAV access (see §6) |
| `*_T` (64KB only) | within-block pipe XOR — portable-ish alternative to `_X` |

Driver selection evolves: October 2023 GDK changed non-RT 3D textures from `SW_64KB_R_X` to `SW_4KB_S` (memory savings 25–300 MB across six games, better 3D locality). `XGSuggestSwizzleMode` (Oct 2023) and `XGComputeOptimalSwizzleMode`/`XGComputeOptimalDepthStencilSwizzleMode` expose driver logic, with `OPTIMIZE_FOR_PERFORMANCE` vs `OPTIMIZE_FOR_MEMORY_FOOTPRINT` flags. **Emulator implication: titles increasingly do not choose modes manually — you must implement the same selection logic inputs (dimension/format/width/height/depth/sample count/bind flags) or parse the resulting layout from XG-computed data.**

## 2. Mipmap memory layout (reversed order!)

Scarlett-specific layout rules (scarlett-tex-layouts.md):

- **Mip levels are stored smallest-first**: the mip tail (all mips smaller than one block, packed together, 256 B-aligned) sits at **offset 0**, followed by progressively larger mips; mip 0 is at the *highest* offset. Opposite of Xbox One-era intuition and of PC tiled-layout intuition.
- Block-mode padding: each mip level's width/height/depth is padded to the block dimensions for its swizzle mode, so mip offsets are block-aligned. BC formats: one "texel element" = one 4×4 compression block.
- Linear/256B modes: mips are 256 B-aligned; linear forces padding height/depth = 1.
- **Arrays are arrays of mip chains**: all mips of slice 0, then all mips of slice 1 (Xbox One stored mip-major arrays of slices). Cube maps = arrays with slice count multiple of 6.
- **3D/volume textures are inherently 3D-swizzled**; block dimensions are 3D regions. Individual mip levels of a mipmapped volume may be **non-contiguous** — split across block-aligned "slices". Volumes can't be arrayed.

### XG layout structures (what offline tools compute)

`XGTextureAddressComputer` produces `XG_RESOURCE_LAYOUT` → up to 4 `XG_PLANE_LAYOUT` → per-mip `XG_MIPLEVEL_LAYOUT`:
- Resource: `SizeBytes`, `BaseAlignmentBytes` (max over planes), `MipLevels`.
- Plane: `Usage` ∈ {DEFAULT, DEPTH, STENCIL, HTILE, FMASK, CMASK, DELTA_COLOR_COMPRESSION, LUMA, CHROMA}, `SizeBytes`, `SliceSizeBytes` (one mip chain = one array slice), `StandardMipCount`, `MipTailMipCount`.
- Mip: `SizeBytes` (per slice), `OffsetBytes` (from mip-chain base; slice n offset = OffsetBytes + SliceSizeBytes × n), `Slice2DSizeBytes`, padded dimensions, `IsMipTail`.
- Volume mips: per-depth-slice ranges computed via `SliceSizeBytes × depthSlice + OffsetBytes`, runs of `SliceSizeBytes × SliceDepthElements`.

**Memory-footprint mechanics** (DevDays T05 slides 22–24): for 64KB-block modes any mip >32 KB (half block) escapes the mip tail; the mip-tail slot-0 allocation granularity differs (32 KB vs 2 KB for 4 KB modes). Worked example: a 48 KiB mip0 texture costs 128 KiB total in `64KB_R_X` (50% waste) vs 68 KiB in `4KB_S` (6% waste); a cube face multiplies waste ×6. Hence `OPTIMIZE_FOR_MEMORY_FOOTPRINT` saves 25–125 MiB in real titles.

## 3. Measured bandwidth by swizzle mode (Anaconda, GPU-optimal memory; ATG 2021 slide 129)

Full-screen 2160p dispatch/rect measurements, GB/s (SRV read / UAV write / RTV 1-MRT no blend):

| Mode | SRV | UAV-w | RTV | Note |
|---|---|---|---|---|
| 64KB_S_T / 64KB_D_T | ~459 | ~510 | ~408 | driver choice candidates |
| 64KB_S_X / 64KB_D_X | ~458 | ~509 | ~405 | |
| **64KB_R_X** | 421.9 | 476.9 | 440.6 | RTV default — best RTV write |
| 4KB_S_X / 4KB_D_X | ~374 | ~509 | ~447 | best RTV rates overall in this test |
| 4KB_S / 4KB_D | ~373 | ~507 | ~446 | SRV/UAV default family |
| 256B_S / 256B_D | ~460 | ~510 | ~210 | great rw, terrible as RTV |
| 64KB_S/D (non-X) | ~324 | ~442 | ~408 | tiled-resource default |
| 64KB_Z_X | 305.2 | 368.8 | 442.1 | depth mode |
| LINEAR | 437.8 | 438.6 | **71.0** | never use as RTV |

ATG guidance: writes matter more than reads (GPUs hide read latency; writes back up the pipeline). `256B_S/D` is natively 8×8-tile-shaped for 32bpp — matches 8×8 post-process threadgroups perfectly, no cache-line skipping, even memory-channel use. 4KB/64KB modes can underperform for post-process **unless dispatch order is swizzled** (e.g. AMD FidelityFX `ARmpRed8x8` rasterization-order mapping); this is one reason full-screen *triangles* can beat compute for post-processing.

## 4. DCC — delta color compression

From gpu-overview.md "Depth Block and Color Block" + ATG slides 109–113:

- Lossless compression of color surfaces. **Metadata = 8-bit key per 256-byte surface block** (256 B = one CB color-cache line). Each block = 4 sectors × 64 B. Key encoding: 2 bits per sector-ish scheme where trailing zeros count consecutive compressed sectors; upper bits encode compressed size in 32 B units. Example: key `0b01001000` = whole 256 B block compressed to 96 B. Encodings producing compressed ≥ uncompressed size are treated as uncompressed (illegal except 64 B cases). Full key tables: figures 9 + Tables 8–9 of gpu-overview.md.
- **Fast clear** shares the key space: special codes mark whole blocks cleared; fast-clear colors are restricted — RGBA must be one of [0,0,0,0], [0,0,0,1], [1,1,1,0], [1,1,1,1]; depth fast clears 0.0/1.0 with stencil 0.
- **Metadata initialization rule (correctness-critical)**: DCC surfaces must be initialized with `ClearRenderTargetView` or `DiscardResource` before use — **`ClearUAV` does not touch metadata**; failure ⇒ flickering artifacts. Clears must be full-image (all array slices in one clear) for fast-clear encoding.
- Scarlett enhancements: DCC compressor/decompressor **inside L2**; DCC-compressed RTs/UAVs/swap-chain/DMA buffers **readable without pre-decompression** ("texture compatibility", TC); overwrite combiner detects full-256B-block overwrites to skip key reads (improved for MRT vs Xbox One X); display hardware scans out DCC directly.
- **TC tradeoff**: `FORCE_TEXTURE_COMPATIBILITY` caps compressed blocks at 128 B (2 sectors), metadata must be touched on reads (slower), compression ratio may drop. Observed wins for shadow maps, losses for main scene depth — content dependent. DCC + TC avoids the DCC-eliminate decompress when transitioning RT→SRV — but **transitioning to COMMON still eliminates**, so titles are told to avoid COMMON transitions.
- DCC and CMask are mutually exclusive. DCC costs extra memory for metadata and an extra mandatory clear for targets that didn't need one (gbuffers) — can be a net loss.

## 5. CMask / FMask (MSAA color compression)

color-and-depth-compression.md + cmask-decoding.md:

- **FMask**: per-sample pointer (1/2/3 bits for 2x/4x/8x MSAA) indexing which stored fragment holds the sample's color. No memory footprint reduction — bandwidth reduction only (only referenced fragments read/written/blended).
- **CMask**: one **4-bit nibble per 8×8-pixel tile**. Interpretation depends on MSAA/fast-clear/VRS config (5 variants): (1) non-MSAA+fastclear: 4 bits = per-subtile "touched" flags; (2) MSAA+fastclear: 2 upper bits fast clear, 2 lower bits = FMask bitplane count; (3) MSAA no-fastclear: upper bits forced 1; (4–5) fast-clear bits **repurposed as exported VRS rate hint** (Scarlett-only feature).
- Subtile layouts for variant (1) depend on bpp×swizzle-microtile: table in cmask-decoding.md — e.g. 32bpp: CM2 (2×2 grid, standard order) for D/Z modes but **CM3 (2×2, rotated order)** for S modes; 128bpp: CM3 for D/S, CM2 for R. Scarlett MSAA is always `SW_*_R` microtile with **CMM1** subtile layout (two 8×4 subtiles).
- Fast clear elimination: untouched tiles must be back-filled with the clear color when the surface transitions write→read — the "fast clear eliminate" cost. Matching viewport to render target size matters: a small viewport in a large RT makes elimination expensive (DevDays GR08).
- The "**CMask trick**" remains valid: read CMask in a shader to detect rasterizer-touched tiles (e.g. cheap UI compositing). CMask fast clear is **incompatible with VRS hint export** (bits are shared). Sample: MiniEngine `ColorDecompressUtility.hlsli` `GetCMask`; full decode shader in cmask-decoding.md (bit extraction via `__XB_UBFE`).

## 6. HTile (depth/stencil compression metadata)

gpu-overview.md + HiZDecode/HiStencil GDK samples:

- **32 bits per 8×8 pixel tile**, stored in a separate HTile plane (see XG plane usages). Encodes zMax/zMin (14-bit each), zRange (14-bit fixed + 6-bit delta), zMask (4-bit plane count/state), plus stencil pretest bits (sRes0/sRes1) and stencil memory format sMem (2 bits), with layout variants depending on stencil enable and VRS (2-bit or 4-bit VRS forms) — Figures 5–8 of gpu-overview.md.
- zMask: 0 = clear-uninitialized; 1–8/9–14 = N compressed Z planes (non-linear mapping: 9→10, 10→11, 11→13, 12→14 planes); 13 = 15 planes *or* expanded-and-clear; 14 = 16 planes; 15 = fully expanded. sMem: 0 clear / 1 single-value / 2 expanded-clear / 3 expanded.
- Enabling texture compatibility on depth shrinks worst-case depth-plane storage 16→4 planes; simple geometry (shadow maps) often fits in fewer.
- Depth-plane data itself is the compressed Z storage referenced by zMask; decoding is documented by the HiZDecode sample (the samples are the normative reference — gap: exact plane packing is sample-source-only, not in markdown docs).
- VRS integration: the shading-rate image is transcoded **into HTile** by CP microcode; driver allocates temporary HTile if VRS is used with no/HTile-less depth buffer. Binding HTile-enabled depth avoids per-frame driver temp allocations (ATG slide 20–21).

## 7. XBTC / BCPack / hardware decompression and what it implies

- BCPack = rANS-based compression designed for BCn texture data; zlib (32 KB window) also supported; both can chain. **Two hardware decompression units in parallel, combined write >6 GB/s**, driven through DirectStorage (negligible CPU).
- XBTC tool produces archive files with per-stream TOC; streams can be sized by memory pages or mip levels for streaming granularity. `XBTC.dll` exposes BCn encode, **tile/detile**, compress/decompress for offline tooling.
- Implication for emulators: texture content in game packages is typically **pre-swizzled BCn, compressed with BCPack** — you need BCn decode (or host-native BCn), the console swizzle detiling, and possibly BCPack/zlib decompression before or instead of GPU upload. DirectStorage can swizzle *during* decompression; layouts chosen at build time by XG logic.
- Sampler-feedback/PRT texture streaming interacts: feedback maps are small textures (e.g. 16×32 per texture), mip residency granularity follows the block/tail structure above; min-mip SRVs (`CreateMinMipShaderResourceViewX`) read only resident mips.

## 8. Detiling guidance for emulator implementers

1. **Never guess**: layout math must come from the XG model — implement `XG_MIPLEVEL_LAYOUT`-equivalent computation per (swizzle mode, format element size, dimensions, samples). The block-padding rules in §2 are documented; the exact *within-block bit interleaving* of S/D/R/Z microtiles and the X/T pipe-XOR functions are **not fully specified in markdown docs** — known gaps (see below). Practical approaches: (a) derive bit-interleaving from AMD RDNA2 public/addrlib-equivalent knowledge — Scarlett is RDNA-family and the swizzle families visibly correspond (Microsoft "S" ≈ standard, "D" ≈ display-esque, etc., but **do not assume identity** — validate empirically); (b) extract patterns from XBTC.dll behavior offline; (c) validate against title captures with known content.
2. Anaconda vs Lockhart X/T divergence means detiling must be parameterized per console SKU — content may legally be console-specific.
3. Ordering: detile mip-by-mip using documented mip offsets; remember reverse mip order, mip-tail packing at offset 0, array-of-mip-chains, volume non-contiguity.
4. Metadata planes (DCC/CMask/FMask/HTile) are separate planes in the XG layout with their own sizes — an emulator can usually **drop** them entirely (host compression is host business), but must still parse/ignore them correctly when they occupy memory inside the resource footprint, and must implement fast-clear *semantics* (a fast-cleared-but-never-touched region reads as the clear color; tiles never written since discard read undefined-but-often-zero).
5. MSAA: Scarlett MSAA render targets are always R-microtiled with sample-position programmability; treat MSAA surfaces as opaque unless implementing resolve manually.
6. Validate detiling with `Load()`-level tests: single 32bpp 2D textures, then BC, then arrays/mips/volumes, then X-modes per console.

## 9. Explicit gaps

- Exact bit-level swizzle equations per microtile pattern/element size/XOR mode: not in markdown docs; reverse engineering or sample/tooling inference required.
- HTile z-plane bitstream packing: sample-source-only.
- XBTC archive format: documented in `xbtc-archive-format.md` (not yet digested here — see EVIDENCE_MAP for the path).
- Whether/how DCC keys are endian/ordering-dependent when metadata is read by shaders directly: undocumented.
