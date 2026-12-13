# own_4x_game

An original turn-based 4X strategy game for a group of 6 friends: private, no monetization. Priorities: **netcode without desyncs**, **performance**, running on **weak laptops and bad internet**.

## Status (2026-12-13)
- No code yet. Docs, process and public repo are set up.
- Stack accepted: Rust; client Bevy 0.20 + bevy_egui; networking renet; serialization postcard (D-002…D-007) — [decisions](docs/00_process/DECISIONS.md), [rationale with metrics](docs/03_tech/STACK_ANALYSIS.md), [versions and APIs](docs/03_tech/DEPENDENCIES.md).
- Requirements v0.2 accepted: up to 165 FPS, 2015+ laptops, bad internet — [REQUIREMENTS.md](docs/01_product/REQUIREMENTS.md).
- Concept (setting, mechanics) **not designed yet** — next step.

## Where to start
| You are | Read |
|---|---|
| A new chat / agent | [CLAUDE.md](CLAUDE.md) — the slim startup path for your stream |
| A person joining | [docs/README.md](docs/README.md) → [WORKFLOW.md](docs/00_process/WORKFLOW.md) |
| Want the why | [BACKGROUND.md](docs/01_product/BACKGROUND.md) |
| Want the plan | [ROADMAP.md](docs/01_product/ROADMAP.md) |

## Next steps
1. **product/design:** concept — setting, resources, 2 victory conditions, match length ([CONCEPT.md](docs/01_product/CONCEPT.md)).
2. **core:** Cargo workspace, hex map from seed, fixed-point, state hash, "two simulations → one hash" test (M1).
3. **perf:** find a reference 2015 laptop (REQ-HW) and run an empty Bevy window on it.

Related project (separate, not in this repo): fixing Civ 5's own multiplayer via its game DLL ("Path A").
