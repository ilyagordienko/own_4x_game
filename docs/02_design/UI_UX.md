# UI / UX

> **Owner:** client · **Status:** template · **Updated:** 2026-12-13

In a 4X, UI is most of the client work. Stack: Bevy 0.20 + bevy_egui (D-003, CLIENT.md).

## Principles
- Any number in the game can be hovered to see how it was computed (breakdown tooltip).
- Minimal clicks for a typical turn; a "needs attention" list (idle units, empty queues).
- Simultaneous turns → visible who has pressed Ready, and the timer.
- **Laptops (REQ-LAPTOP):** fully playable on a touchpad (no required middle button; zoom by gesture/keys; pan by drag/edge/WASD); readable at 1366×768; UI scaling 125–200%.

## Screens
| Screen | Contents | Status |
|---|---|---|
| Main menu | Host / join / settings | — |
| Lobby | Players, factions, map settings, ready state | — |
| Map (main) | Hexes, units, cities, minimap, top resource bar | — |
| City | Growth, production, buildings | — |
| Progression | Research tree | — |
| Diplomacy / chat | — | — |
| Match summary | Charts, winner | — |
| Settings | Graphics preset ("Potato"), FPS limiter (REQ-PERF-09), UI scale | — |

## Hotkeys
| Key | Action |
|---|---|

## Accessibility
- UI scale, readable fonts, player colors distinguishable for color-blind players.
