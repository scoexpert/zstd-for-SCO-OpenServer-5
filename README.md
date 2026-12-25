# Zstandard for SCO OpenServer 5

Compress a file on OpenServer and decompress it on Linux, or bring a Linux-created Zstandard file back to SCO. This SCO Expert package includes the single-threaded zstd 1.6.0 command and manual page. The command uses the system libc and needs no additional compression library.

**[Download Zstandard 1.6.0](https://github.com/scoexpert/zstd-for-SCO-OpenServer-5/releases/tag/v1.6.0)** · [More SCO OpenServer 5 binaries](https://scoexpert.com/guides/sco-openserver-5-binaries/)

## Installation

Download `zstd-1.6.0-vols.tar.gz` and `SHA256SUMS` from [the release](https://github.com/scoexpert/zstd-for-SCO-OpenServer-5/releases/tag/v1.6.0). Verify with `sha256sum -c SHA256SUMS` on a trusted machine. Use the VOLs archive for installation. Check [existing installations](INSTALL) first.

In an empty directory on SCO, unpack the archive and use custom as root.

```sh
gunzip -c zstd-1.6.0-vols.tar.gz | tar xf -
/etc/custom -i -z "`pwd`/zstd-1.6.0-vols" -p Scoexpert:ZSTD
/etc/custom -v strict -p Scoexpert:ZSTD
```

Check for zero discrepancies and run `/usr/local/bin/zstd -V` as an ordinary user. For conflicts, check `/var/adm/zstd-ccs.log` even if custom reports success. See [INSTALL](INSTALL) for removal and rollback.

## Try a round trip

In a writable directory with no existing files named report.txt, report.txt.zst or restored.txt, run these commands in order. Stop if any command fails.

```sh
echo "SCO OpenServer" > report.txt
/usr/local/bin/zstd -3 -k report.txt
/usr/local/bin/zstd -t report.txt.zst
/usr/local/bin/zstd -d -o restored.txt report.txt.zst
cmp report.txt restored.txt
```

A successful comparison prints nothing. Keep your original until you have checked the restored copy.

## Supported scope

Class B on OpenServer 5.0.7 with HTFS and the C locale. Keep every input and output file below 2 GiB, including the uncompressed result. Leave space for incompressible files to grow. Dates end on 19 January 2038.

Use `zstd -d` for decompression. This package omits aliases, multithreading and optional gzip, xz and LZ4 formats. Recursive mode is unsupported. To compress a directory, create a tar file first and check its size. The upstream manual describes additional features outside this build.

See the [restrictions](RESTRICTIONS.md) and [licence notices](LICENCES/LICENCE.NOTICES).
