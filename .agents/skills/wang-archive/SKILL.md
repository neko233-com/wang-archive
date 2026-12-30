---
name: wang-archive
description: "Inspect or build bounded in-memory ZIP/ZIP64 and raw XZ/Zstandard/Brotli containers."
---

# wang-archive

Package `wang-archive` 0.10.0, canonical module `Archive`, entry `src/Archive.wang`. Read `wang.toml`, exact `wang.lock`, source and README. No legacy import alias, installed stock compiler with `CWANG=0` only. Dependency aliases ByteCodec, Crc, Deflate, WangCrypto, WangJson use exact checked v3 pins; do not silently update branch tips or hand-edit installed receipts. New consumers may declare `Archive = { git = "https://github.com/neko233-com/wang-archive", branch = "main" }` and deliberately install a reviewed full commit. Import `Archive`.

## Route

- ZIP writer: `NewZip`, `AddStored`, `AddDeflated`, `EnableZip64`, `Build`; check each bool and final `Ok`. For a bounded reader use `ParseLimited(hex,password,maxOutput,maxEntries)` and check `Ok`/`Error` before entries. `Find` cannot distinguish empty and missing; inspect exact entry names. No paths are opened. Never interpret name validation as safe filesystem extraction, and don't use real passwords or sensitive archives in fixtures.
- `AddAesStored(z,name,dataHex,password,strength,saltHex)` / `AddAesDeflated` for WinZip AES AE-2 interchange, empty salt for secure random; explicit salt only in test vectors. Legacy ZipCrypto for old read-only recovery, no crypto audit.
- Xz/Zstd/Brotli use exact `*DecompressLimited(hex,maxOutput)` or `*DecompressResult`, not ambiguous string sentinel. XZ supports raw LZMA2 chunks with verified no-check/CRC32 stream; Zstd raw/RLE checksum-verified; Brotli raw only. No arbitrary entropy-compressed format support.
- Default 1 MiB plaintext, reader explicit ≤8 MiB, ZIP entries default1024 / explicit4096; encrypted entries cap32. Inputs ≤8 MiB bytes, hex text twice size. ZIP encoder aggregate ≤1 MiB and bounded wire data. Malformed, unsupported and budget-exceeded cases fail closed; never expose partial plaintext from failed ZIP.

## Verification

Run `CWANG=0 wang check --ownership .`; use one affected `CWANG=0 wang test --strict --jobs 1 . NAME --exact` against tiny synthetic fixtures. Installed v3 graph: use `wang get --install ALIAS --commit FULL_COMMIT` for missing exact objects, not moving ref update. Test `zip_bounded_paths_and_output_transaction`, `zip64_overflow_and_exact_comment_extent`, `raw_container_integrity_and_output_limits`, `zstd_checksum_reference_lengths` according to scope. No production/platform/native claim absent actual proof. Keep owned scratch out of Git and preserve original fixture bytes.

Current scoped Mac stock0 source/VM receipt: Wang 1.0.11 candidate `c2046ad7fb3379e1064d6d570e99e9eaf703db36ca618f43687f6863025a7278`, strict zero and 21 distinct targeted tests; current AES128/192/256 ciphertext fixtures and tiny AES128 writer/read actually passed. Two original expensive aggregate AES tests retained, not repeated. See README for exact limits and no native/platform/full-codec/security claim. Exact dependency lock SHA256 `2e31ad936c38dbc90a0150ee300c363fd67feeaacd9c2f2b646a2f02b28193de`.
