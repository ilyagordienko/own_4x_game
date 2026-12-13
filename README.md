# own_4x_game

Своя пошаговая 4X-стратегия для компании из 6 человек: приватно, без монетизации. Главное — **неткод без десинков**, **быстродействие**, работа на **слабых ПК и плохом интернете**.

## ▶ Статус (2026-12-13)
- Кода нет. Документация, процесс и публичный репозиторий заведены.
- Стек принят: Rust; клиент Bevy 0.20 + bevy_egui; сеть renet; сериализация postcard (D-002…D-007) — [решения](docs/00_process/DECISIONS.md), [обоснование с метриками](docs/03_tech/STACK_ANALYSIS.md), [версии и API](docs/03_tech/DEPENDENCIES.md).
- Требования v0.2 приняты: до 165 FPS, ноутбуки от 2015 года, плохой интернет — [REQUIREMENTS.md](docs/01_product/REQUIREMENTS.md).
- Концепт (сеттинг, механики) **не придуман** — это следующий шаг.

## С чего начать
| Кто ты | Читай |
|---|---|
| Новый чат / человек | [docs/README.md](docs/README.md) → [WORKFLOW.md](docs/00_process/WORKFLOW.md) → свой поток в [WORKSTREAMS.md](docs/00_process/WORKSTREAMS.md) → последний хендофф |
| Хочу понять, зачем всё это | [BACKGROUND.md](docs/01_product/BACKGROUND.md) |
| Хочу знать, что важно | [REQUIREMENTS.md](docs/01_product/REQUIREMENTS.md) |
| Хочу знать план | [ROADMAP.md](docs/01_product/ROADMAP.md) |

## Следующие шаги
1. **product/design:** концепт — сеттинг, ресурсы, 2 условия победы, длительность партии ([CONCEPT.md](docs/01_product/CONCEPT.md)).
2. **core:** Cargo workspace, гекс-карта из сида, fixed-point, хэш состояния, тест «две симуляции → один хэш» (веха M1).
3. **perf:** найти эталонный ноутбук 2015 года (REQ-HW) и прогнать на нём пустое Bevy-окно.

Связанный проект: `C:\dev\civ5_netcode` — починка мультиплеера самой Civ 5 (Путь A).
