# `ext4_image` (`Blood-Libs/ext4-image`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ext4-image/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ext4-image/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ext4-image@v0.1.0 --name ext4_image`
> **Docs & Benchmarks:** [blood-libs.github.io/ext4-image/](https://blood-libs.github.io/ext4-image/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.192 ms | 0.905 ms | **Blood 4.72× faster** |
| WASM32 `Oz` gz | 9.4 KiB | 35.5 KiB | -74% |
| Native ELF / RSS | 163.6 KiB / 2116 KiB | 371.9 KiB / 2428 KiB | -56% ELF |
| LLVM Tests | 18/18 passed (0.71s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) zero-allocation Linux **ext4 / ext3 / ext2** filesystem image codec:
read-only zero-copy view over `[u8]`, full Castagnoli CRC32C (`0x82F63B78`) `METADATA_CSUM`
verification, and a canonical `Ext4ImageBuilder` producing spec-compliant ext4 images.

- **Pure & Freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies.
- **Portable:** runs identically on Native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-Allocation Read Path:** `Ext4View`, `Superblock`, `BlockGroupDesc`, `InodeView`,
  `ExtentIter`, `DirEntryIter`, `lookup_path`, `read_file_into`, `read_file_range_into`,
  `read_symlink_into`, and CRC32C verification are proven heap-free via `@budget(max_heap_allocs: 0)`.

## Quick Start

Add `ext4_image` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "ext4_image", caps: [] }
    ]
    caps: []
}
```

### Reading an ext4 image with zero heap allocations

```blood
namespace my_app

pub fn read_config(image: [u8], mut out: [u8]) -> u64 fails { ext4_image.Ext4Error } {
    // Validates superblock (0xEF53 + CRC32C) and all block group descriptors (CRC32C)
    let fs: ext4_image.Ext4View = ext4_image.Ext4View.parse(image)?

    // Resolve absolute path (supports '.', '..', and fast/block symlinks up to 40 hops)
    let ino: ext4_image.InodeView = fs.lookup_path_str("/etc/conf.d/app.ini")?

    // Stream file contents directly into caller buffer (zero-filling holes & unwritten extents)
    fs.read_file_into(ino, mut out)?
}
```

### Iterating a directory without allocating

```blood
namespace my_app

pub fn count_regular_files(image: [u8]) -> u64 fails { ext4_image.Ext4Error } {
    let fs: ext4_image.Ext4View = ext4_image.Ext4View.parse(image)?
    let root: ext4_image.InodeView = fs.read_root_inode()?
    let it: ext4_image.DirEntryIter = fs.read_dir(root)?
    let count: u64 = 0u64
    loop {
        let .Some(entry) = it.next()? else { break }
        if !entry.is_dot_or_dotdot() && entry.file_type == .Regular {
            count += 1u64
        }
    }
    count
}
```

### Building a valid ext4 image with `METADATA_CSUM`

```blood
namespace my_app

pub fn make_demo_image() -> Vec<u8> fails { ext4_image.Ext4Error } {
    let cfg: ext4_image.Ext4BuilderConfig = ext4_image.Ext4BuilderConfig.default_ext4()
    let b: ext4_image.Ext4ImageBuilder = ext4_image.Ext4ImageBuilder.new(cfg)?
    let _ = b.add_dir("/etc", 0x01EDu16, 0u32, 0u32, 1_735_600_000u32)?
    let _ = b.add_file("/etc/hello.txt", "hello from ext4_image\n", 0x01A4u16, 0u32, 0u32, 1_735_600_000u32)?
    let _ = b.add_symlink("/hello", "/etc/hello.txt", 0u32, 0u32, 1_735_600_000u32)?
    b.build()?
}
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` `Ext4Error`, checked `u64` math, zero-alloc slice helpers |
| `crc32c.blood` | Castagnoli CRC32C (`0x82F63B78`) 256-entry LUT matching Linux `ext4_chksum` + iSCSI helper |
| `superblock.blood` | 1024B superblock parser (`0xEF53`), feature flags, `1024..=65536` block sizes, seed & CRC32C |
| `group.blood` | 32B & 64B (`INCOMPAT_64BIT`) block group descriptors, `META_BG` offset math, 16-bit CRC32C |
| `inode.blood` | 128B & 256B `InodeView`, `FileType`, `Timestamp` (extra epoch & ns), fast-symlink check, CRC32C |
| `extent.blood` | Extent tree (`0xF30A`, depth `0..=5`, O(log N) binary search, unwritten extents, CRC32C), `ExtentIter`, legacy direct + single/double/triple indirect block maps |
| `dir.blood` | Zero-copy `DirEntryView` & `DirEntryIter`, `0xDE` tail & HTree directory block CRC32C validation |
| `view.blood` | `Ext4View` (`parse`, `read_inode`, `read_dir`, `lookup_child`, `lookup_path`, `read_file_into`, `read_file_range_into`, `read_symlink_into`, `read_file`, `read_symlink`) |
| `writer.blood` | `Ext4ImageBuilder` (1K/2K/4K blocks, 32B/64B BGDs, 128B/256B inodes, multi-group, `METADATA_CSUM`, depth 0/1 multi-extent, sparse & unwritten, fast/long symlinks, legacy block maps) |
| `ext4_tests.blood` | Unit & integration tests covering all formats, checksums, corruptions, and edge cases |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip properties, zero-trap fuzzing |

## Feature Parity vs Upstream (`nicholasbishop/ext4-view-rs` v1.0.0)

| Feature | `ext4-view 1.0.0` (Rust) | `ext4_image 0.1.0` (Blood) |
|---|---|---|
| Superblock (`0xEF53`, 64-bit, `1024..=65536`B) | Yes | Yes |
| `METADATA_CSUM` CRC32C (SB, BGD, Inode, Extent, Dir) | Yes | Yes |
| `INCOMPAT_CSUM_SEED` + UUID-derived seed | Yes | Yes |
| Block Group Descriptors (32B & 64B) | Yes | Yes (plus `META_BG` offset resolution) |
| Inodes 128B/256B, 32-bit UID/GID, 64-bit size, timestamps | Yes | Yes |
| Extent Trees (`0xF30A`, depth `0..=5`) | Yes (DFS iter) | Yes (O(log N) binary search + zero-alloc `ExtentIter`) |
| Unwritten Extents (`ee_len > 32768` -> zeros) | Not masked in 1.0.0 | Yes (zero-filled) |
| Sparse File Holes -> zeros | Yes | Yes |
| Legacy ext2/ext3 direct + single/double/triple indirect | Yes | Yes |
| Fast symlinks (`<= 59`B) & block symlinks (`>= 60`B) | Yes | Yes (also 60B fast symlinks when `!EXTENTS && blocks == 0`) |
| Directory iteration & `0xDE` checksum tail / HTree csum | Yes | Yes (zero-copy `DirEntryView`, 0 allocs) |
| Path resolution (`.`, `..`, symlinks up to 40 hops) | Yes | Yes (`lookup_path` / `lookup_path_nofollow`) |
| Zero-allocation read API (`@budget(max_heap_allocs: 0)`) | No (`Rc`, `Vec`, `BlockCache`) | Yes (proven in BIR VM) |
| Canonical ext4 image builder (`Ext4ImageBuilder`) | Read-only only | Yes (emits `ext4-view`-compatible images) |
| JBD2 journal replay (`INCOMPAT_RECOVER`) | Yes | Not implemented (phase 2) |
| HTree indexed lookup (half-MD4 / TEA hash acceleration) | Yes (linear fallback also supported) | Linear scan over all dir blocks (checksum-verified) |
| Inline data (`INCOMPAT_INLINE_DATA`) & fscrypt (`ENCRYPT`) | Rejected | Rejected cleanly (`InlineDataUnsupported` / `Encrypted`) |

## Known Limitations

- **JBD2 Journal Replay:** dirty filesystems requiring journal replay (`COMPAT_HAS_JOURNAL` + `INCOMPAT_RECOVER`) are not replayed; images should be cleanly unmounted.
- **HTree Acceleration:** directory blocks of HTree directories have their root/internal/leaf CRC32C checksums validated, and entries are scanned linearly across blocks rather than hashed via half-MD4/TEA.
- **In-Memory Slice Backing:** `Ext4View` operates directly over an in-memory `[u8]` slice (`caps: []`, zero I/O). Streaming from block devices belongs in a host wrapper layer outside this pure core package.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ext4-view` 1.0.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`12239801440978011374`), ABBA interleaving, and `5×` liveness gates. Full harness and all 180 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 176-ext4-image Benchmark Workload (Linux ext4 Filesystem Image Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.192 ms/call | 0.905 ms/call | **Blood 4.72× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2116 KiB | 2428 KiB | -13% |
| **Native ELF binary** (stripped release) | 163.6 KiB | 371.9 KiB | -56% |
| **Release build time** (cold) | 1.7s | 4.2s | 2.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.196 ms/call | 0.947 ms/call | **Blood 4.84× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 23.4 KiB / **11.2 KiB** | 97.9 KiB / 39.4 KiB | -72% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 16.8 KiB / **9.4 KiB** | 76.3 KiB / 35.5 KiB | -74% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=18 executed=18 passed=18 failed=0 skipped=0 refused=0` (0.71s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.72× faster natively** (`0.192 ms` vs `0.905 ms`) and **Blood is 4.84× faster in WASM32** (-74% `Oz` gz), with `0 unsafe`, `caps: []`, -56% native ELF, and -13% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
Studied reference: [`nicholasbishop/ext4-view-rs`](https://github.com/nicholasbishop/ext4-view-rs) (`ext4-view 1.0.0`, Copyright 2024–2026 Google LLC, `MIT OR Apache-2.0`); see [`NOTICE.md`](NOTICE.md).
