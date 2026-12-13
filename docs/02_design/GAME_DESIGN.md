# Game design (mechanics)

> **Owner:** design · **Status:** template · **Updated:** 2026-12-13

No numbers here — they live in [BALANCE.md](BALANCE.md). This file holds the rules.

## Turn
- Simultaneous turns: everyone gives orders → timer / everyone Ready → resolution.
- Turn timer length and what happens when everyone is Ready early: _TODO_ (D-008: AFK skips the turn on timeout).
- Resolution order within a turn (matters for determinism and fairness): _TODO_ (e.g. movement → combat → cities → research → events).
- Conflicts between simultaneous actions (two units into one tile, attacking a unit that's leaving): _TODO rule_.

## Map
- Hexes (pointy-top / flat-top: _TODO_), size for 6 players: _TODO_.
- Terrain types, elevation, rivers, resources.
- Fog of war: unknown / explored / visible.
- Generation: seed → deterministic (same seed = same map for everyone).

## Cities and territory
- Founding, growth, borders.
- Production (queue), buildings.

## Economy
- Resources (3–4 in MVP): _TODO_.
- Where they come from, what they're spent on, storage/trade or not.

## Units
- 5–8 types in MVP: scout, settler, worker/builder, 2–3 military.
- Movement points, zone of control, stacking (1 military per tile?).

## Combat
- Deterministic or with (seeded) RNG? _TODO_.
- Formula — in BALANCE.md.

## Progression (research)
- 20–30 nodes in MVP, our own theme (not a copy of Civ's tree).

## Diplomacy (minimal)
- War / peace / alliance between humans; chat.

## Victory and defeat
- See CONCEPT.md.

## Open questions
- _TODO_
