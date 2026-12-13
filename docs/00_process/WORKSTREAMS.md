# Workstreams

> Rules: [WORKFLOW.md](WORKFLOW.md). Updated: 2026-12-13.
> "Owner now": `user` or `chat: <short name/date>`; empty = free. Status — one line.

| Stream | Zone (docs / code) | Owner now | Status | Latest handoff |
|---|---|---|---|---|
| `product` — concept, requirements, roadmap | `docs/01_product/*` | — | requirements v0.2 accepted; docs English (D-011); concept empty — decisions listed in handoff | [2026-12-13_docs_english_slim_startup](handoffs/2026-12-13_docs_english_slim_startup.md) |
| `design` — mechanics, balance | `docs/02_design/GAME_DESIGN.md`, `BALANCE.md`, `LORE.md`; later `data/` | — | templates | — |
| `core` — simulation | `docs/03_tech/ARCHITECTURE.md`, `SERIALIZATION.md` (state format); `crates/core`, `crates/data` | — | not started | — |
| `net` — netcode, server | `docs/03_tech/NETCODE.md`, `SERIALIZATION.md` (protocol); `crates/net`, `crates/server` | — | design sketch | — |
| `client` — rendering, UI | `docs/02_design/UI_UX.md`, `docs/03_tech/CLIENT.md`; `crates/client` | — | not started | — |
| `ai` — bots | `docs/03_tech/AI.md`; `crates/ai` | — | not started | — |
| `perf` — benchmarks, profiling | `docs/03_tech/TESTING.md` (performance part); `benches/` | — | not started | — |
| `infra` — build, CI, distribution | `docs/03_tech/BUILD_RELEASE.md`, `DEPENDENCIES.md` (versions); `.github/`, `rust-toolchain.toml` | — | public repo created, no CI | [2026-12-13_stack_decisions_repo](handoffs/2026-12-13_stack_decisions_repo.md) |
| `art` — style, assets, audio | `docs/04_art/*`; `assets/` | — | asset registry set up | — |
| `playtest` — playtests | `docs/05_playtests/*` | user | — | — |

Shared by all (edit with a note in your handoff): `docs/00_process/*`, `docs/README.md`, `README.md`, `CLAUDE.md`, `docs/03_tech/STACK_ANALYSIS.md`, the "Gotchas" part of `docs/03_tech/DEPENDENCIES.md`.

## Dependencies between streams
- `net`, `ai`, `client` depend on `GameState`/`Command` from `core` → format changes = "Breaking changes" in the `core` handoff.
- `design` sets the rules → `core` implements them. Until rules exist, `core` builds the skeleton (map, units, movement, hashes).
- `perf` checks REQ-PERF budgets for everyone.
