# Потоки работ

> Правила — [WORKFLOW.md](WORKFLOW.md). Обновлено: 2026-12-13.
> «Сейчас ведёт»: `пользователь` или `чат: <короткое имя/дата>`; пусто = свободен.

| Поток | Зона (документы / код) | Сейчас ведёт | Статус | Последний хендофф |
|---|---|---|---|---|
| `product` — концепт, требования, роадмап | `docs/01_product/*` | — | требования v0.2 приняты, концепт пуст | [2026-12-13_stack_decisions_repo](handoffs/2026-12-13_stack_decisions_repo.md) |
| `design` — механики и баланс | `docs/02_design/GAME_DESIGN.md`, `BALANCE.md`, `LORE.md`; позже `data/` | — | шаблоны | — |
| `core` — симуляция | `docs/03_tech/ARCHITECTURE.md`, `SERIALIZATION.md` (формат состояния); `crates/core`, `crates/data` | — | не начат | — |
| `net` — неткод, сервер | `docs/03_tech/NETCODE.md`, `SERIALIZATION.md` (протокол); `crates/net`, `crates/server` | — | дизайн-набросок | — |
| `client` — рендер и UI | `docs/02_design/UI_UX.md`, `docs/03_tech/CLIENT.md`; `crates/client` | — | не начат | — |
| `ai` — боты | `docs/03_tech/AI.md`; `crates/ai` | — | не начат | — |
| `perf` — бенчмарки, профилирование | `docs/03_tech/TESTING.md` (раздел «Производительность»); `benches/` | — | не начат | — |
| `infra` — сборка, CI, раздача | `docs/03_tech/BUILD_RELEASE.md`, `DEPENDENCIES.md` (версии); `.github/`, `rust-toolchain.toml` | — | публичный репо создан, CI нет | [2026-12-13_stack_decisions_repo](handoffs/2026-12-13_stack_decisions_repo.md) |
| `art` — стиль, ассеты, звук | `docs/04_art/*`; `assets/` | — | реестр ассетов заведён | — |
| `playtest` — плейтесты | `docs/05_playtests/*` | пользователь | — | — |

Общие для всех (правка — с пометкой в хендоффе): `docs/00_process/*`, `docs/README.md`, `README.md`, `CLAUDE.md`, `docs/03_tech/STACK_ANALYSIS.md`, раздел «Грабли» в `docs/03_tech/DEPENDENCIES.md`.

## Зависимости между потоками
- `net`, `ai`, `client` зависят от формата `GameState`/`Command` из `core` → изменения формата = «Ломающие изменения» в хендоффе `core`.
- `design` задаёт правила → `core` реализует. Пока правила не описаны, `core` делает каркас (карта, юниты, движение, хэши).
- `perf` проверяет бюджеты из REQ-PERF для всех.
