# Decision log

> **Owner:** everyone (the user accepts) · **Status:** maintained · **Updated:** 2026-12-13

Statuses: `proposed` → `accepted` (set by the user) / `rejected` / `superseded by D-xxx`. Newest first. Agents: read the **index**; open an entry only when relevant.

## Index
| ID | Decision | Status |
|---|---|---|
| D-011 | Docs in English; slim startup path via CLAUDE.md | accepted |
| D-010 | Requirements v0.2: up to 165 FPS, 2015 laptops, Linux later | accepted |
| D-009 | Public GitHub repo + GitHub Actions | accepted |
| D-008 | MVP network rules: player-hosted, no host migration, turn timer, AI only for tests | accepted |
| D-007 | Core entity storage: own SoA/arena, no bevy_ecs | accepted |
| D-006 | Networking: renet 2.x (quinn as fallback) | accepted |
| D-005 | Client in pure Rust (no Godot) | accepted |
| D-004 | Serialization: postcard; bitcode for network snapshots after M1 measurement | accepted |
| D-003 | Client: Bevy 0.20 + bevy_egui; fallback macroquad | accepted |
| D-002 | Language: Rust | accepted |
| D-001 | Own original 4X instead of rewriting Civ 5 | accepted |

---

## D-011 · 2026-12-13 · Docs in English; slim startup path
- **Status:** accepted
- **What:** all docs translated to English (Cyrillic costs more tokens per character). `CLAUDE.md` is the single entry point with a per-stream reading map; DECISIONS has an index; agents read only their REQ section; analysis docs are reference-only.
- **Why:** every session reads docs at start; this cuts the startup read roughly 3× plus the per-character cost.

## D-010 · 2026-12-13 · Requirements v0.2
- **Status:** accepted
- **What:** all players use laptops; minimum hardware is a 2015 laptop (Core i3 6th gen class + Intel HD 520); client supports up to 165 FPS (144–165 Hz screens); Windows is primary, Linux a future alternative (not MVP). REQUIREMENTS numbers accepted as targets, verified by M1–M2 measurements.
- See: 01_product/REQUIREMENTS.md (REQ-PERF-03, REQ-HW, REQ-LAPTOP).

## D-009 · 2026-12-13 · Public GitHub repo + GitHub Actions
- **Status:** accepted
- **What:** code and docs in a public GitHub repo; CI and release builds via GitHub Actions.
- **Consequence:** no personal data, keys or VPN/host addresses in the repo; assets only with a license recorded in ASSETS.md (public repo = distribution).

## D-008 · 2026-12-13 · MVP network rules
- **Status:** accepted
- **What:** one player hosts the match; connectivity via a VPN overlay (ZeroTier/Tailscale); no host migration in MVP; a turn timer exists (length in GAME_DESIGN); a disconnected/AFK player skips the turn on timeout; AI takeover only once AI exists.
- **AI in MVP:** tests only (random bots for determinism and load), not filling slots.

## D-007 · 2026-12-13 · Core entity storage: own SoA/arena, no bevy_ecs
- **Status:** accepted
- **Why:** guaranteed iteration order (REQ-DET-02) and an engine-free core; dense arrays serve REQ-OPT.

## D-006 · 2026-12-13 · Networking: renet
- **Status:** accepted
- **What:** `renet` 2.x + `renet_netcode` (server/client), `bevy_renet` in the client. quinn is the fallback.
- **Why:** reliable/unreliable channels out of the box, simpler than quinn, works with Bevy 0.20 (STACK_ANALYSIS.md §3).

## D-005 · 2026-12-13 · Client in pure Rust (no Godot)
- **Status:** accepted
- **What:** client is Rust only; "Rust core + Godot via gdext" dropped. Supersedes the plan-B part of D-003.
- **Why:** one language, one build, one toolchain for all streams and AI chats.

## D-004 · 2026-12-13 · Serialization: postcard primary, bitcode for network snapshots after measurement
- **Status:** accepted
- **Decision:** postcard for commands, hash, saves, replays and snapshots by default. bitcode for network snapshots (S2) only if the M1 measurement shows a noticeable reconnect-time win (on mk48: 850 KB vs 1,041 KB after zstd ≈ 26.6 s vs 32.5 s at 256 kbit/s). Serialization speed (1–2 ms difference) doesn't matter.
- **Why not bincode:** unmaintained (repo archived, 3.0.0 is a tombstone, RUSTSEC-2025-0141).
- **Also:** zstd for snapshots and saves; RON for balance data.
- **Alternatives:** bitcode (smaller, but format not stable across major versions — network only); rkyv (zero-copy, larger) — not needed now.
- See: 03_tech/SERIALIZATION.md.

## D-003 · 2026-12-13 · Client: Bevy + bevy_egui, fallback macroquad
- **Status:** accepted; Godot plan B superseded by D-005
- **Why:** Bevy has everything out of the box (render, input, assets, audio); egui covers 4X UI; core is engine-free, so the client is replaceable.
- **Risk:** Bevy breaks its API ~4 times a year → pin the version. On Windows Bevy needs DX12/Vulkan (OpenGL only via ANGLE) — verify on the group's laptops.
- **Fallback:** macroquad (OpenGL 2.2/3) if measurements on weak hardware miss REQ-PERF-03 / REQ-HW.
- See: 03_tech/CLIENT.md; metrics in STACK_ANALYSIS.md §2.

## D-002 · 2026-12-13 · Language: Rust
- **Status:** accepted
- **Why:** speed ≈ C++ (Benchmarks Game, ±10%), but no UB or uninitialized variables — the bug classes behind desyncs; safe parallelism.
- **Alternatives:** C++ (same speed, no memory guarantees); Odin (faster iteration, but no ready netcode, no protection from data races and use-after-free, weaker AI-chat support). Weighted score: C++ 36 / Rust 45 / Odin 33 (STACK_ANALYSIS.md §1).

## D-001 · 2026-12-13 · Own original 4X instead of rewriting Civ 5
- **Status:** accepted
- **Why:** Civ 5's engine and networking are closed; copying a specific game is not acceptable. Fixing Civ 5 continues separately (Path A, `../civ5_netcode`).
