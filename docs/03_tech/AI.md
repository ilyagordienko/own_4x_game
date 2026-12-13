# AI

> **Owner:** ai · **Status:** template · **Updated:** 2026-12-13

Low priority: humans play. **In MVP, AI is for tests only** (random bots for determinism and load), D-008. Filling slots and replacing AFK players — later.

## Principles
- AI is just a player: reads `GameState` (respecting its fog of war), emits `Vec<Command>`.
- Deterministic: its own RNG stream from the match seed and player id.
- Computed in parallel (`rayon`) for all bots while humans think (REQ-PERF-02).
- Time budget: _TODO_ ms per bot per turn.

## Levels
1. Random bot (fuzzing and determinism tests).
2. Scripted (priorities: expand → defend → attack).
3. Utility AI / position evaluation — later.

## Pathfinding
- A* on hexes (`hexx`, integer parts only in `core` — DEPENDENCIES.md §3.2), path cache, hierarchical later.

## Metrics
- Bot turn time (Tracy zones), bot-vs-bot win rates.
