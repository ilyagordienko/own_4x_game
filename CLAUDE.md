# Instructions for Claude in this repo

An original turn-based 4X (Rust) for 6 friends. Built **in parallel by several chats and the user**; you own one workstream.
The user writes in Russian; reply in English unless asked otherwise. **All docs are English.**

## Start of session — read only this
1. Your stream's row in [docs/00_process/WORKSTREAMS.md](docs/00_process/WORKSTREAMS.md) and its **latest handoff** (`docs/00_process/handoffs/`). If the stream is unclear from the request, ask.
2. The files for your stream (table below).
3. The **index table** at the top of [DECISIONS.md](docs/00_process/DECISIONS.md) — open a full entry only if relevant.

| Stream | Read at start | Requirements section |
|---|---|---|
| product | `docs/01_product/*` | all |
| design | `docs/02_design/GAME_DESIGN.md`, `BALANCE.md` | — |
| core | `docs/03_tech/ARCHITECTURE.md`, `SERIALIZATION.md` §4–5, `DEPENDENCIES.md` | REQ-DET, REQ-PERF |
| net | `docs/03_tech/NETCODE.md`, `SERIALIZATION.md` §4–5, `DEPENDENCIES.md` | REQ-NET |
| client | `docs/03_tech/CLIENT.md` §1, §6, `docs/02_design/UI_UX.md`, `DEPENDENCIES.md` | REQ-PERF, REQ-HW, REQ-LAPTOP |
| ai | `docs/03_tech/AI.md`, `ARCHITECTURE.md` | REQ-PERF-02 |
| perf | `docs/03_tech/TESTING.md` | REQ-PERF, REQ-HW, REQ-LAPTOP |
| infra | `docs/03_tech/BUILD_RELEASE.md`, `DEPENDENCIES.md` | — |
| art | `docs/04_art/*` | — |

Requirements: [docs/01_product/REQUIREMENTS.md](docs/01_product/REQUIREMENTS.md) — read only your section.
**Reference only — search, don't read at start:** `STACK_ANALYSIS.md`, comparison parts of `CLIENT.md` / `SERIALIZATION.md`, `BACKGROUND.md`, old handoffs.

## End of session
Handoff (≤ ~40 lines) per [HANDOFF_TEMPLATE.md](docs/00_process/HANDOFF_TEMPLATE.md) + update your WORKSTREAMS row. Handoffs are **local only** (gitignored) — never commit them. Full rules: [WORKFLOW.md](docs/00_process/WORKFLOW.md) (read when writing the handoff or when unsure).

## Hard rules
- Stay in your stream's zone; touch others' files only for small fixes, noted in the handoff.
- Big decisions → DECISIONS.md as `proposed`; only the user sets `accepted`.
- `crates/core` is deterministic: no float, no randomly-seeded `HashMap`, RNG only from game state, parallel results merged in fixed order.
- Performance is measured (Tracy, `criterion`); REQ-PERF budgets hold. Target: 2015 laptops, bad internet, up to 165 FPS.
- Original content only; every third-party asset goes in [ASSETS.md](docs/04_art/ASSETS.md) with its license. Repo is **public**: no secrets, personal data or host/VPN addresses.

## Dependencies and APIs — before any library code
See [DEPENDENCIES.md](docs/03_tech/DEPENDENCIES.md). In short:
- Pinned versions (Bevy **0.20.1**, bevy_egui 0.43.2, postcard 1.2.0, …). Take APIs from docs.rs **for our version** (`https://docs.rs/<crate>/<version>/`) or Context7 with `version` — not from memory.
- Bevy 0.20 has no `*Bundle` (use required components) and no `EventReader/EventWriter` for buffered events (now `MessageReader/MessageWriter`).
- Never add `egui` directly — only `use bevy_egui::egui;` (bevy_egui pulls egui 0.36, not the latest 0.38).
- `bincode` is banned; Bevy is banned in `core`/`net`/`server`.
- No drive-by version bumps; new dependency → DECISIONS.md.
- "Done" only after `cargo check --workspace` passes.

## Style
Docs and code in English. Reference IDs (`REQ-…`, `D-…`). Absolute dates.
