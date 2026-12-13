# Хендофф: product/infra — решения по стеку, требования v0.2, публичный репозиторий

- **Дата:** 2026-12-13
- **Кто:** чат «own_4x_game: перенос идеи и анализ стека» (продолжение)
- **Поток:** product + infra (+ общие файлы)
- **Связано:** D-002…D-010, REQ-PERF-03/09/10, REQ-HW, REQ-LAPTOP; предыдущий: [2026-12-13_setup_docs](2026-12-13_setup_docs.md)

## Цель сессии
Закрыть выбор стека, принять требования, завести публичный репозиторий.

## Сделано
- Сравнение C++ / Rust / Odin с метриками → [STACK_ANALYSIS.md](../../03_tech/STACK_ANALYSIS.md), раздел 1.
- Разборы → [CLIENT.md](../../03_tech/CLIENT.md), [SERIALIZATION.md](../../03_tech/SERIALIZATION.md); справочник версий и API для агентов → [DEPENDENCIES.md](../../03_tech/DEPENDENCIES.md) (+ выжимка в `CLAUDE.md`).
- Пользователь принял: Rust (D-002), Bevy 0.20 + bevy_egui (D-003), postcard + bitcode после замера (D-004), только чистый Rust (D-005), renet (D-006), свой SoA в core (D-007), сетевые правила MVP (D-008), публичный GitHub (D-009), требования v0.2 (D-010).
- Требования v0.2: до 165 FPS + лимитер, у всех ноутбуки от 2015 года (новый блок REQ-LAPTOP: троттлинг, батарея, тачпад, HiDPI, сон), Linux — будущая альтернатива.
- Репозиторий: https://github.com/ilyagordienko/own_4x_game (public), ветка `main`, `.gitignore` под Rust и секреты.

## Не сделано / в процессе
- CI (GitHub Actions) не настроен — кода ещё нет.
- `rust-toolchain.toml` и Cargo workspace не созданы.

## Как проверить
`git log` в репозитории; `docs/README.md` — все ссылки живые.

## Решения
- Мелкие: коммиты от GitHub noreply-адреса (`git config` локально в репозитории), чтобы личная почта не попала в публичную историю.

## Ломающие изменения
Нет.

## Запросы к другим потокам
- → perf: найти эталонный ноутбук 2015 года; прогнать пустое Bevy 0.20 окно (DX12/Vulkan) и замерить простой/165 FPS.
- → infra: `rust-toolchain.toml` (1.100.1), Cargo workspace по ARCHITECTURE.md, CI: `cargo check`, `clippy`, тесты.
- → product/design: концепт (CONCEPT.md) — следующий приоритет.

## Риски и грабли
- Репозиторий публичный: никаких адресов VPN/хостов, ключей, личных данных; ассеты — только с лицензией (ASSETS.md).
- egui добавлять только через `bevy_egui::egui` (DEPENDENCIES.md, 3.1).

## Следующий шаг
Сессия product/design по CONCEPT.md; параллельно infra — каркас workspace.
