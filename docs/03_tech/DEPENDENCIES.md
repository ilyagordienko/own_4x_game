# Dependencies and API versions — reference for agents

> **Owner:** infra (versions) + everyone (§4 "Gotchas") · **Status:** current · **Updated:** 2026-12-13
> Why: AI chats write code from memory, and memory is a mix of old versions (especially Bevy, whose API breaks every release). Here: **which versions we use**, **where their correct docs are**, and **what changed** compared to what the model "remembers".
> Versions from the crates.io API on 2026-12-13; Bevy API changes checked against docs (Context7 / docs.rs / migration guides).
> Once code exists: **source of truth is `Cargo.toml` (`[workspace.dependencies]`)**; this file must match it.

## 0. Rules for agents (mandatory)
1. **No APIs from memory** for Bevy, bevy_egui, egui, hexx, renet, postcard, rand. Before coding, open the docs for **exactly our version**:
   - `https://docs.rs/<crate>/<version from the table>/` (e.g. https://docs.rs/bevy/0.20.1/);
   - or Context7 with `version`. ⚠ Context7 may say "no docs for this version, serving current" — read that note and cross-check docs.rs;
   - or locally `cargo doc --open -p <crate>` (exactly our version).
2. **No new dependency** without a DECISIONS.md entry (except test-only dev-dependencies in your zone, noted in the handoff).
3. **No drive-by upgrades.** An upgrade is a separate `infra` task: migration guide → fixes → determinism tests and benchmarks green → update this file → handoff with "Breaking changes".
4. **Code must compile before "done":** `cargo check --workspace` (+ `cargo clippy`). A compile error is the best detector of outdated APIs: don't guess-fix, go to docs.rs for our version.
5. If an internet example or a model's answer disagrees with docs.rs for our version — **trust docs.rs**.
6. Found a new gotcha → add it to §4.

## 1. Toolchain

| What | Version | Note |
|---|---|---|
| Rust stable | **1.100.1** (2026-11-25) | pinned in `rust-toolchain.toml` |
| Bevy 0.20.1 MSRV | 1.97.1 | — |
| Edition | 2024 | — |

## 2. Pinned versions

| Crate | Version | Released | MSRV | Allowed in | Purpose |
|---|---|---|---|---|---|
| `bevy` | **0.20.1** | 2026-10-28 | 1.97.1 | **`client` only** (and `tools`) | client engine (D-003) |
| `bevy_egui` | **0.43.2** | 2026-12-11 | 1.95 | `client` | UI panels |
| `egui` | **0.36.x — only via `bevy_egui::egui`** | — | — | `client` | ⚠ see 3.1 |
| `hexx` | **0.26.0** | 2026-11-29 | — | `core` (no float parts), `client` | hex coordinates, see 3.2 |
| `renet` | **2.0.1** | 2026-10-30 | — | `net`, `server` | transport (D-006) |
| `renet_netcode` | 2.0.1 | 2026-10-30 | — | `net`, `server` | netcode transport for renet |
| `bevy_renet` | 6.0.0 | 2026-10-30 | — | `client` | renet ↔ Bevy glue |
| `serde` | 1.0.230 | 2026-12-08 | 1.71 | everywhere | serialization derives |
| `postcard` | **1.2.0** | 2026-11-21 | 1.88 | `core`, `net` | format (D-004, SERIALIZATION.md) |
| `bitcode` | 0.6.9 — **candidate**, add only after the M1 measurement (D-004) | 2025-12-18 | — | `net` (network snapshots); **never for saves** — format not stable across major versions | compact snapshots |
| `ron` | 0.12.3 | 2026-10-28 | 1.64 | `data`, `tools` | balance data |
| `zstd` | 0.14.5 | 2026-11-24 | 1.64 | `net` | snapshot compression |
| `xxhash-rust` | 0.8.21 | 2026-11-15 | — | `core` | state hash |
| `fixed` | 1.31.0 | 2026-03-20 | 1.93 | `core` | fixed-point instead of float |
| `rand_chacha` | 0.10.0 | 2026-02-02 | 1.85 | `core` | deterministic RNG |
| `rand_core` | 0.10.1 | 2026-04-13 | 1.85 | `core` | RNG traits (pairs with rand_chacha 0.10) |
| `indexmap` | 2.15.0 | 2026-12-12 | 1.85 | `core` | ordered map |
| `rayon` | 1.12.0 | 2026-04-14 | 1.80 | `ai`, `core` (fixed merge order only) | parallelism |
| `tracy-client` | 0.19.1 | 2026-11-27 | 1.70 | all (behind a `profile` feature) | profiling |
| `thiserror` | 2.0.21 | 2026-09-23 | 1.77 | libraries | error types |
| `anyhow` | 1.0.105 | 2026-11-23 | 1.68 | binaries (`server`, `client`, `tools`) | top-level errors |
| `criterion` | 0.8.2 | 2026-02-04 | 1.86 | dev / `benches` | benchmarks (REQ-PERF) |
| `insta` | 1.49.0 | 2026-10-03 | 1.66 | dev | snapshot tests |

**Banned:**
| What | Why | Instead |
|---|---|---|
| `bincode` | unmaintained (archived, RUSTSEC-2025-0141) | `postcard` |
| `bevy` / `bevy_*` in `core`, `net`, `server` | simulation is engine-free (ARCHITECTURE.md) | — |
| `std::collections::HashMap/HashSet` in `core` state | random order → desync | `BTreeMap`, `IndexMap`, `Vec` |
| `f32/f64` in `core` | nondeterministic across machines (REQ-DET-01) | `fixed`, integers |
| `rand::thread_rng()` / `rand::rng()` in `core` | unseeded RNG | `ChaCha*Rng` from state |

## 3. Compatibility — verified from crates.io dependency data

```
bevy 0.20.x
 ├─ bevy_egui 0.43.x ── egui ^0.36   ← NOT the latest egui 0.38!
 ├─ hexx 0.26 ("bevy" feature → bevy_ecs/bevy_reflect ^0.20; glam ^0.33)
 └─ bevy_renet 6.0 ── renet ^2.0.1
rand_chacha 0.10 ── rand_core 0.10
```

### 3.1 egui: the main trap
- The latest `egui` on crates.io is 0.38, but `bevy_egui 0.43.2` depends on **`egui ^0.36`**.
- Adding `egui = "0.38"` to `Cargo.toml` puts **two different egui** in the build; types won't match ("expected `egui::Context`, found `egui::Context`").
- **Rule:** never add `egui` to `Cargo.toml`. Import via re-export: `use bevy_egui::egui;`. Docs: https://docs.rs/egui/0.36, integration examples: https://docs.rs/bevy_egui/0.43.2/.

### 3.2 hexx: float inside
- `hexx` depends on `glam` (float vectors) **non-optionally**. `Hex` coordinates are integers (`i32`), but pixel layout (`HexLayout`), meshes etc. are `f32`.
- **Allowed in `core`:** `Hex`, neighbors, distances, rings/spirals, directions — integer operations.
- **Not in `core`:** `HexLayout`, world-coordinate conversion, meshes — `client` only.
- Default features: `algorithms`, `mesh`, `grid`. For `core`: `default-features = false` + what's needed (`algorithms` — **verify** the algorithms we use don't compute in float; `serde`). The `bevy` feature only in `client`.

## 4. Gotchas: Bevy changes vs the model's "memory"

Models often remember Bevy 0.10–0.14. We use **0.20**. Most common mistakes:

| Outdated (don't write) | In 0.20 | Since |
|---|---|---|
| `Camera2dBundle`, `SpriteBundle`, `NodeBundle`, `TextBundle` and other `*Bundle` | Required components: `commands.spawn(Camera2d)`, `commands.spawn(Sprite::from_image(handle))`, component tuples `(Sprite{..}, Transform::from_xyz(..))` | 0.15 |
| `#[derive(Event)]` + `EventReader` / `EventWriter` / `send()` for buffered events | `#[derive(Message)]` + `MessageReader<T>` / `MessageWriter<T>`, `writer.write(..)`, `reader.read()` | 0.17 |
| — | `#[derive(Event)]` is now for **observers**: `world.add_observer(\|e: On<MyEvent>\| ..)`, `commands.trigger(..)` / `world.trigger(..)`; entity-targeted: `#[derive(EntityEvent)]` | 0.17 |
| `StateScoped(state)` | `DespawnOnExit(state)` (in current examples) — **verify on docs.rs 0.20.1** | 0.17 |
| `TextFont { font: handle, font_size: 20.0, .. }` | `TextFont { font: FontSource::from(handle), font_size: FontSize::Px(20.0), .. }` | ≤ 0.20 — verify |
| `Entity` in JSON/RON as a number `4294967290` | as a string `"5v0"`; the old numeric form no longer parses | 0.20 |
| `Val::resolve(scale, size, viewport, em, rem)` | `ValContext::new(..)` + `resolve(&ctx, size)` | 0.20 |
| custom `SystemParam::init_access(..)` returning nothing | returns `Result<(), SystemParamAccessConflict>` | 0.20 |

Consequence of the `Entity` row: **never store or serialize `Entity` in `GameState`** — we have our own ID counters (ARCHITECTURE.md rule 6).
Migration guides (read on any puzzling compile error): https://bevy.org/learn/migration-guides/ — 0.14→0.15 … 0.19→0.20.

## 5. Other libraries — short reminders
- **postcard:** 1.x API is stable; serializing into `Vec` needs the `alloc`/`use-std` feature — see https://docs.rs/postcard/1.2.0/. Format: SERIALIZATION.md.
- **rand 0.9+/0.10:** popular functions were renamed (e.g. `thread_rng()` → `rng()`, `gen()` → `random()`); banned in `core` anyway. Use `rand_chacha::ChaCha8Rng` (or `ChaCha12Rng`) seeded from `GameState` — check https://docs.rs/rand_chacha/0.10.0/.
- **renet 2.x:** the transport moved to the separate `renet_netcode` crate; take examples from https://docs.rs/renet/2.0.1/ and the `lucaspoffo/renet` repo at the version tag.
- **fixed:** types like `I32F32`, `I48F16`; float-free math — https://docs.rs/fixed/1.31.0/.

## 6. Updating this file
1. `infra` checks for new versions (every 1–2 months or when needed).
2. For Bevy: wait for compatible `bevy_egui`, `hexx`, `bevy_renet` (their `^0.X` must match).
3. Update `Cargo.toml` → `cargo update` → `cargo check` → determinism tests → benchmarks.
4. Update §2–4, the header date, a DECISIONS.md entry, and a handoff with "Breaking changes".
