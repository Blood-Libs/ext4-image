# NOTICE

`ext4_image` (`Blood-Libs/ext4-image`) is an independent, clean-room pure Blood implementation of a
Linux ext4/ext3/ext2 filesystem image codec (zero-allocation read-only view, Castagnoli CRC32C
`METADATA_CSUM` validator, and canonical ext4 image builder).

## Upstream Reference Studied

- **Project:** `nicholasbishop/ext4-view-rs` (crate `ext4-view` `1.0.0`)
  - **Repository:** <https://github.com/nicholasbishop/ext4-view-rs>
  - **Commit SHA studied:** `e30d8fd` (crate version `1.0.0`)
  - **Original Copyright:** Copyright 2024–2026 Google LLC
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **Linux Kernel ext4 Disk Layout Documentation** (`Documentation/filesystems/ext4/`):
  - Superblock (`offset 1024`, `1024` bytes, magic `0xEF53`, 64-bit block counts, feature flags,
    `s_checksum_seed`, and `s_checksum`).
  - Block Group Descriptors (`32`-byte classic and `64`-byte `INCOMPAT_64BIT`, plus `INCOMPAT_META_BG`
    offset resolution and 16-bit `bg_checksum`).
  - Inodes (`128`-byte and `256`-byte with `i_extra_isize`, 32-bit `uid`/`gid`, 64-bit `size`,
    `atime`/`ctime`/`mtime`/`crtime` nanosecond & epoch-extension timestamps, and split 32-bit
    `l_i_checksum_lo`/`i_checksum_hi`).
  - Extent Trees (`0xF30A` magic, depth `0..=5`, O(log N) binary search, unwritten extents
    `ee_len > 32768`, and non-root extent block CRC32C tail checksums) plus legacy ext2/ext3 direct
    and single/double/triple indirect block maps (`!EXT4_EXTENTS_FL`).
  - Linear Directories & HTree Block Checksums (`ext4_dir_entry_2`, `0xDE` 12-byte checksum tail,
    HTree root/internal checksums, fast inline symlinks and block symlinks).
  - Castagnoli CRC32C (`0x82F63B78` reflected polynomial, uninverted `ext4_chksum` semantics).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
