# Core requirements

> **Owner:** user · **Status:** accepted v0.2 (D-010) · **Updated:** 2026-12-13
> Every requirement has an ID — cite it in tasks, commits, handoffs (`REQ-NET-03`). **Agents: read only your section** (map in CLAUDE.md).
> Numbers are **starting targets**, refined after M1 benchmarks ([ROADMAP.md](ROADMAP.md)). Only the owner changes them; a change → entry in [DECISIONS.md](../00_process/DECISIONS.md).

## Priorities (in order)
1. **Netcode without desyncs or hangs** — the reason the project exists (Civ 5 is the anti-example).
2. **Performance** — turns don't wait, the client doesn't stutter.
3. **Runs on weak laptops and bad internet.**
4. Everything else (content, looks) comes after.

If a feature conflicts with 1–3, the feature is cut or simplified, not the requirement.

---

## REQ-NET · Networking and multiplayer

| ID | Requirement | Target | How we check |
|---|---|---|---|
| REQ-NET-01 | No silent desyncs | Divergence detected **in the same turn** via hash | Double-run test, hash every turn |
| REQ-NET-02 | Desync recovers without restarting the match | Auto-recovery from snapshot ≤ 10 s | Test with deliberately corrupted state |
| REQ-NET-03 | Reconnect after a drop | Back in the match ≤ 15 s after the connection returns, others don't restart | Test: pull the network for 60 s |
| REQ-NET-04 | Bad internet doesn't break the game | Playable at 500 ms RTT, 5% loss, 256 kbit/s | Emulation (`clumsy`) in CI/manual test |
| REQ-NET-05 | Low traffic | Turn commands ≤ 4 KB per player; reconnect snapshot ≤ 1 MB (compressed) | Server log counters |
| REQ-NET-06 | One slow player doesn't block others | Turn timer; AFK/disconnected → turn skipped (AI takeover later, D-008) | Test with a frozen client |
| REQ-NET-07 | No port forwarding | Connect via VPN overlay (ZeroTier/Tailscale) at first; relay later | Manual test with 6 players |
| REQ-NET-08 | Incompatible versions never meet in a match | Protocol version + data hash checked on connect | Handshake test |
| REQ-NET-09 | Nothing tied to Steam | Own transport, own host | — |

## REQ-PERF · Performance

| ID | Requirement | Target on minimum spec (REQ-HW) | How we check |
|---|---|---|---|
| REQ-PERF-01 | Turn resolution (whole simulation) | ≤ 100 ms on the largest map, 6 players, turn 300 | `criterion` benchmark + Tracy |
| REQ-PERF-02 | AI never makes people wait | AI computes **during** the humans' turn; after everyone is Ready, wait ≤ 1 s | Tracy zones |
| REQ-PERF-03 | Smooth client | **Up to 165 FPS supported** (144–165 Hz screens): minimum spec ≥ 60 FPS target, ≥ 30 floor; laptop with a discrete GPU — 165 FPS at 1080p in the "late game" scene | Frame counter, "late game" test scene |
| REQ-PERF-04 | No hitches | No frame > 100 ms in normal play (heavy work in background/chunks) | Tracy, long-frame log |
| REQ-PERF-05 | Memory | ≤ 1.5 GB RAM client, ≤ 512 MB server | Task Manager / metrics |
| REQ-PERF-06 | Startup and loading | Start ≤ 10 s, load save ≤ 3 s | Manual timing |
| REQ-PERF-07 | Late game doesn't degrade | Turn 300 time ≤ 2× turn 10 | Long bot-match benchmark |
| REQ-PERF-08 | Build size | ≤ 300 MB archive | CI |
| REQ-PERF-09 | FPS limiter | 30 / 60 / 120 / 144 / 165 / unlimited + V-Sync; default = screen refresh rate | Client settings |
| REQ-PERF-10 | Don't drain the battery | When nothing on screen changes (thinking over a turn) — render on events / reduced rate, not 165 idle frames | CPU/GPU load at idle |

## REQ-HW · Minimum hardware ("potato")

| ID | Requirement | Target |
|---|---|---|
| REQ-HW-01 | CPU | **2015 laptop:** 2 cores / 4 threads, mobile (Core i3-6100U class, 15 W) |
| REQ-HW-02 | GPU | Integrated graphics of a 2015 laptop (Intel HD 520 class) — **verify DX12/Vulkan on real hardware** (CLIENT.md §4) |
| REQ-HW-03 | RAM | 4 GB total system |
| REQ-HW-04 | OS | Windows 10/11 x64 — primary. **Linux — future alternative** (not MVP; avoid Windows-only choices without need) |
| REQ-HW-05 | Disk | HDD — loading still meets REQ-PERF-06 |
| REQ-HW-06 | Graphics settings | "Potato" preset: no shadows/post-processing, lower render resolution, FPS cap |

We need a **reference weak laptop** with these specs for regular measurements (a VM won't do — no real iGPU or throttling). _TODO: find one — someone in the group or used._

## REQ-LAPTOP · Laptops (all players use laptops)

| ID | Requirement | Target |
|---|---|---|
| REQ-LAPTOP-01 | Throttling | REQ-PERF budgets hold **after 30 min of play** (hot laptop), not just cold |
| REQ-LAPTOP-02 | Battery | Playable on battery without dropping below the REQ-PERF-03 floor; idle between turns — no load (REQ-PERF-10) |
| REQ-LAPTOP-03 | Touchpad | Whole game playable on a touchpad: no required middle mouse button; zoom by gesture/keys; pan by drag/screen edge/WASD |
| REQ-LAPTOP-04 | Screens | 1366×768 minimum, 1080p primary; UI scaling for HiDPI (125–200%) |
| REQ-LAPTOP-05 | Wi-Fi | Jitter and loss on Wi-Fi — covered by REQ-NET-04 |
| REQ-LAPTOP-06 | Sleep/lid | Lid closed / laptop asleep → on return, reconnect per REQ-NET-03 without restarting the match |

## REQ-DET · Determinism (technical consequences of REQ-NET-01)

| ID | Requirement |
|---|---|
| REQ-DET-01 | No float in the simulation — fixed-point and integers only |
| REQ-DET-02 | Stable iteration order (no randomly-seeded hash tables in state) |
| REQ-DET-03 | All RNG seeded, taken from match state |
| REQ-DET-04 | Parallel computations merged in a fixed order |
| REQ-DET-05 | Identical results on Intel/AMD, Windows/Linux — checked by a cross-machine test |

Implementation details: [ARCHITECTURE.md](../03_tech/ARCHITECTURE.md), [NETCODE.md](../03_tech/NETCODE.md).

## REQ-OPT · Optimization principles
- **Measure, don't guess:** Tracy from day one; every optimization comes with before/after numbers in the PR or handoff.
- **Budgets as tests:** REQ-PERF-01/02/07 are automated benchmarks; a regression > 10% fails CI.
- **Data-oriented:** dense arrays (SoA), no needless allocations in hot loops, no `Box<dyn>` in the simulation.
- **Parallelism where it doesn't break determinism:** AI, pathfinding, map generation (`rayon`).
- **Client draws only what's visible:** culling, batching/instancing hexes, texture atlases.
- **Network carries only commands**; full state only on reconnect/desync.

## Out of scope (deliberately)
- Browser/mobile version.
- Matchmaking, ranking, anti-cheat beyond hash checks.
- More than 6 players.
