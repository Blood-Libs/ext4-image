# Changelog

All notable changes to `ext4_image` (`Blood-Libs/ext4-image`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Checked Binary Helpers (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `Ext4Error` covering superblock, group descriptor,
    inode, extent tree, legacy block map, directory, symlink, path resolution, CRC32C checksum,
    buffer bounds, and builder errors.
  - Overflow-checked `u64` arithmetic (`checked_add_u64`, `checked_sub_u64`, `checked_mul_u64`,
    `div_ceil_u64`), `u32_from_hilo`, `u64_from_hilo`, and zero-alloc slice utilities.
- **Castagnoli CRC32C (`crc32c.blood`):**
  - Reflected `0x82F63B78` 256-entry lookup table (`Crc32c`, `crc32c_raw`, `crc32c_iscsi`) matching
    Linux kernel `ext4_chksum` (verified against `ext4-view` vectors and RFC 3720 iSCSI check value).
- **Superblock & Block Group Descriptors (`superblock.blood`, `group.blood`):**
  - Full `1024`-byte superblock parser (`0xEF53`), block sizes `1024..=65536`, 64-bit block counts,
    `COMPAT_*` / `INCOMPAT_*` / `RO_COMPAT_*` flags, UUID & volume label, `s_checksum_seed` or
    UUID-derived seed, and `METADATA_CSUM` verification.
  - 32-byte and 64-byte (`INCOMPAT_64BIT`) `BlockGroupDesc` parsing, `INCOMPAT_META_BG` offset
    math, and 16-bit group descriptor CRC32C verification.
- **Inodes, Extent Trees & Legacy Block Maps (`inode.blood`, `extent.blood`):**
  - `@derive(Copy)` `InodeView` (128B/256B), `FileType` (all 7 POSIX types), `Timestamp`
    (sub-second nanoseconds and 34-bit epoch extension), fast-symlink detection, and split 32-bit
    inode CRC32C verification.
  - Extent tree (`0xF30A`, depth `0..=5`) with O(log N) binary search (`lookup_extent_block`),
    unwritten extents (`ee_len > 32768` zero-filled), non-root extent block CRC32C verification,
    zero-alloc `ExtentIter`, and legacy ext2/ext3 direct + single/double/triple indirect block maps.
- **Directories & Zero-Alloc View (`dir.blood`, `view.blood`):**
  - `@derive(Copy)` `DirEntryIter` and zero-copy `DirEntryView` skipping `inode == 0` and `0xDE`
    checksum tail entries while validating directory leaf and HTree root/internal block CRC32C.
  - `@derive(Copy)` `Ext4View` with upfront BGD validation, `read_inode`, `read_dir`,
    `lookup_child`, `lookup_path` / `lookup_path_nofollow` (with `.`, `..`, duplicate separators,
    relative/absolute symlink expansion up to 40 hops), `read_file_into`, `read_file_range_into`,
    `read_symlink_into`, and allocating convenience helpers `read_file` / `read_symlink`.
- **Canonical Image Builder (`writer.blood`):**
  - `Ext4ImageBuilder` emitting spec-compliant ext4/ext2 images (1024B/2048B/4096B blocks, 32B/64B
    BGDs, 128B/256B inodes, multi-group support, exact `METADATA_CSUM` CRC32C across all metadata,
    depth-0 & depth-1 multi-extent files, sparse files with holes or unwritten extents, fast & long
    symlinks, and legacy block-map files) readable by `ext4-view 1.0.0`.
- **Verification Suite (`ext4_tests.blood`, `property_tests.blood`):**
  - 18 tests including `@budget(max_heap_allocs: 0)` proofs across the full read/walk/CRC32C stack,
    `std.Tape` round-trip property tests, and zero-trap fuzzing on arbitrary and mutated images.
