# Client: what it is and what it's built on

> **Owner:** client · **Status:** decided (D-003, D-005) · **Updated:** 2026-12-13
> Agents: read §1 and §6; §2–5 are reference (how the choice was made). Requirements: REQ-PERF-03…10, REQ-HW, REQ-LAPTOP. Library metrics: [STACK_ANALYSIS.md](STACK_ANALYSIS.md) §2. Graphics backend facts checked against docs via Context7 on 2026-12-13 (wgpu, Bevy, miniquad/macroquad).

## 1. What "client" means here

The program on a player's laptop. It **doesn't decide what happens in the game** — it shows the state and takes orders.

```
┌──────────────── client (on each of the 6 laptops) ──────────────┐
│  input (mouse/touchpad/keys) → Command ──► network ──► server    │
│                                                                   │
│  core (the same library as on the server):                        │
│     GameState + all turn commands → resolve_turn → new GameState  │
│     → hash → sent to the server for comparison                    │
│                                                                   │
│  rendering + UI: draws GameState (map, units, panels)             │
└───────────────────────────────────────────────────────────────────┘
```

- **Every client computes the turn itself** with the same `core` code as the server (lockstep). Only orders travel over the network → little traffic (REQ-NET-05).
- Rendering and UI **only read** `GameState`. Client code changing state outside `Command` = a future desync.
- So the "engine" is only for **rendering, UI, input, audio and the window**. Game logic lives in `crates/core`, pure Rust, engine-free.

## 2. What the client must do (4X specifics)
| Task | Difficulty |
|---|---|
| Hex map: thousands of tiles, fog of war, borders, rivers | medium: needs batching/instancing (REQ-OPT) |
| Units, cities, icons, movement animations | easy |
| **UI: dozens of panels, lists, tooltips, research tree** | **hard — most of the work** |
| Camera: zoom, pan, minimap; touchpad-friendly (REQ-LAPTOP-03) | easy |
| Audio | easy |
| Running on 2015 laptop integrated graphics (REQ-HW-02) | depends on backend (§4) |

## 3. Pure-Rust options

### A. Bevy + bevy_egui — **chosen (D-003)**
- Full ECS engine; renders via `wgpu`; own UI `bevy_ui` plus `bevy_egui` for quick panels.
- Metrics: 50k stars; 9.85 M downloads (2.5 M in 90 days); 0.20.1, ~4 breaking releases a year.
- Pros: everything at once (window, input, hot-reloaded assets, audio, 2D/3D, camera); largest Rust-engine community and plugins (`hexx` works with Bevy); ECS suits client-side visual entities; `WgpuSettings` selects the graphics backend or disables rendering (headless tests).
- Cons: API breaks every release → pin, upgrade rarely as a separate task; heavy build (slow compile, big binary — trim unused features like 3D/PBR); `bevy_ui` still raw for complex panels → egui for tables and lists; graphics requirements in §4.

### B. macroquad (+ miniquad) — **fallback**
- Simple library (`loop { draw; next_frame().await }`); no ECS, asset system or editor.
- Metrics: 4.8k stars; 2.2 M downloads (463k in 90 days); 0.4.16, last push 2026-08-18.
- Pros: **lowest graphics requirements** — on Windows uses OpenGL 3 / 2.2 (miniquad README); few dependencies (its docs: build after `cargo clean` ~16 s on a 6-year-old x230); automatic 2D batching; built-in immediate-mode UI; deliberately avoids lifetimes → fast iteration.
- Cons: built-in UI too basic for a 4X; little ready-made (camera, assets, scenes are ours); mostly one maintainer.

### C. Fyrox
- Engine with a scene editor, version 1.0. Metrics: 9.8k stars but only 81k downloads (8.4k in 90 days).
- 3D/scene oriented, overkill for a hex strategy; small community. **Not recommended.**

### D. Own: winit + wgpu + egui
- Window (`winit`), graphics (`wgpu`, 62 M downloads), UI (`egui`, 36 M) assembled ourselves.
- Full control, smallest binary, no engine upgrades — but months before the first picture (render loop, sprite batching, fonts, input, audio, asset loading). Only if Bevy can't meet REQ-PERF/REQ-HW.

## 4. Graphics on weak laptops (REQ-HW-02)
From wgpu and Bevy docs (checked 2026-12-13):
- On Windows Bevy uses **DX12 or Vulkan** by default and picks the best available.
- **OpenGL in a native Windows app** is supported by Bevy **only via ANGLE** (`gles` feature): wgpu creates GL contexts through EGL, which on Windows only ANGLE provides.
- wgpu's DX12 backend works on Windows 10 and later.

macroquad/miniquad on Windows: OpenGL 3 and 2.2, no DX12/Vulkan.

| Player's GPU | Bevy (wgpu) | macroquad |
|---|---|---|
| Intel 6th gen+ integrated (HD 520, our REQ-HW-02), any discrete GPU from the last ~10 years | ✅ DX12/Vulkan | ✅ |
| Very old integrated graphics without DX12/Vulkan drivers (roughly pre-2015) | ⚠ only via ANGLE, harder, untested | ✅ OpenGL 2.2/3 |

> DX12/Vulkan support on specific old GPUs is from my knowledge, not verified against sources. **perf task:** run an empty Bevy app and macroquad on the reference 2015 laptop before building the client (ROADMAP M1).

Group's hardware: laptops, 2015 or newer (D-010) → Bevy fits, pending that check.

## 5. Comparison

| | Bevy + egui | macroquad | Fyrox | Own (wgpu) |
|---|---|---|---|---|
| Out of the box | high | low | high | none |
| UI for a 4X | good (egui) | weak | medium | good (egui) |
| Minimum graphics | DX12/Vulkan | OpenGL 2.2 | DX12/Vulkan (wgpu) | DX12/Vulkan |
| Compile time | long | short | long | medium |
| API stability | breaks ~4×/year | stable but slow-moving | 1.0 | ours |
| Community, examples | large | medium | small | — |
| AI chats (K7) | good, but versions get mixed up (DEPENDENCIES.md) | good | weak | good |

## 6. Recommendation (what to build)
1. **Bevy 0.20 + bevy_egui**, 2D features only, version pinned (DEPENDENCIES.md).
2. Draw hexes by instancing or one mesh per chunk, not an entity per tile — critical with thousands of tiles (REQ-PERF-03, up to 165 FPS).
3. The client keeps **only visual** ECS entities. Truth is `GameState` from `core`; the client syncs visuals from it after each resolution.
4. Render on events / reduced rate when idle (REQ-PERF-10, battery); FPS limiter (REQ-PERF-09).
5. **Fallback: macroquad** if measurements on the reference laptop miss REQ-PERF-03/REQ-HW. `core` doesn't change.

## 7. Open questions
- Verify DX12/Vulkan on a real 2015 laptop (perf).
- Reactive rendering in Bevy 0.20 (REQ-PERF-10): check the exact API on docs.rs.
- 2D or 3D hexes? (ART_AUDIO.md). 2D is simpler for weak laptops and dev speed.
