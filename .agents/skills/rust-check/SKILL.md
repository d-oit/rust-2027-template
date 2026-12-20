---
name: rust-check
description: Use when verifying Rust changes before a PR or diagnosing rustfmt, Clippy, cargo test, or locked build failures.
license: MIT
metadata:
  category: rust
  version: "1.0.0"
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

## Rationalizations

| Excuse | Reality |
|--------|---------|
| "It builds, so it's fine" | A successful build proves neither lint nor test success. |
| "The lockfile error is noise" | `--locked` failing means manifest and lockfile disagree; fix the cause. |

## Red Flags

- [ ] Suppressing a warning instead of fixing it
- [ ] Silently rewriting a stale lockfile
