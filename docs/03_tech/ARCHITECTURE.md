# Architecture

> **Owner:** core · **Status:** draft · **Updated:** 2026-12-13

Stack rationale: [STACK_ANALYSIS.md](STACK_ANALYSIS.md) (reference). Versions and APIs: [DEPENDENCIES.md](DEPENDENCIES.md).

## Cargo workspace
```
crates/
  core/     — deterministic simulation: state, commands, turn resolution. No I/O, no float, no engine.
  data/     — loads balance data (RON) → core types
  net/      — protocol, lockstep, hashes, snapshots, reconnect
  ai/       — AI: reads state, emits commands (like a player)
  server/   — match host (headless binary)
  client/   — Bevy + bevy_egui: hex map rendering, UI, input
tools/      — utilities (map generator, snapshot viewer, desync diff)
```

Dependency direction: `client, server → net → core`; `ai → core`; `core` depends on nothing game-related.

## Model
- `GameState` — the whole match state. Serialized whole with postcard (snapshot).
- `Command` — a player order (enum). The only way to change state.
- `fn resolve_turn(state, commands_by_player) -> (state', events)` — a pure function.
- `Event` — what happened (for client animations and logs); never affects state.
- Entity storage: own SoA/arena, no `bevy_ecs` (D-007).

## Determinism rules (hard)
1. No `f32/f64` in `core` (only `fixed` / integers). Enforced by `clippy` `disallowed_types` + `#![deny(clippy::float_arithmetic)]`.
2. No randomly-seeded `HashMap/HashSet` in state — `BTreeMap` / `IndexMap` / sorted `Vec`.
3. RNG only `rand_chacha` from state (match seed + turn number); no `thread_rng`/`rng()`.
4. Parallel work (AI, paths) → results merged in a fixed order (by player id).
5. Time/clocks/input never enter `core`.
6. Entity IDs are monotonic counters in state, not pointers/addresses (and never Bevy `Entity`).
