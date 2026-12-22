# Zstandard 1.6.0 for SCO OpenServer 5: restrictions

This build is distributed as "suitable with documented restrictions" (class B). Outside what is listed here it has not been shown to work.

## This package

- single-threaded only.
- upstream's unit-test section needs the multi-threaded library and could not run.
- no `zstd -r`. `zstd --rm` checked in the safety suite.

## Every package built with this toolchain

- Files are limited to 2 GB - 1 (32-bit file offsets); dates end on 19 January 2038 (32-bit time_t).
- Single-threaded. Tested in the C locale only: no multibyte (UTF-8) behaviour is established.
- Tested on SCO OpenServer 5.0.7 only, on HTFS.
- The program's unlink() refuses paths ending in "." or ".." with EPERM; this protects the file system and is not configurable.

The evidence is in docs/16-package-readiness.md of the toolchain's repository.
