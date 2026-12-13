# Background: why our own game

> **Owner:** product · **Status:** current · **Updated:** 2026-12-13 · **Reference — don't read at session start.**
> Moved from `C:\dev\civ5_netcode\NOTES.md` ("Path B").

A group of 6 friends plays Civ 5 online, and its multiplayer is bad. "Path A" — a fork of the Civ 5 game DLL (Tournament Mod) — lives in `C:\dev\civ5_netcode`. This project is "Path B": our own game with correct netcode from the start.

## Options considered

| Option | Feasible? | What it gives |
|---|---|---|
| Rewrite Civ 5 in Rust | ❌ | Engine and networking are closed; it would also be a clone of a specific game |
| Fork the Civ 5 game DLL | ✅ | Fixes desyncs and slow AI turns in Civ 5 itself (Path A) |
| **Own original 4X in Rust** | ✅ (long) | Correct netcode from scratch, but our own content |
| Improve an open-source alternative | ✅ | Unciv (Kotlin), Freeciv / Freeciv21 (C/C++) |

Rust alone doesn't fix netcode: the problem is synchronization architecture, not the language.

## Lessons from Civ 5 multiplayer (anti-example → [REQUIREMENTS.md](REQUIREMENTS.md))
- All clients run one simulation and compare state → any nondeterminism = **desync**.
- Desync sources: float math, uninitialized variables, container iteration order, AI/UI scripts affecting gameplay.
- AI turns run sequentially → everyone waits for the slowest.
- Weak reconnect — often the whole match has to be restarted.

## Line between "ours" and "someone else's"
**4X** = eXplore, eXpand, eXploit, eXterminate (Civ, Stellaris, Endless Legend, Humankind, Old World).
Genre ideas (hexes, cities, research, turn-based play) are fine. Civilizations, techs, units, balance and UI of a specific game copied one-to-one are not. Setting, factions, resources, progression tree, victory conditions and UI are ours. Assets: [ASSETS.md](../04_art/ASSETS.md).

## Estimate
Playable prototype — weeks; Civ 5-level content — very long. Realistic MVP scope: [CONCEPT.md](CONCEPT.md), [ROADMAP.md](ROADMAP.md).
