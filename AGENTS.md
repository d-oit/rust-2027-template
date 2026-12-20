# AGENTS.md

Single binary crate: entry point `src/main.rs`, package root at the repo root.

- Stable Rust, edition 2024. Prefer `std`; this template has no dependencies.
- No `unsafe` code (`unsafe_code = "forbid"`), no warning suppression.
- Test observable behavior changes; add tests when behavior grows.
- Intentional manifest changes: update the tracked `Cargo.lock` in the same commit.
- Report the checks you actually ran, with real output; never claim unrun checks.

## Skills

- [rust-check](.agents/skills/rust-check/SKILL.md) - local CI verification and diagnosing failures.
