# Rust 2027 Template

A minimal, dependency-free Rust binary template.

## Use this template

1. Click **Use this template** on GitHub (keep the default branch `main`).
2. Install stable Rust with rustfmt and Clippy:

   ```sh
   rustup toolchain install stable --profile minimal --component rustfmt,clippy
   ```

3. Run it:

   ```sh
   cargo run --locked
   ```

   Output:

   ```text
   Hello, world!
   ```

## Rename

GitHub does not substitute package names. After creating your repo:

1. Change `[package].name` in `Cargo.toml` and the title in this README.
2. Run `cargo generate-lockfile --offline` before any `--locked` checks.
3. Commit both `Cargo.toml` and `Cargo.lock`.
4. Replace `src/main.rs`.

## Repository settings

GitHub copies files, not settings. In the new repository:

1. Settings → Rules → Rulesets: add a branch ruleset targeting `main`, require a pull request with zero required approvals, and require the status check `check` (the job name, not the workflow name `CI`). If `check` is not selectable, merge one green run first.
2. Keep secret scanning, push protection and Dependabot security updates enabled; they may already be on.

## More

- Agent instructions: [AGENTS.md](AGENTS.md)
- CI: [.github/workflows/ci.yml](.github/workflows/ci.yml)
