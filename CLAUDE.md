# Инструкции для Claude в этом репозитории

Проект ведут **параллельно несколько чатов и пользователь**. Ты отвечаешь за один поток работ.

## Обязательно
1. В начале: [README.md](README.md) → [docs/00_process/WORKFLOW.md](docs/00_process/WORKFLOW.md) → свой поток в [WORKSTREAMS.md](docs/00_process/WORKSTREAMS.md) → последний хендофф по нему в `docs/00_process/handoffs/`. Если поток не ясен из запроса — спроси.
2. Работай в зоне своего потока; чужие файлы — только мелкие правки с пометкой в хендоффе.
3. В конце сессии (или когда пользователь говорит «закругляйся» / «хендофф») — хендофф по [HANDOFF_TEMPLATE.md](docs/00_process/HANDOFF_TEMPLATE.md) и обновление WORKSTREAMS.md.
4. Крупные решения — в [DECISIONS.md](docs/00_process/DECISIONS.md) со статусом `предложено`; принимает пользователь.

## Нерушимые требования (детали — [REQUIREMENTS.md](docs/01_product/REQUIREMENTS.md))
- Симуляция (`crates/core`) детерминирована: без float, без рандомно-сидированных `HashMap`, RNG только из состояния, параллельные результаты — в фиксированном порядке.
- Производительность меряется (Tracy, `criterion`), бюджеты REQ-PERF не нарушаются.
- Целевое железо — слабый ПК (REQ-HW), сеть — плохая (REQ-NET-04).
- Контент оригинальный; каждый сторонний ассет — в [ASSETS.md](docs/04_art/ASSETS.md) с лицензией.

## Зависимости и API — перед любым кодом с библиотеками
Читай [docs/03_tech/DEPENDENCIES.md](docs/03_tech/DEPENDENCIES.md). Кратко:
- Версии фиксированы (Bevy **0.20.1**, bevy_egui 0.43.2, postcard 1.2.0, …). API бери из docs.rs **нашей версии** (`https://docs.rs/<crate>/<version>/`) или Context7 с `version`, а не по памяти.
- В Bevy 0.20 нет `*Bundle` (используй required components) и нет `EventReader/EventWriter` для буферизованных событий (теперь `MessageReader/MessageWriter`).
- `egui` отдельно не добавлять — только `use bevy_egui::egui;` (bevy_egui тянет egui 0.36, не последнюю 0.38).
- `bincode` запрещён; Bevy в `core`/`net`/`server` запрещён.
- Не обновляй версии попутно; новая зависимость — через DECISIONS.md.
- «Готово» — только после `cargo check --workspace` без ошибок.

## Стиль
- Документы на русском, код и идентификаторы — на английском.
- Ссылайся на ID: `REQ-…`, `D-…`.
- Даты абсолютные.
