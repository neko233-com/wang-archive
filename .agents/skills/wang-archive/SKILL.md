---
name: wang-archive
description: "Build or inspect ZIP/ZIP64 archive entries and supported encryption/container metadata."
---

<!-- wang-library-agent-skill:v1 -->
# wang-archive

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-archive`, manifest version `0.9.1`, entry `src/lib.wang`.
- Source revision: `6e5c708ec6605d50efcffc44926b9fd9d2c30e61` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: bytes, deflate, crc, crypto, wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `archive = { git = "https://github.com/neko233-com/wang-archive", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import archive;`. Do not silently update an existing lock.

## Choose the API

`NewZip`, `AddStored`, `AddDeflated`, `EnableZip64`, `Build`, `Parse`

- Select explicit stored/deflated method, inspect parse result and entry limits before extracting; use forced ZIP64 on tiny samples to test metadata.

## Boundaries

- No claim all archive formats, arbitrary/bomb-safe extraction or audited cryptographic protection; do not extract path-traversing entries or use real passwords in fixtures.

## Local validation

- The five dependency selectors track `main`. For an archive development checkout with an empty `WANG_HOME`, run `wang get --update .`, review any changes to the tracked `wang.lock`, and verify the resolved commits before testing. With the matching cache already present, run `wang get .` to reuse the lock.

- Start with `wang check .`; run only the affected existing test group(s): `tests/Archive.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Archive.test.wang --strict -j 1` and `wang test tests/Archive.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
