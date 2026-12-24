# archive

ZIP and TAR archive reading and writing for Velocodex, implemented in pure
Velo with no compiler intrinsics beyond the standard library. The only
dependency is `pkg:compress` for deflate.

Reading parses archives from memory, extracts every entry and verifies each
CRC-32; writing produces standard archives that open with the usual tools:
Python's `zipfile`/`tarfile`, GNU `tar` and Info-ZIP `unzip` all read them
unchanged, and archives produced by those tools decode here.

## Modules

| import | contents |
|---|---|
| `pkg:archive` | facade: ZIP and TAR modules, format sniffing, `.tar.gz` helpers |
| `pkg:archive/zip` | ZIP reader/writer: stored and deflated entries, CRC-32 |
| `pkg:archive/tar` | TAR reader/writer: ustar, pax and GNU long names |

## Installation

```toml
# your project's velo.toml
[dependencies]
archive = "github:ZFOURTYONE2716/velo-archive"
```

Or through the registry alias:

```sh
velocodex add archive
```

Import the facade without an alias: every public name is prefixed (`zip_`,
`tar_`, `archive_`), so it does not clash with other modules.

## Quick start

```velo
import "pkg:archive"

// --- ZIP ---
var z = zip_new()
zip_add(z, "docs/hello.txt", "hello archive")
zip_add_stored(z, "raw.bin", payload)
zip_add_dir(z, "docs/empty")
var zbytes = zip_bytes(z)

var zarc = zip_read(zbytes)
if zarc.ok:
    println(zip_data(zarc, "docs/hello.txt"))

// --- TAR ---
var t = tar_new()
tar_add(t, "docs/hello.txt", "hello archive")
tar_add_full(t, "run.sh", script, 493, 1700000000)   // 0755, fixed mtime
var tbytes = tar_bytes(t)

var tarc = tar_read(tbytes)
if tarc.ok:
    println(tar_data(tarc, "docs/hello.txt"))

// --- TAR.GZ ---
var gz = tar_gz_bytes(t)
var back = tar_gz_read(gz)
```

## ZIP

| function | behaviour |
|---|---|
| `zip_new() -> ZipBuilder` | empty archive builder |
| `zip_add(b, name, data) -> Int` | append a file; deflates when that is smaller, otherwise stores |
| `zip_add_stored(b, name, data) -> Int` | append a file stored without compression |
| `zip_add_full(b, name, data, method, modTime, modDate) -> Int` | append with an explicit method (`ZIP_STORED`, `ZIP_DEFLATED`, `ZIP_AUTO`) and DOS timestamp |
| `zip_add_dir(b, name) -> Int` | append a directory entry (name gets a trailing `/`) |
| `zip_bytes(b) -> Str` | serialize local headers, payloads, central directory and end record |
| `zip_read(data) -> ZipArc` | parse an archive, extract entries, verify sizes and CRC-32 |
| `zip_find(arc, name) -> Int` | entry index, or `-1` |
| `zip_has(arc, name) -> Bool` | membership test |
| `zip_data(arc, name) -> Str` | extracted bytes, or `""` when missing |
| `zip_names(arc) -> [Str]` | entry names in central-directory order |
| `zip_count(arc) -> Int` | number of entries |

`ZipEntry` carries `name`, `data`, `method`, `crc`, `compSize`, `size`,
`modTime`, `modDate` and `dir`. `ZipArc` carries `ok`, `err` and `entries`;
on failure `ok` is false and `err` explains why (bad signature, truncated
data, unsupported method, size or CRC mismatch).

- Names passed to the builder are normalized: `\` becomes `/`, leading `/`
  and `./` are dropped. Names with non-ASCII bytes set the UTF-8 flag
  (bit 11) so readers decode them correctly.
- Default timestamps are DOS time 0 and date 33 (1980-01-01), so repeated
  builds produce identical bytes. Use `zip_add_full` for real timestamps.
- Reading searches the last 64 KiB for the end-of-central-directory record,
  so archive comments are handled, and takes sizes from the central
  directory, so entries written with data descriptors are supported.
- Scope: entries stored with method 0 (stored) or 8 (deflate); single-disk
  archives; ZIP64 and encrypted entries are rejected with a clear error.
  Archives live in memory, so sizes stay under 4 GiB and 65,535 entries.

## TAR

| function | behaviour |
|---|---|
| `tar_new() -> TarBuilder` | empty archive builder |
| `tar_add(b, name, data) -> Int` | append a file with mode `0644` and mtime `0` |
| `tar_add_full(b, name, data, mode, mtime) -> Int` | append with an explicit mode and Unix mtime |
| `tar_add_dir(b, name) -> Int` | append a directory (`0755`, name gets a trailing `/`) |
| `tar_bytes(b) -> Str` | serialize 512-byte headers and payloads, then two zero blocks |
| `tar_read(data) -> TarArc` | parse an uncompressed tar, validating every header checksum |
| `tar_find`, `tar_has`, `tar_data`, `tar_names`, `tar_count` | lookups, mirroring the ZIP accessors |

`TarEntry` carries `name`, `data`, `mode`, `mtime` and `dir`. `TarArc`
carries `ok`, `err` and `entries`.

- Writing emits POSIX ustar headers (`ustar\0` magic, `00` version, octal
  fields, six-digit checksum). Paths longer than 100 bytes are split across
  the 155-byte prefix and 100-byte name fields at a slash when possible;
  when they cannot be split (for example paths longer than 255 bytes) a pax
  extended header (`PaxHeaders/<index>`, typeflag `x`) carries the full
  `path=`.
- Reading accepts ustar, pax extended headers (`x`, `X`) and GNU long names
  (`L`). Symbolic links, hard links, devices and pax global headers are
  skipped; regular files and directories are returned as entries.
- Default mode/mtime are deterministic (`0644`/`0755`, mtime `0`) unless
  `tar_add_full` sets them.
- Scope: uncompressed tar streams. Use `tar_gz_bytes`/`tar_gz_read` (or
  `gzip_encode`/`gzip_decode` from `pkg:compress`) for `.tar.gz`.

## Format sniffing and tar.gz

| function | behaviour |
|---|---|
| `archive_format(data) -> Str` | `"zip"`, `"tar"` or `""` from the leading bytes |
| `archive_is_zip(data) -> Bool` | ZIP signature check |
| `archive_is_tar(data) -> Bool` | ustar magic check |
| `tar_gz_bytes(b) -> Str` | `gzip_encode(tar_bytes(b))` |
| `tar_gz_read(data) -> TarArc` | inflate with gzip, then `tar_read` |

## Correctness

- `tests/fixtures/py.zip` (written by Python `zipfile` with deflate, stored,
  nested, UTF-8, empty and directory entries plus an archive comment) and
  `tests/fixtures/py_pax.tar` / `py_gnu.tar` (written by Python `tarfile` in
  PAX and GNU formats, including pax and GNU long names) decode byte-for-byte.
- Archives written by this package were checked with Python `zipfile.testzip`,
  Python `tarfile`, GNU `tar -tf`/`-tzf` and `unzip -t`.
- CRC-32 comes from `std:hash`; deflate compression and inflation come from
  `pkg:compress`.
- Error paths are covered: short input, truncated headers, corrupted
  stored payload (CRC mismatch), corrupted deflate stream, bad tar header
  checksum and bad gzip streams.

## Requirements

- Velocodex with `pkg:` dependency support.
- `compress = "github:ZFOURTYONE2716/velo-compress"` (declared in
  `velo.toml`, pinned in `velo.lock`). Run `velocodex install` once in the
  package directory to populate `.velo/cache`.
- Pure Velo over the standard library; no OS-specific code.

## Testing

```sh
velocodex run tests/archive_test.velo
```

The test is headless and consumes the package through `import "pkg:archive"`
via `tests/velo.toml`, exactly as an application does. It covers ZIP and TAR
round trips, deterministic output, prefix-split and pax long names, tar.gz,
error paths and both Python-generated fixture sets.

## Notes on extraction

`zip_read` and `tar_read` return names exactly as stored (TAR directories
gain a trailing `/`). If you write entries to disk, validate names against
`..` and absolute paths in the caller first; the package itself only reads
and writes memory buffers.
