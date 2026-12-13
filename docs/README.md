# Documentation

**Agents start at [../CLAUDE.md](../CLAUDE.md)** — it says which few files your stream reads. Don't read this whole catalog. Process rules: [00_process/WORKFLOW.md](00_process/WORKFLOW.md).

```
docs/
  00_process/    how we work: rules, streams, handoffs, decisions, glossary
  01_product/    why and what: background, requirements, concept, roadmap
  02_design/     game design: mechanics, balance, UI/UX, lore
  03_tech/       tech: stack, architecture, netcode, AI, tests, build
  04_art/        art, audio, asset and license registry
  05_playtests/  playtest reports
```

## Catalog
| Doc | About | Owner stream |
|---|---|---|
| **00_process** | | |
| [WORKFLOW.md](00_process/WORKFLOW.md) | Parallel-work rules, session checklists | shared |
| [WORKSTREAMS.md](00_process/WORKSTREAMS.md) | Streams: zones, owner, status, latest handoff | shared |
| [HANDOFF_TEMPLATE.md](00_process/HANDOFF_TEMPLATE.md) | Handoff template | shared |
| [handoffs/](00_process/handoffs/) | Session handoffs (local only, gitignored) | all |
| [DECISIONS.md](00_process/DECISIONS.md) | Decision log (D-xxx), index on top | user accepts |
| [GLOSSARY.md](00_process/GLOSSARY.md) | Terms | all |
| **01_product** | | |
| [REQUIREMENTS.md](01_product/REQUIREMENTS.md) | **Core requirements** (REQ-NET/PERF/HW/LAPTOP/DET) | product |
| [CONCEPT.md](01_product/CONCEPT.md) | Pitch, setting, factions, victory | product |
| [ROADMAP.md](01_product/ROADMAP.md) | Milestones M0–M5 | product |
| [BACKGROUND.md](01_product/BACKGROUND.md) | Why our own game, Civ 5 lessons — *reference* | product |
| **02_design** | | |
| [GAME_DESIGN.md](02_design/GAME_DESIGN.md) | Mechanics (rules) | design |
| [BALANCE.md](02_design/BALANCE.md) | Numbers, formulas, balance log | design |
| [UI_UX.md](02_design/UI_UX.md) | Screens, tooltips, hotkeys | client |
| [LORE.md](02_design/LORE.md) | World, names, texts | design |
| **03_tech** | | |
| [DEPENDENCIES.md](03_tech/DEPENDENCIES.md) | **Crate versions, compatibility, Bevy API changes — read before any code** | infra + all |
| [ARCHITECTURE.md](03_tech/ARCHITECTURE.md) | Crates, model, determinism rules | core |
| [NETCODE.md](03_tech/NETCODE.md) | Turn protocol, hashes, desync, reconnect | net |
| [CLIENT.md](03_tech/CLIENT.md) | Client role, Bevy choice, graphics on weak laptops (§1, §6 required; rest reference) | client |
| [SERIALIZATION.md](03_tech/SERIALIZATION.md) | Formats, versioning, hash (§4–5 required; rest reference) | core + net |
| [AI.md](03_tech/AI.md) | Bots | ai |
| [TESTING.md](03_tech/TESTING.md) | Determinism tests, benchmarks, profiling | perf / core |
| [BUILD_RELEASE.md](03_tech/BUILD_RELEASE.md) | Build, versions, distribution to 6 players | infra |
| [STACK_ANALYSIS.md](03_tech/STACK_ANALYSIS.md) | Language/library choice with metrics — *reference* | shared |
| **04_art** | | |
| [ART_AUDIO.md](04_art/ART_AUDIO.md) | Visual style, audio | art |
| [ASSETS.md](04_art/ASSETS.md) | Asset and license registry | art |
| **05_playtests** | | |
| [PLAYTESTS.md](05_playtests/PLAYTESTS.md) | Playtest template and reports | playtest |

## Where to write
- Decided something → [DECISIONS.md](00_process/DECISIONS.md)
- Mechanic changed → [GAME_DESIGN.md](02_design/GAME_DESIGN.md); a number → [BALANCE.md](02_design/BALANCE.md)
- Added an asset → [ASSETS.md](04_art/ASSETS.md)
- Session over → handoff in [handoffs/](00_process/handoffs/) + [WORKSTREAMS.md](00_process/WORKSTREAMS.md)
