# Testing and profiling

> **Owner:** perf / core · **Status:** template · **Updated:** 2026-12-13

## Determinism (most important)
- **Double run:** one match twice with the same seed and commands → hashes match every turn.
- **Cross-machine:** same on different PCs/OS/CPUs (Intel vs AMD; Linux later) — CI matrix.
- **Round-trip:** `state → postcard → state` gives the same hash.
- **Golden files:** reference serialized states in the repo; test fails if bytes change without a `format_version` bump (SERIALIZATION.md).
- **Fuzzing:** random bots, thousands of turns.
- Lints: no float and no `HashMap` in `core` (ARCHITECTURE.md).

## Regular tests
- Unit tests for rules (movement, combat, growth) — `cargo nextest`.
- Snapshot tests (`insta`) for map generation from seed.

## Performance
- Tracy (`tracy-client`) — zones on `resolve_turn`, AI, pathfinding.
- Budgets: REQ-PERF-01/02/07 as automated `criterion` benchmarks; regression > 10% fails CI.
- Laptops (REQ-LAPTOP-01): measure after 30 min warm-up, on battery and on AC.
- Client: FPS at 60/165 cap and idle load (REQ-PERF-03, REQ-PERF-10) on the reference 2015 laptop.

## Network
- Local test with latency/loss emulation (`clumsy` on Windows) at REQ-NET-04 values.
