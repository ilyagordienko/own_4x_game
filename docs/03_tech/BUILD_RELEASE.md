# Build and distribution

> **Owner:** infra · **Status:** template · **Updated:** 2026-12-13

Repo: https://github.com/ilyagordienko/own_4x_game (public, D-009). Versions: [DEPENDENCIES.md](DEPENDENCIES.md).

## Build
- `cargo build --release`; `release` profile with `lto = "thin"`.
- Fast iteration in dev: `opt-level = 1` for our code, `3` for dependencies; Bevy dynamic linking (`bevy/dynamic_linking`) in dev only.
- Rust toolchain pinned in `rust-toolchain.toml` (1.100.1 — same compiler for every build).
- CI (GitHub Actions): `cargo check --workspace`, `clippy`, tests, determinism tests, benchmarks.

## Versions
- Game SemVer + commit hash in the handshake (NETCODE.md): different versions never join one match.

## Distribution to 6 players
- GitHub Actions → release with a Windows zip (Linux build later, REQ-HW-04).
- _TODO:_ a simple updater or launcher that fetches the latest release.
- Alternative: Steam Playtest / itch.io (private page) — later, if needed.

## Release checklist
- [ ] Determinism tests green.
- [ ] ASSETS.md current, Credits screen updated.
- [ ] Protocol version bumped if commands/state changed.
