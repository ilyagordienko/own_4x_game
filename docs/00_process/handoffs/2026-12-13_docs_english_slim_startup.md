# Handoff: shared — docs in English, slim startup path

- **Date:** 2026-12-13
- **Who:** chat "own_4x_game: idea move and stack analysis" (continued)
- **Stream:** shared (process files) + product
- **Related:** D-011; previous: [2026-12-13_stack_decisions_repo](2026-12-13_stack_decisions_repo.md)

## Goal
Cut tokens spent on docs: translate everything to English, make session startup read only what a stream needs.

## Done
- All docs and both earlier handoffs translated to English; prose tightened; IDs, metrics, sources and links kept.
- [CLAUDE.md](../../../CLAUDE.md) is the single entry point: per-stream reading map, hard rules, dependency rules. Agents read only their REQ section.
- [DECISIONS.md](../DECISIONS.md) has an index on top (D-001…D-011, all `accepted`).
- Reference-only docs marked in headers: STACK_ANALYSIS, BACKGROUND, CLIENT §2–5, SERIALIZATION §1–3/§7.
- ROADMAP M1 gained: `rust-toolchain.toml` + CI, empty Bevy window test on a 2015 laptop.
- Pushed: commit `bc59498` on `main`.

## Not done / in progress
- Nothing in progress. No code yet.

## How to verify
Link checker: 0 broken; no Cyrillic in `*.md`; no personal data. A core session reads ~15–20k chars at start (was ~39k).

## Decisions
- D-011 accepted by the user (docs in English, slim startup).
- Minor: no attribution / co-author lines in commits or PRs (WORKFLOW.md).

## Breaking changes
- Docs language is English; entry for agents is `CLAUDE.md`, not `docs/README.md`.

## Requests to other streams
- → product/design: concept questions below — they block GAME_DESIGN and the core rules.
- → perf: find the reference 2015 laptop (REQ-HW); run an empty Bevy 0.20 window.
- → infra: `rust-toolchain.toml` (1.100.1), Cargo workspace per ARCHITECTURE.md, CI.

## Risks and gotchas
- Russian costs ~2–3× the tokens of English on Claude (third-party tests, not official) — keep docs English.

## Next step — decisions waiting on the user
1. **Concept (CONCEPT.md):** setting; 1–2 signature mechanics; 2 victory conditions; match length (one evening vs several sessions).
2. **Turn rules (GAME_DESIGN.md):** turn timer length; resolution order; simultaneous-move conflicts; combat deterministic or seeded RNG.
3. **Art:** 2D or 3D hexes (ART_AUDIO.md; 2D is lighter on 2015 laptops).
4. **Saves:** must they survive game updates? (SERIALIZATION.md §8; "no" = no migrations.)
5. **Reference laptop:** who in the group has a ~2015 laptop (i3-6100U / HD 520 class)?
6. **Go-ahead for infra/core:** start the Cargo workspace + CI now (doesn't need the concept).
