# Roadmap

> **Owner:** product · **Status:** draft · **Updated:** 2026-12-13

Every milestone ends with something you can run.

## M0 · Concept
- [ ] CONCEPT.md: pitch, setting, 2 victory conditions, match length.
- [ ] GAME_DESIGN.md: turn resolution order.

## M1 · Core (headless)
- [ ] Cargo workspace (`core`, `data`, `net`, `server`, `client`), `rust-toolchain.toml`, CI.
- [ ] Hex map from seed, units, movement, `resolve_turn`.
- [ ] State hash; test: two simulations on the same commands → identical hashes over 500 turns (random bots).
- [ ] Benchmark: pathfinding and a 6-bot turn on a large map.
- [ ] Measure a late-game snapshot on the largest map: postcard vs bitcode size after zstd (levels 3/10/19), transfer time at 256 kbit/s → decision for S2 (D-004).
- [ ] Empty Bevy 0.20 window on the reference 2015 laptop: DX12/Vulkan works, idle load, FPS (REQ-HW-02, REQ-PERF-10).

## M2 · Client on one machine
- [ ] Hex map rendering, unit selection and movement, end turn.

## M3 · Multiplayer
- [ ] Server + 2 clients over the network, simultaneous turns, hashes.
- [ ] Reconnect via snapshot, desync dump.

## M4 · Playable MVP
- [ ] Cities, resources, production, combat, progression (20–30 nodes), victory.
- [ ] First playtest with the group → PLAYTESTS.md.

## M5 · Polish
- [ ] UI tooltips, audio, assets per ASSETS.md, saves, balance.
