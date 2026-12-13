# Handoff: product/shared — project and docs setup

- **Date:** 2026-12-13
- **Who:** chat "own_4x_game: idea move and stack analysis"
- **Stream:** product (+ shared process files)
- **Related:** D-001…D-004, REQ-* v0.1

## Session goal
Move the own-4X idea out of `civ5_netcode` into its own project, pick a stack based on metrics, set up docs for parallel work by several chats and the user.

## Done
- "Path B" moved from `civ5_netcode/NOTES.md` → [BACKGROUND.md](../../01_product/BACKGROUND.md) and topic docs; `civ5_netcode/NOTES.md` keeps a pointer to `own_4x_game/README.md`.
- Stack analysis with GitHub/crates.io metrics (taken 2026-12-13) and web sources → [STACK_ANALYSIS.md](../../03_tech/STACK_ANALYSIS.md).
- Requirements v0.1 (netcode, performance, weak hardware, bad internet) → [REQUIREMENTS.md](../../01_product/REQUIREMENTS.md).
- `docs/00…05` structure, process ([WORKFLOW.md](../WORKFLOW.md), [WORKSTREAMS.md](../WORKSTREAMS.md), [handoff template](../HANDOFF_TEMPLATE.md)), root `CLAUDE.md`.
- Templates: CONCEPT, GAME_DESIGN, BALANCE, UI_UX, LORE, AI, TESTING, BUILD_RELEASE, ART_AUDIO, PLAYTESTS, GLOSSARY. Drafts: ARCHITECTURE, NETCODE, ROADMAP. Registry [ASSETS.md](../../04_art/ASSETS.md).

## Not done / in progress
- Game concept empty. No code, no git repo.

## How to verify
Open [docs/README.md](../../README.md): all links resolve.

## Decisions
- Proposed in DECISIONS.md: D-001…D-004 (own game; Rust; Bevy + bevy_egui with Godot/gdext plan B; postcard instead of bincode). Not yet confirmed by the user.
- Minor: numbered category folders; requirement IDs `REQ-<AREA>-NN`.

## Breaking changes
- Root `NOTES.md` removed; entry point is `README.md`.

## Requests to other streams
- → perf: pick a reference weak PC for REQ-HW; check which graphics APIs (via wgpu/Bevy) work on REQ-HW-02-level integrated graphics.
- → infra: `git init`, `.gitignore`, `rust-toolchain.toml`.

## Risks and gotchas
- **Don't use bincode** — unmaintained (archived, 3.0.0 deliberately fails to compile).
- Bevy breaks its API ~4 times a year — pin the version.
- REQUIREMENTS numbers are starting targets, not measurements.

## Next step
product/design session: fill [CONCEPT.md](../../01_product/CONCEPT.md) (setting, 2 victory conditions, match length), then turn resolution order in GAME_DESIGN.md. core (M1) can start in parallel — the skeleton doesn't need the concept.
