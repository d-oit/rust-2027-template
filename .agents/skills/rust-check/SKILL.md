---
name: rust-check
description: Runs the Rust pre-PR checks (cargo fmt, strict Clippy, locked tests) and interprets their results. Use when verifying Rust changes before opening or merging a PR, or when diagnosing rustfmt, Clippy, cargo test, or --locked build or lockfile failures, even if the user only says CI is red or asks whether their Rust change is ready.
license: MIT
metadata:
  category: rust
  version: "1.1.0"
---

# rust-check

Run from the repo root, in this order:

1. `cargo fmt --all -- --check`
2. `cargo clippy --locked --all-targets -- -D warnings`
3. `cargo test --locked`

Isolate the first failing diagnostic: read the earliest error, fix its cause, then repeat the affected checks from step 1. Example: a renamed package fails `--locked`; confirm the manifest change is intentional before `cargo generate-lockfile --offline`, never bypass `--locked`.

## Verification Checklist

- [ ] All three checks passed after the last edit
- [ ] Report the real test count, including zero
- [ ] Interpret zero: `0 passed` means the commands succeeded but no test verified behavior. Say "0 tests passed; behavior unverified by tests", never "the program works".
- [ ] For this starter only, treat `cargo run --locked` printing `Hello, world!` and exiting 0 as a separate manual smoke check, not a test count, and report it only if actually run

## Rationalizations

| Excuse | Reality |
|--------|---------|
| "It builds, so it's fine" | A successful build proves neither lint nor test success. |
| "All green, 0 tests" | Zero tests is a successful run of nothing; behavior is still unverified. |
| "The lockfile error is noise" | `--locked` failing means manifest and lockfile disagree; fix the cause. |

## Red Flags

- [ ] Suppressing a warning instead of fixing it
- [ ] Silently rewriting a stale lockfile
