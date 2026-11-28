# Compression, XBTC, and the Memory Decompression Unit

Primary evidence: `features/console/storage/directstorage/directstorage-compression.md`, `directstorage-shuffles.md`, `directstorage-drop-in-decompression.md`, and `features/graphics/newfeatures/xbtc/**`.

## 1. MDU position in the storage pipeline

The Xbox Series Memory Decompression Unit (MDU) is fixed-function hardware in the DirectStorage path. All storage reads pass through the DirectStorage staging/decryption pipeline; compressed reads then pass through the MDU. Even an uncompressed read is ultimately moved into title memory by the MDU/DMA path rather than by CPU copies.

The MDU is described as two hardware modules, each with three ordered stages:

1. zlib/Deflate inflation;
2. BCPack expansion;
3. swizzle/shuffle transformation.

Each module is documented at about **1.6 GB/s input and 4 GB/s output**, for approximately **3.2 GB/s combined input and 8 GB/s combined output** on real content. The theoretical memset-like perfectly compressible limit is about **12 GB/s output**. These rates intentionally exceed the 2 GB/s compressed-storage input rate, so decompression is normally not the bottleneck when content is packaged well.

The three stages are composable without an inherent throughput penalty. Any stage can be skipped. Texture data commonly uses all three; non-texture data usually uses only zlib. The final active stage writes directly to the title destination.

## 2. zlib / Deflate stage

The console hardware implements zlib as **IETF RFC 1950**, with the full **32 KiB Deflate window**. Xbox One-era 4 KiB-window limitations do not apply to Series consoles.

Hardware-specific restrictions:

- compressed size must be strictly smaller than decompressed size;
- the pipeline does not support “negative expansion” where decompression would shrink;
- incompressible/high-entropy data should be packaged uncompressed;
- stream size is constrained by DirectStorage request memory limits and older 32 MiB staging constraints;
- if the stream is also BCPack-compressed, `IntermediateSize` must exactly describe the post-zlib/pre-BCPack size.

RFC 1950 means a zlib wrapper, not automatically raw RFC 1951 Deflate. Emulator tests must distinguish raw deflate, zlib, and gzip framing. Do not silently accept all three unless title evidence proves tolerance.

### Memory-to-memory decompression

A memory-sourced real-time queue can invoke decompression without file I/O. If no decompression option is selected, the same machinery acts as a DMA-style memory copy. The drop-in hardware-zlib document demonstrates a synchronous spin around a memory-sourced request, but that sample is a compatibility convenience, not a recommended high-throughput pattern.

Measured drop-in latency in the old document is roughly **65-75 us fixed setup** for small blocks on Series hardware. Consequently, hardware decompression is slower than CPU zlib for tiny blocks and only becomes attractive around tens/hundreds of KiB depending on content and CPU compressor speed. Emulate functionality first; do not try to reproduce this exact latency.

## 3. BCPack stage

BCPack is a Microsoft BCn-specific entropy-compression format. The documentation describes it at a high level as separating color endpoints from palette indices/weights and applying rANS coding, with format-specific encode/decode paths for BC1-BC7. It is **not** ordinary BCn compression and not a generic byte compressor.

DirectStorage must be told which decoder to use:

- `NONE = 0`
- `BC1 = 1`
- `BC2 = 2`
- `BC3 = 3`
- `BC4 = 4`
- `BC5 = 5`
- `BC6H = 6`
- `BC7 = 7`

When zlib and BCPack are chained, the order is zlib inflation first and BCPack expansion second. XBTC's three size fields directly encode which stages were applied:

- `CompressedSize != InflatedSize` means Deflate was used;
- `InflatedSize != UncompressedSize` means BCPack was used;
- equality in both means the stream was stored uncompressed.

**Critical emulator gap:** the bitstream format, rANS tables/interleaving, block headers, edge cases, and exact BC-mode bit semantics are not specified in the inspected markdown. XBTC source availability is explicitly gated behind additional licensing. Treat BCPack as proprietary/unknown unless a licensed specification or clean-room bitstream evidence is available. PC GDeflate cannot decode BCPack.

## 4. Swizzle and March 2024 shuffle modes

`SwizzleMode` is a 16-bit request field. `NONE` is zero. Starting with the March 2024 GDK, four byte-regrouping modes exist:

| Mode | Intended format | Uncompressed-size multiple | Interleave group |
|---|---|---:|---:|
| `4K_4K_8K` | BC1 | 16 KiB | 16 KiB |
| `4K_12K_4K_4K_8K` | BC3 | 32 KiB | 32 KiB |
| `4K_4K_24K` | BC4 | 32 KiB | 32 KiB |
| `4K_12K_4K_12K` | BC5 | 32 KiB | 32 KiB |

These modes are compression-oriented shuffles, not a complete description of Scarlett GPU texture tiling. The offline content pipeline stores endpoints and indexes grouped to improve entropy compression. The MDU reinterleaves the data into fixed-size grouped units in memory. A title compute shader then performs a final in-place “fixup” to reconstruct the true BCn byte order. Microsoft does not include that shader in the public markdown; it was available on request.

Emulation implications:

- implement the MDU output arrangement, not the final fully repaired BCn arrangement;
- do not treat these modes as standard texture detiling;
- validate uncompressed-size multiples before processing;
- be aware that correctness may depend on the title's compute fixup shader also executing correctly in GPU emulation;
- the exact algorithms are illustrated in sample/reference snippets in the proprietary doc. They can be reimplemented carefully as transformations, but the shader-side final fixup remains a separate requirement.

## 5. GDeflate: important non-Xbox distinction

**GDeflate is not evidenced as an Xbox Series MDU input format in the inspected console corpus.** The Xbox console documentation consistently names RFC 1950 zlib/Deflate and BCPack. The T10 FileIO deck says PC DirectStorage adds GDeflate and custom codecs. Public Microsoft/NVIDIA documentation describes GDeflate as a parallelized Deflate-family format:

- uncompressed streams are split into independent 64 KiB tiles;
- within a tile, the bitstream is organized into 32 parallel substreams/lanes;
- CPU implementations can decompress tiles across threads;
- GPU implementations can assign a tile to a cooperative thread group;
- it supports sparse/tile-granular access patterns and is aligned conceptually with 64 KiB sparse-resource tiles.

Therefore:

- use GDeflate knowledge when interoperating with **host PC DirectStorage** or PC-native assets;
- do not use a GDeflate decoder for Xbox BCPack streams;
- do not claim Xbox MDU compatibility merely because PC DirectStorage decompression works;
- if an emulator uses PC DirectStorage as a host backend, Xbox zlib/BCPack requests still need separate semantics/codecs.

Public-PC confidence: high. Xbox-console applicability: not established and likely absent from the documented Series MDU model.

## 6. XBTC stream generation and archive implications

XBTC is Microsoft's offline texture compressor. It can import image formats, BC-encode, tile to Xbox native layouts, compress streams, and emit `.xbtc` archives. It chooses per region among Deflate-only, BCPack-only, BCPack+Deflate, or uncompressed output and keeps the best representation plus metadata. Zopfli can be selected offline for a small ratio improvement at much higher compression time; runtime still sees compatible Deflate.

Relevant tool options include:

- `--tilemode`: linear/256B/4KB/64KB/D3D standard swizzle families;
- `--streamsize`: whole mip granularity or 64/128/256 KiB stream regions;
- `--mipstreams`: number of independently streamable mips;
- `--usezopfli`, `--nodeflate`, `--nobcpack`, `--nocompression`;
- `--quality`/`--compression`: RDO tradeoff;
- `--bc7modes`: restrict BC7 modes to reduce entropy and improve compressibility.

For SFS, the normal base unit is a **64 KiB graphics page/tile**. A 2048x2048 BC7 texture example occupies 86 such tiles across the mip chain. XBTC can emit one compressed stream per tile, combine always-resident smaller mips into a base stream, or use whole-mip streams for non-SFS LOD streaming. 128 KiB streams are two contiguous pages; 256 KiB streams are 2x2 page clusters that may be discontiguous in virtual memory, making DirectStorage physical-page-array destinations important.

Compression ratio directly scales effective output bandwidth. In the documented example pool:

- Deflate efficiency improves with stream size up to about 1 MiB, then plateaus;
- BCPack+Deflate significantly outperforms Deflate-only for textures;
- BC1 is typically more compressible than BC7 (rough examples around 2:1 versus 1.6:1);
- BC7 mode restriction can exceed 2:1 in the example pool while retaining quality advantages over BC1;
- RDO can reduce size further, but small-stream overhead limits realized throughput gains.

## 7. Request sizing and parallelism

The compression guide gives these practical rules:

- keep enough compressed bytes in flight to cover the frame/update interval; at 60 FPS, at least ~33.4 MB of compressed input can be consumed per frame at the guaranteed rate, plus buffering;
- use more than the approximate 64 MiB minimum in flight because bandwidth varies inside the 250 ms guarantee window;
- avoid large numbers of tiny MDU jobs because each has setup cost;
- practical lower bound is around **32 KiB compressed / 64 KiB decompressed** when trying to reach NVMe-rate throughput;
- maximum throughput generally needs streams two to four times that size;
- requests larger than about **512 KiB compressed** are split into multiple storage/MDU operations, with a small measurable penalty near that boundary;
- a single very large decompression request can serialize use of the decompression units; multiple parallel smaller requests use both hardware modules better;
- very large non-SFS mips can exceed older 32 MiB MDU stream limits, motivating tiled mip streams.

The SDK later increased the single-request ceiling to 1 GiB combined source+destination for ease of porting, but the performance guidance did not change: huge requests are not the fastest decompression pattern.

## 8. CPU, GPU, and hardware paths

### Console hardware path

The native Xbox path is:

```text
NVMe -> encrypted/package/storage layer -> staging -> decrypt -> MDU zlib -> MDU BCPack -> MDU shuffle -> title memory/pages
```

CPU involvement is mostly enqueue/submit/completion bookkeeping. The final write can target virtual memory or a scatter list of 64 KiB physical pages.

### Emulator CPU fallback

A correct host implementation can perform:

```text
host async read -> compressed staging -> zlib inflate -> BCPack decoder -> shuffle transform -> scatter-write
```

Use multiple decompression worker threads. CPU zlib can be several GB/s per modern core for favorable content, but parallel workers are required at high input rates. The T10 deck notes that at a 2x compression ratio, 12 GB/s input becomes 24 GB/s output and could consume many CPU cores if done entirely in software. This is why host GPU offload is attractive but optional.

### Emulator GPU path

A GPU implementation is appropriate when:

- destination memory is GPU-adjacent or will immediately be uploaded;
- the decoder is bit-exact and validated against CPU output;
- dispatch completion is ordered before the DirectStorage notification/fence;
- the GPU shader implementation preserves the exact intermediate grouped output expected by title fixup shaders.

Do not use host GPU decompression as an invisible semantic shortcut if it changes byte order, rounding, error behavior, or completion ordering. Bit-exactness matters more than speed.

## 9. Required emulator codec interfaces

Use a codec-neutral pipeline stage with this logical contract:

```text
decode(request, input_bytes, intermediate_size) -> exact output bytes or storage error
```

Required implementations:

1. pass-through copy/DMA;
2. RFC 1950 zlib;
3. BCPack BC1-BC7 — proprietary gap;
4. composed zlib+BCPack;
5. shuffle modes 1-4;
6. composed zlib+BCPack+shuffle.

Record unsupported BCPack as an explicit emulator capability failure rather than silently copying compressed bytes. A fallback that uses licensed XBTC tooling offline may help development, but redistributing or invoking proprietary GDK binaries is outside this design and was not performed for this documentation.
