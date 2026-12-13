# Handoff: product/infra — stack decisions, requirements v0.2, public repo

- **Date:** 2026-12-13
- **Who:** chat "own_4x_game: idea move and stack analysis" (continued)
- **Stream:** product + infra (+ shared files)
- **Related:** D-002…D-010, REQ-PERF-03/09/10, REQ-HW, REQ-LAPTOP; previous: [2026-12-13_setup_docs](2026-12-13_setup_docs.md)

## Session goal
Close the stack choice, accept requirements, create the public repo.

## Done
- C++ / Rust / Odin comparison with metrics → [STACK_ANALYSIS.md](../../03_tech/STACK_ANALYSIS.md) §1.
- Deep dives → [CLIENT.md](../../03_tech/CLIENT.md), [SERIALIZATION.md](../../03_tech/SERIALIZATION.md); version/API reference for agents → [DEPENDENCIES.md](../../03_tech/DEPENDENCIES.md) (+ summary in `CLAUDE.md`).
- User accepted: Rust (D-002), Bevy 0.20 + bevy_egui (D-003), postcard + bitcode after measurement (D-004), pure Rust only (D-005), renet (D-006), own SoA in core (D-007), MVP network rules (D-008), public GitHub (D-009), requirements v0.2 (D-010).
- Requirements v0.2: up to 165 FPS + limiter; everyone on 2015+ laptops (new REQ-LAPTOP block: throttling, battery, touchpad, HiDPI, sleep); Linux a future alternative.
- Repo: https://github.com/ilyagordienko/own_4x_game (public), branch `main`, `.gitignore` for Rust and secrets.

## Not done / in progress
- No CI (no code yet). No `rust-toolchain.toml` or Cargo workspace.

## How to verify
`git log`; `docs/README.md` — all links resolve.

## Decisions
- Minor: commits use a GitHub noreply address (local `git config` in the repo) so no personal email lands in public history.

## Breaking changes
None.

## Requests to other streams
- → perf: find a reference 2015 laptop; run an empty Bevy 0.20 window (DX12/Vulkan), measure idle and 165 FPS.
- → infra: `rust-toolchain.toml` (1.100.1), Cargo workspace per ARCHITECTURE.md, CI: `cargo check`, `clippy`, tests.
- → product/design: concept (CONCEPT.md) — next priority.

## Risks and gotchas
- Public repo: no VPN/host addresses, keys, personal data; assets only with a license (ASSETS.md).
- egui only via `bevy_egui::egui` (DEPENDENCIES.md §3.1).

## Next step
product/design session on CONCEPT.md; infra skeleton in parallel.
