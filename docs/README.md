# Документация

Вход в проект — [../README.md](../README.md). Как работаем параллельно (чаты + руками) — [00_process/WORKFLOW.md](00_process/WORKFLOW.md).

## Структура
```
docs/
  00_process/    как работаем: правила, потоки, хендоффы, решения, глоссарий
  01_product/    зачем и что: предыстория, требования, концепт, роадмап
  02_design/     геймдизайн: механики, баланс, UI/UX, лор
  03_tech/       техника: стек, архитектура, неткод, ИИ, тесты, сборка
  04_art/        арт, звук, реестр ассетов и лицензий
  05_playtests/  протоколы плейтестов
```

## Каталог
| Документ | О чём | Поток-владелец |
|---|---|---|
| **00_process** | | |
| [WORKFLOW.md](00_process/WORKFLOW.md) | Правила параллельной работы, чеклисты начала и конца сессии | общий |
| [WORKSTREAMS.md](00_process/WORKSTREAMS.md) | Потоки работ: зоны, кто ведёт, статус, последний хендофф | общий |
| [HANDOFF_TEMPLATE.md](00_process/HANDOFF_TEMPLATE.md) | Шаблон хендоффа | общий |
| [handoffs/](00_process/handoffs/) | Хендоффы сессий | все |
| [DECISIONS.md](00_process/DECISIONS.md) | Журнал решений (D-xxx) | принимает пользователь |
| [GLOSSARY.md](00_process/GLOSSARY.md) | Термины | все |
| **01_product** | | |
| [BACKGROUND.md](01_product/BACKGROUND.md) | Почему своя игра, уроки Civ 5 | product |
| [REQUIREMENTS.md](01_product/REQUIREMENTS.md) | **Главные требования** (REQ-NET, REQ-PERF, REQ-HW, REQ-DET) | product |
| [CONCEPT.md](01_product/CONCEPT.md) | Питч, сеттинг, фракции, победа | product |
| [ROADMAP.md](01_product/ROADMAP.md) | Вехи M0–M5 | product |
| **02_design** | | |
| [GAME_DESIGN.md](02_design/GAME_DESIGN.md) | Механики (правила) | design |
| [BALANCE.md](02_design/BALANCE.md) | Числа, формулы, журнал баланса | design |
| [UI_UX.md](02_design/UI_UX.md) | Экраны, подсказки, горячие клавиши | client |
| [LORE.md](02_design/LORE.md) | Мир, названия, тексты | design |
| **03_tech** | | |
| [STACK_ANALYSIS.md](03_tech/STACK_ANALYSIS.md) | Выбор языка и библиотек с метриками и источниками | общий |
| [ARCHITECTURE.md](03_tech/ARCHITECTURE.md) | Крейты, модель, правила детерминизма | core |
| [NETCODE.md](03_tech/NETCODE.md) | Протокол хода, хэши, десинк, реконнект | net |
| [CLIENT.md](03_tech/CLIENT.md) | Что такое клиент, варианты на чистом Rust (Bevy, macroquad, Fyrox, своё), графика на слабых ПК | client |
| [SERIALIZATION.md](03_tech/SERIALIZATION.md) | Форматы (postcard, bitcode, rkyv, RON) с бенчмарками, версии, хэш | core + net |
| [DEPENDENCIES.md](03_tech/DEPENDENCIES.md) | **Версии крейтов, совместимость, изменения API Bevy — читать агентам перед кодом** | infra + все |
| [AI.md](03_tech/AI.md) | Боты | ai |
| [TESTING.md](03_tech/TESTING.md) | Тесты детерминизма, бенчмарки, профилирование | perf / core |
| [BUILD_RELEASE.md](03_tech/BUILD_RELEASE.md) | Сборка, версии, раздача 6 игрокам | infra |
| **04_art** | | |
| [ART_AUDIO.md](04_art/ART_AUDIO.md) | Визуальный стиль, звук | art |
| [ASSETS.md](04_art/ASSETS.md) | Реестр ассетов и лицензий | art |
| **05_playtests** | | |
| [PLAYTESTS.md](05_playtests/PLAYTESTS.md) | Шаблон и протоколы плейтестов | playtest |

## Куда писать
- Решили что-то → [DECISIONS.md](00_process/DECISIONS.md)
- Изменилась механика → [GAME_DESIGN.md](02_design/GAME_DESIGN.md), число → [BALANCE.md](02_design/BALANCE.md)
- Добавили ассет → [ASSETS.md](04_art/ASSETS.md)
- Закончили сессию → хендофф в [handoffs/](00_process/handoffs/) + [WORKSTREAMS.md](00_process/WORKSTREAMS.md)
