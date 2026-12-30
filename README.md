# wang-archive

English | [简体中文](README-CN.md)

Pure Wang bounded in-memory archive/container codecs. The canonical module alias is `Archive`, entry `src/Archive.wang`, distribution `wang-archive` 0.10.0. Import exact named dependencies and preserve the reviewed lock; no external C toolchain is needed (`CWANG=0`).

## Supported operations

- ZIP/ZIP64: `NewZip`, `AddStored`, `AddDeflated`, `EnableZip64`, `Build`; regular-file entries only. `Parse` / `ParseWithPassword` / `ParseLimited(hex,password,maxOutput,maxEntries)` verify central/local header ranges, ZIP64 metadata, valid UTF-8 relative file names, exact data descriptor when present, plaintext sizes, CRC32 or WinZip AES authentication. Legacy ZipCrypto read-only is weak recovery compatibility, not recommended security. `AddAesStored(z,name,dataHex,password,strength,saltHex)` and `AddAesDeflated(...)` use existing WinZip AES AE-2. Empty salt requests secure random bytes; explicit salt is only for deterministic interoperability tests. No crypto audit or protection of secrets in memory is claimed. `Find` returns hex, which is ambiguous for missing vs empty; inspect entries and `Ok` if distinction matters.
- XZ: `XzCompress`, `XzDecompressResult`, `XzDecompressLimited` read/write the raw LZMA2 chunk container, not entropy-compressed LZMA2. Single stream, no-check or CRC32 block check; stream/block header CRC, exact index records/padding/CRC and footer CRC are checked. Other filters/checks and compressed chunks fail closed.
- Zstandard: `ZstdCompress`, `ZstdDecompressResult`, `ZstdDecompressLimited` support one raw/RLE frame; optional content checksum verified as low 32 bits of XXH64 seed zero, no dictionary, no entropy-compressed blocks, no concatenated frames. No full Zstd engine claim.
- Brotli: `BrotliCompress`, `BrotliDecompressResult`, `BrotliDecompressLimited` use uncompressed meta-blocks followed by final empty block, strict byte padding and no trailing bytes. Compressed or unsupported extended-window/meta block formats fail closed.
- `Crc32` delegates to the checked CRC package (`-1` for malformed hex). `Resources` validates the embedded manifest and bounded ZIP fixture model.

## Bounds and compatibility

This is an in-memory byte/hex API, not a filesystem extractor, large-stream compressor or bomb-proof security sandbox. Default ZIP reader decoded aggregate and simple encoder input are at most 1 MiB; default ZIP count is 1024. At most 32 encrypted entries are admitted to bound password-derivation work. Explicit `ParseLimited` accepts 0–8 MiB plaintext and 1–4096 entries; XZ/Zstd/Brotli limited readers admit 0–8 MiB plaintext. Input hex represents at most 8 MiB of bytes, with an even digit count and no whitespace (trim textual transport wrappers explicitly). ZIP writer checks 1 MiB aggregate data, at most 1024 entries and 4 MiB wire payload before building. It rejects unsafe/duplicate names, malformed hex, non-regular attributes and contradictory metadata; no path is opened. Use the `Add*` methods rather than fabricating `Entry` values; `Build` preflights shape/size and CRC, not the authenticity of manually edited ciphertext. It returns `""` and sets `Ok=false` on detected invalid state; failed parser returns empty entry list and no partial plaintext. ZIP64 is explicit using `EnableZip64` to choose ZIP64 metadata on bounded archives, not proof of multi-gigabyte support. Directory entries, split/spanned archives, symlinks, extraction, streaming output, and full entropy-coded XZ/Zstd/Brotli are unsupported. For safe reading inspect result `Ok` and `Error`; legacy string-only decoder helpers retain ambiguous empty sentinel.

## Verify locally

```sh
CWANG=0 wang check --ownership .
CWANG=0 wang test --strict --jobs 1 . zip_bounded_paths_and_output_transaction --exact
CWANG=0 wang test --strict --jobs 1 . raw_container_integrity_and_output_limits --exact
```

Use the exact reviewed current lock and `wang get --install ALIAS --commit FULL_COMMIT` to provision any missing exact source object; never automatically move branch tips. Existing test assets remain tiny synthetic interoperability fixtures. No native or cross-platform proof is implied by source/VM checks.

## Scoped verification receipt

Mac source/VM with stock0 Wang 1.0.11 candidate `c2046ad7fb3379e1064d6d570e99e9eaf703db36ca618f43687f6863025a7278`: strict ownership zero (11 modules / 247 functions / 24 structs); 21 distinct affected tests passed across the staged changes. Final changed-format gates include malformed ASCII/Unicode/whitespace, exact 70,000-byte two-meta-block Brotli sample (1.810 s), six independent libzstd 1.6.0 raw-frame checksum references, XZ CRC32/no-check index and footer, ZIP64 descriptor/local-header/size/path rejection, WinZip AES128/192/256 existing ciphertext fixtures, and a tiny AES128 writer/read roundtrip. Two older expensive aggregate AES tests remain available but were not repeated; no new full-matrix native/platform, entropy-codec or cryptographic audit claim. Exact lock SHA256 `2e31ad936c38dbc90a0150ee300c363fd67feeaacd9c2f2b646a2f02b28193de`.

MIT.
