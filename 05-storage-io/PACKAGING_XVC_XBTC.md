# Packaging, XVC deployment, and XBTC assets

Primary evidence: `features/common/packaging/**`, `gdk-dev/console-dev/dev-kits/concepts/deployment.md`, and `features/graphics/newfeatures/xbtc/**`.

## 1. What XVC is — and what it is not established to be

XVC is the Xbox console package format, normally emitted as `.xvc` by `makepkg.exe`. It is distinct from PC MSIXVC/MSIXVC2 even though the same packaging tool family produces console and PC packages. The October 2026 PC `/msixvc2` improvements do **not** apply to console games; console games continue to use XVC.

The public-facing packaging docs establish these facts:

- package content can span the main app, DLC, optional packages, and shared content;
- layout files group files into chunks for streaming install and Intelligent Delivery;
- chunks are install/acquisition units; internal update **segments/blocks** are a separate implementation concern;
- chunk order in the layout file is the final-image order and default install order;
- a chunk can use language/device/tag specifiers and feature/recipe relationships;
- titles can reprioritize chunk installation at runtime with `XPackageChangeChunkInstallOrder` and monitor progress through XPackage installation APIs;
- a launch marker determines which chunks are needed before the title can run.

The docs also establish XVC security properties:

- console package content is encrypted on disc, on the CDN/in transit, while installed internally, and while installed on an approved external games drive;
- selected registration/config/icon/string/tag data is stored unencrypted;
- production keys and devkit key blobs are managed through LEKB/CEKB/EKB workflows;
- `/lk` uses a stable content key suitable for devkit testing and submission and enables correct local update-size comparisons;
- loose/package file access during development is mediated by the platform.

**Unknown/proprietary boundary:** the inspected corpus does not provide a complete XVC container byte format, key derivation details, virtual-disk metadata, block map, integrity tree, deduplication table, or mount algorithm. Do not invent those structures. Treat direct `.xvc` parsing as unsupported until independently specified or licensed.

## 2. XVC update layout facts that matter to storage

The XVC/original-MSIXVC update system is block/page based:

- content is encrypted and integrity-protected in **4 KiB blocks**;
- the block size matches the NTFS cluster size used on Xbox/supported PC file systems;
- keeping assets aligned to the same modulo-4 KiB offset between old/new pack files reduces update downloads;
- simple insertion/deletion that shifts subsequent bytes can make every later 4 KiB block differ;
- update installation modifies installed package data in place and prevents the game from running until complete;
- insertions can fragment physical package data. The update system partially defragments; subject to free space, adjacent fragment pairs are intended to total at least about 100 MiB.

These facts are about update transport/install efficiency, not a promise that the runtime virtual file layout is contiguous or directly readable. For emulator archive design, they still motivate stable asset alignment and contiguous grouping.

## 3. Development deployment modes

Three console development modes are documented:

### Push deployment

- copies loose files to a folder on a scratch/development target;
- only changed files are copied on later deployments, based on timestamp plus size;
- files may remain after a same-identity redeployment but only one version is registered;
- once copied, there is no Run-from-PC network intermediary;
- recommended when more consistent IO/CPU behavior is desired before packaged testing.

### Run from PC

- exposes files hosted on the PC as local `G:\` to the Game OS;
- content can update dynamically if not locked;
- has substantial IO and CPU overhead because data is streamed from the PC;
- on Series X devkits, data caching stores files on local NVMe after first use;
- caching is **required** when using DirectStorage with Run-from-PC;
- cache-on-open caches an entire file, so it is opt-in and bad for huge sparse-use files;
- the cache lives under `D:\.xrfscache`, defaults to 100 GB, and can range 1-800 GB;
- Priority File Set JSON rules can pre-cache a subset before launch.

Run-from-PC is an iteration feature, not performance evidence. Even with caching, first-open behavior and network/system interactions differ from retail.

### Streaming install

- installs a packaged `.xvc` onto the devkit;
- documented as the most representative of retail feature functionality and performance;
- required for meaningful compression/MDU performance measurements in the GDK compression documentation.

## 4. Loose versus packaged I/O differences

The DirectStorage API accepts files in both deployment modes. That does not mean equivalent performance.

Packaged XVC behavior can benefit from read-only-media/install optimizations. Loose builds can be fragmented on development drives and do not benefit from the signed-package game-cache behavior discussed in the file-performance documentation. Compression measurements in the Xbox compression guide were made on installed XVCs in retail drive mode; the authors expect slightly worse values in loose deployments.

An emulator should model file contents identically across loose/package modes, but performance reports must label the backing representation. Do not silently treat a loose-host directory measurement as proof of packaged XVC behavior.

## 5. XBTC archive structure

XBTC archive version 2 is documented as a compact binary format:

```text
u32  fourcc = "XBTC"
u32  packed: 8-bit version | 24-bit texture count
u64  packed: 24-bit data offset | 40-bit data size
```

This is the documented 16-byte archive header. Because the format specification uses C/C++ bitfields, bit ordering and ABI packing must be validated against real archives rather than assumed portable.

Each texture has compact metadata encoding:

- DXGI format;
- resource dimension;
- width/height/depth/array size;
- tile mode;
- mip count;
- number of streamable mips.

Streams are reached through offset/index records with a 40-bit base offset and 24-bit next-stream index. `XBTC_STREAM_INFO` contains:

- `RelativeOffset`;
- `CompressedSize`;
- `InflatedSize`;
- `UncompressedSize`.

Compression selection is inferred from size equality/inequality rather than an explicit codec tag:

| Relationship | Meaning |
|---|---|
| all sizes equal | stored uncompressed |
| compressed == inflated < uncompressed | BCPack only |
| compressed < inflated == uncompressed | Deflate only |
| compressed < inflated < uncompressed | Deflate then BCPack |

Stream payloads are padded/aligned to **16 bytes**, matching DirectStorage compressed-source alignment.

## 6. XBTC tiling and streaming organization

XBTC converts input images into BCn data as needed, then arranges it according to Xbox Scarlett tile modes or D3D standard swizzle. The format is intended for direct upload/use by a title, including SFS residency scenarios.

Tiling modes documented include:

- Scarlett linear;
- 256B;
- 4KB;
- 64KB;
- 64KB partial-residency/PRT;
- D3D standard swizzle.

Streaming granularity can be:

- whole mips;
- individual 64 KiB pages;
- 128 KiB contiguous page pairs;
- 256 KiB 2x2 page clusters, potentially non-contiguous in virtual memory.

The 256 KiB cluster case is a strong reason to implement physical-page-array destinations in the emulator. A virtual-contiguous destination would force either an extra copy or an allocation layout unlike the title's actual SFS page mapping.

## 7. XBTC tools and implications

XBTC exists as `XBTC.exe` and an `XBTC.dll` API surface. Access to full source is separately licensed and not available merely from the markdown corpus. Important behaviors:

- input can be PNG/TIFF/JPEG or DDS-like texture data;
- it can BC-encode and optionally export uncompressed DDS;
- actual stream compression is applied only to `.xbtc` archives;
- `--validate` performs validation;
- `--nodeflate`, `--nobcpack`, and `--nocompression` restrict codec choice;
- `--usezopfli` improves Deflate ratios at high offline cost;
- `--bc7modes`, `--quality`, and `--compression` alter entropy/RDO behavior.

Do not depend on executing proprietary XBTC binaries in the emulator runtime. They are content-authoring tools, not title-runtime codecs. Use them only in a local licensed development pipeline if needed to generate test vectors.

## 8. Validation and certification implications

Submission Validator checks package identity, launch markers, package size, foreign files, binary architecture/dependencies, and layout consistency. Storage-relevant examples:

- DLC/content packages need the launch marker in the final chunk;
- non-disc package upload maximum is documented as 500 GB, with warnings above 450 GB;
- source/debug files and forbidden OS files must not be included;
- dependencies referenced by executables must exist in the package layout;
- packaging validation is not runtime codec validation.

For emulator testing, a title that passes packaging validation can still contain malformed or unsupported compressed streams at runtime. Conversely, emulator failure to decode a stream is not proof that the original package is invalid.

## 9. Recommended emulator content-input policy

Use a layered policy:

1. **Correctness baseline:** loose/extracted title files exposed through the emulator virtual file system.
2. **Package-layout performance mode:** a documented emulator-owned contiguous archive/index that preserves file offsets/chunk grouping without claiming XVC compatibility.
3. **Future true XVC mode:** only if the proprietary container/security format is legitimately specified. Separate cryptographic licensing/entitlement emulation from raw storage emulation; the latter does not inherently require DRM defeat.
4. **XBTC parser:** implement only the documented metadata/layout. Decode BCPack streams only when a legitimate codec specification/implementation exists.

This avoids conflating three separate questions: file naming/lookup, physical package layout, and compressed bitstream decoding.
