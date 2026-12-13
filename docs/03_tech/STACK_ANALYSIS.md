# Анализ стека для своей 4X-игры

> **Владелец:** общий · **Статус:** актуально на 2026-12-13 · **Обновлено:** 2026-12-13

Дата сбора данных: **2026-12-13**. Цифры GitHub и crates.io сняты в этот день через их публичные API (`api.github.com/repos/...`, `crates.io/api/v1/crates/...`). Остальное — со ссылками на источник. Где данных найти не удалось, это сказано прямо.

## 0. Критерии (из [REQUIREMENTS.md](../01_product/REQUIREMENTS.md))

| # | Критерий | Вес | Почему |
|---|---|---|---|
| K1 | Детерминизм симуляции (lockstep, хэши, реконнект) | высокий | Главная боль Civ 5 — десинки |
| K2 | Объём и удобство UI (панели, подсказки, списки) | высокий | В 4X это основной объём работы клиента |
| K3 | Скорость итерации | высокий | Хобби-проект, мало рук |
| K4 | Производительность ходов ИИ / поиска пути | средний | Карта и 6 игроков, не RTS |
| K5 | Зрелость и стабильность экосистемы | средний | Не хочется переписывать при каждом апдейте |
| K6 | Простота раздачи сборки 6 людям | низкий | Приватная игра |
| K7 | Качество работы ИИ-чатов с кодом | средний | Проект ведут несколько чатов Claude параллельно (00_process/WORKFLOW.md) |

---

## 1. Язык: C++ vs Rust vs Odin

Сравниваются три кандидата: нативный код без GC, подходят для геймдева. Zig упомянут для масштаба, подробно не разбирается. Метрики GitHub, crates.io и vcpkg сняты через API 2026-12-13, остальное — со ссылками.

### 1.1 Сводка

| | **C++** | **Rust** | **Odin** |
|---|---|---|---|
| Скорость выполнения | эталон | ≈ C++, разница 0–13% (1.2) | независимых замеров не найдено; бэкенд LLVM, как у clang и Rust (1.2) |
| Скорость компиляции, синтетика, µs на функцию | clang++ 84 / g++ 461–548 | 184 | 105 (1.3) |
| Hot reload | Live++ (платный), Live Coding в Unreal | subsecond — экспериментальный (1.3) | DLL-reload, шаблон сообщества (1.3) |
| Неинициализированные переменные | UB | ошибка компиляции | обнуление по умолчанию |
| Use-after-free, висячие указатели | возможны | исключены в safe-коде | возможны |
| Гонки данных | возможны | исключены компилятором (Send/Sync) | возможны |
| Данные о безопасности памяти | Android: доля memory-safety уязвимостей упала с 76% до <20% по мере перехода на Rust (1.4) | — | данных нет |
| Публичных репозиториев на GitHub | 7 461 859 | 1 592 647 | 9 303 (1.5) |
| Пакеты | нет единого менеджера; vcpkg: 2 938 портов; пользуются им 11% разработчиков (1.5) | crates.io: 407 642 крейта, 625.8 млрд загрузок | менеджера нет сознательно; `core` + `vendor` |
| Стабильность | ISO-стандарт раз в 3 года, обратная совместимость | стабильный с 1.0 (2015), обратная совместимость в рамках editions | до 1.0; ежемесячные `dev-ГГГГ-ММ`, 100+ сборок (1.5) |
| Выпущенные игры | большинство движков, включая Unreal (28% релизов Steam 2024, см. 2.2) | точных данных нет (см. 2.2) | ~19 страниц Steam в официальном списке, около 11 вышло (1.5) |
| Качество помощи ИИ-чатов | высокое (много данных), но UB в сгенерированном коде проходит молча | хорошее; компилятор ловит ошибки агента | низкое: кода очень мало (1.6) |
| Stack Overflow 2025, «admired» | — | 72%, первое место | не найдено в источниках |

### 1.2 Скорость выполнения

**C++ vs Rust** — [Benchmarks Game, Rust vs C++ g++](https://benchmarksgame-team.pages.debian.net/benchmarksgame/fastest/rust-gpp.html) (версия 25.03), лучшее время каждой стороны в секундах:

| Тест | C++ g++ | Rust | Разница |
|---|---|---|---|
| fannkuch-redux | 3.33 | 3.81 | C++ быстрее на ~13% |
| n-body | 2.15 | 2.19 | ~2%, паритет |
| spectral-norm | 0.72 | 0.72 | паритет |
| mandelbrot | 0.89 | 0.95 | C++ быстрее на ~6% |
| fasta | 0.78 | 0.78 | паритет |

Другие оценки сходятся:
- JetBrains, декабрь 2025: каждый язык выигрывает часть замеров, разница обычно меньше 10% ([блог JetBrains](https://blog.jetbrains.com/rust/2025/12/16/rust-vs-cpp-comparison-for-2026/)).
- Академическое сравнение: Rust в целом наравне с C++, с небольшим отставанием ([arXiv 2209.09127](https://arxiv.org/pdf/2209.09127.pdf)).

**Odin.** Его нет в Benchmarks Game, и независимых сравнений с C++ или Rust найти не удалось. Есть только [ветка на форуме Odin](https://forum.odin-lang.org/t/is-it-true-that-odin-cant-be-as-fast-as-zig-rust-because-all-llvm-optimizations-arent-possible/221) — мнения, без замеров. Odin компилируется через LLVM, так что класс скорости тот же. Но это ожидание, а не измерение.

**Вывод:** по скорости выполнения выбирать не из чего. Для нас решают алгоритмы, параллелизм и раскладка данных (REQ-OPT), а не язык.

### 1.3 Скорость компиляции и итерации

**Синтетический бенчмарк компиляторов** — [nordlow/compiler-benchmark](https://github.com/nordlow/compiler-benchmark): AMD Ryzen AI 7 350, Arch Linux, 2026-09. Сгенерированный код, полная сборка, µs на функцию (меньше — лучше):

| Компилятор | Без шаблонов | С шаблонами/дженериками |
|---|---|---|
| C++ (clang++ 23.1.1) | 84 | 112 |
| Odin (dev-2026-10) | 105 | 99 |
| Rust (rustc 1.100 nightly) | 184 | 190 |
| C++ (g++ 15.3 / 16.2) | 461 / 483 | 487 / 548 |

Оговорки:
- Синтетика не учитывает зависимости. В реальном Rust-проекте с Bevy основное время уходит на сотни крейтов и линковку.
- В Benchmarks Game колонка «make» для маленьких программ: Rust ~10–13 с, g++ ~3–5 с.
- Clang++ и Odin компилируют примерно вдвое быстрее Rust. g++ в этом тесте медленнее всех трёх.

**Hot reload:**
- **C++:** Live++ (коммерческий) или Live Coding в Unreal. Зрелые решения.
- **Rust:** `subsecond` от Dioxus (3.9 млн загрузок, версия 0.8.0-alpha) — по документации экспериментальный. Для Bevy есть флаг `bevy/hotpatching` и обёртки сообщества. Насколько это уже встроено в сам Bevy, источники расходятся ([subsecond](https://docs.rs/subsecond/0.7.10/src/subsecond/lib.rs.html), [bevy_hotpatching_experiments](https://docs.rs/crate/bevy_hotpatching_experiments/latest), [воркшоп EuroRust 2025](https://vleue.github.io/bevy_workshop-eurorust-2025/0-intro/hot-patching.html)).
- **Odin:** перезагрузка DLL с кодом игры. Популярный шаблон [karl-zylinski/odin-raylib-hot-reload-game-template](https://github.com/karl-zylinski/odin-raylib-hot-reload-game-template) — 639 звёзд.

**Вывод:** по итерации Odin ≥ C++ (clang) > Rust. Это главный минус Rust (см. LogLog в 2.3).

### 1.4 Надёжность и детерминизм (K1)

**Безопасность памяти — данные Google по Android:**
- Доля memory-safety уязвимостей: ~76% в 2019 → 24% в 2024 ([SecurityWeek](https://www.securityweek.com/google-sees-drop-in-memory-safety-bugs-in-android-as-code-matures/amp/)) → меньше 20% в 2025.
- Плотность таких уязвимостей в Rust-коде примерно в 1000 раз ниже, чем в C/C++ ([Google, 2025](https://blog.google/security/rust-in-android-move-fast-fix-things/)).
- Это метрики самой Google, независимой проверки нет.

Для нас это важно не ради безопасности как таковой. Ошибка памяти в lockstep-симуляции — это десинк, который всплывает на 200-м ходу у одного игрока из шести.

**Классы ошибок, ведущих к десинку:**

| Источник десинка | C++ | Rust | Odin |
|---|---|---|---|
| Неинициализированная память | UB (так было в Civ 5) | не компилируется | обнулена |
| Use-after-free, висячие ссылки | возможно | не компилируется (safe) | возможно |
| Гонка данных в параллельном ИИ | возможно | не компилируется (Send/Sync) | возможно |
| Выход за границы массива | UB без проверок | паника (проверка) | проверка по умолчанию, отключаемая |
| Порядок обхода хэш-таблиц | не определён | не определён (рандомный сид) | не определён | 
| Float и FMA-контракция | g++ по умолчанию `-ffp-contract=fast` в GNU-режиме: сливать ли умножение со сложением, может зависеть от инлайнинга ([GCC, 2026-10](https://gcc.gnu.org/pipermail/gcc/2026-October/249010.html), [разбор](https://kristerw.github.io/2021/11/09/fp-contract)); у clang — `on`, только внутри выражения ([LLVM](https://discourse.llvm.org/t/fp-contraction-fma-on-by-default/64975)) | явный `mul_add`; есть интринсик с недетерминированным слиянием ([docs](https://doc.rust-lang.org/nightly/core/intrinsics/fn.fmuladd.html)); поведение по умолчанию не проверено | не проверено |

У нас float в симуляции запрещён (REQ-DET-01), поэтому последняя строка касается только клиента. Хэш-таблицы во всех трёх языках требуют одной и той же дисциплины: в состоянии только упорядоченные контейнеры.

**Вывод:** по K1 Rust сильнее: три из шести источников десинка он закрывает на этапе компиляции. Odin закрывает один (инициализацию), C++ — ни одного.

### 1.5 Экосистема и зрелость (K5)

**Репозитории на GitHub по языку** (Search API, 2026-12-13):

| | Всего | Активны (пуш за 12 мес.) | Созданы в 2025 | topic:game | topic:gamedev |
|---|---|---|---|---|---|
| C++ | 7 461 859 | 1 635 182 | 1 069 525 | 8 122 | 1 970 |
| Rust | 1 592 647 | 743 032 | 243 291 | 2 395 | 1 101 |
| Zig | 42 686 | 21 371 | 10 582 | 76 | 108 |
| Odin | 9 303 | 5 129 | 2 415 | 38 | 58 |

Соотношение C++ : Rust : Odin по числу репозиториев — примерно **800 : 170 : 1**.

**Пакеты:**
- **Rust:** crates.io — 407 642 крейта, 625.8 млрд загрузок (API `/api/v1/summary`). Нужное нам уже есть готовое (разделы 3–6).
- **C++:** единого менеджера нет. В vcpkg 2 938 портов (дерево `ports/` в microsoft/vcpkg). По [JetBrains State of C++ 2025](https://lp.jetbrains.com/the-state-of-cpp-2025/) (~1 800 разработчиков): системные менеджеры пакетов 35–36%, vcpkg 11%, Conan 6%. Зависимости и CMake — постоянный налог на время.
- **Odin:** менеджера пакетов нет, это сознательная позиция. Есть стандартная `core` и `vendor` с биндингами (raylib, SDL, Vulkan и др.). Сетевой протокол, сериализацию и снапшоты пришлось бы писать самим.

**Сообщество и стабильность:**
- Контрибьюторы (GitHub API, включая анонимных): rust-lang/rust — около 9 126, odin-lang/Odin — около 783.
- Odin: только `dev-ГГГГ-ММ` сборки, 100+ релизов (последний dev-2026-12 от 2026-12-01), версии 1.0 нет.
- Rust: стабильный с 2015 года, ломающие изменения только через editions.
- C++: ISO-стандарт раз в 3 года.

**Выпущенные продукты:**
- **C++:** на нём написаны Unreal и Godot (доля Steam — в 2.2).
- **Odin:** официальный список [odin-lang.org/games](https://odin-lang.org/games/) — 19 игр со страницами в Steam, около 11 из них вышли (Zombies Aren't Real, Cosmo Piercers и др.). В [витрине](https://odin-lang.org/) — VFX-инструменты JangaFX: EmberGen, LiquiGen, IlluGen.
- **Rust:** числа игр в Steam найти не удалось.

### 1.6 Работа с ИИ-ассистентами (K7)

Проект ведут несколько чатов Claude параллельно (WORKFLOW.md), поэтому качество генерации кода на языке — отдельный критерий.
- Модели заметно хуже пишут на «малоресурсных» языках, у которых мало открытого кода. Обзор [arXiv 2410.03981](https://arxiv.org/html/2410.03981v3): на MultiPL-E высокоресурсные языки стабильно выигрывают. В части работ к малоресурсным относят даже Rust, а C++ — к высокоресурсным ([arXiv 2508.19268](https://arxiv.org/pdf/2508.19268)).
- **Odin** в такие бенчмарки не попадает вовсе. Открытого кода на нём в ~170 раз меньше, чем на Rust (1.5). Значит, ждать стоит выдуманных API и ошибок в стандартной библиотеке. Это вывод из косвенных данных, прямого замера нет.
- **C++:** данных больше всего, но ошибка памяти в сгенерированном коде компилируется и проявляется потом — в нашем случае десинком.
- **Rust:** кода меньше, чем на C++, но строгий компилятор возвращает агенту конкретные ошибки. Это быстрый цикл «сгенерировал → компилятор поправил» без тихих багов.

### 1.7 Оценка по критериям

Шкала 1–5. Это суждение, опирающееся на метрики выше, а не измерение. K7 — новый критерий из раздела 1.6.

| Критерий (вес) | C++ | Rust | Odin |
|---|---|---|---|
| K1 детерминизм / надёжность (×3) | 2 | 5 | 3 |
| K3 итерация (×2) | 3 | 2 | 5 |
| K4 скорость выполнения (×2) | 5 | 5 | 5 (не измерено) |
| K5 экосистема и зрелость (×2) | 4 (огромная, но без менеджера) | 4 | 1 |
| K7 работа ИИ-чатов (×2) | 3 | 4 | 1 |
| **Взвешенная сумма** | **36** | **45** | **33** |

Отдельно по готовым библиотекам под наши задачи (сеть, сериализация, детерминизм, гексы): у Rust всё есть одними крейтами (разделы 3–6), у C++ есть, но собирается вручную, у Odin почти всё пришлось бы писать самим.

### 1.8 Вывод

**Rust.**
- Только он на этапе компиляции закрывает основные причины десинков (1.4), а это приоритет №1 (REQ-NET-01).
- Под неткод, сериализацию и параллелизм есть зрелые готовые крейты (1.5).
- С ИИ-чатами работает лучше Odin и безопаснее C++ (1.6).

Главная цена — компиляция и итерация (1.3). Как её смягчаем:
- `crates/core` — маленький крейт без Bevy;
- данные баланса в файлах с горячей перезагрузкой;
- в dev-сборке `bevy/dynamic_linking` и `opt-level` по профилям;
- позже — hotpatching через subsecond, когда он стабилизируется.

**Когда выбор был бы другим:**
- **C++** — если брать Unreal или Godot и писать на их C++ API, или если в команде есть сильный C++-опыт и нужен максимум готовых движков.
- **Odin** — если проект станет сольным и ручным и главным станет скорость итерации геймплея.

Пересмотр — через запись в DECISIONS.md.

### Чего нет в данных (по разделу 1)
- Независимого бенчмарка Odin против C++ и Rust по скорости выполнения.
- Поведения Rust и Odin по умолчанию при FMA-контракции (для нас некритично, float в симуляции запрещён).
- Прямого замера качества генерации кода на Odin.
- Числа игр на Rust в Steam.

---

## 2. Движок / клиент

### 2.1 Метрики

| Кандидат | Звёзды GitHub | Загрузки crates.io (всего / за 90 дней) | Версия | Последний пуш |
|---|---|---|---|---|
| Godot 4 (C++, GDScript/C#) | **122 021** | — | стабильная 4.x | 2026-12-11 |
| godot-rust / gdext (Rust ↔ Godot) | 5 489 | 868 021 / 418 854 | 0.5.6 (pre-1.0) | 2026-12-10 |
| **Bevy** (Rust, ECS) | **50 390** | 9 850 299 / 2 499 993 | 0.20.1 (pre-1.0) | 2026-12-12 |
| bevy_egui | 1 449 | 3 224 141 / 690 739 | 0.43.2 | 2026-12-11 |
| egui (immediate-mode UI) | 32 800 | 36 441 788 / 12 886 849 | 0.38.0 | 2026-12-11 |
| macroquad | 4 769 | 2 203 445 / 462 819 | 0.4.16 | 2026-08-18 |
| Fyrox (Rust, с редактором) | 9 770 | 80 802 / 8 398 | 1.0.1 | 2026-12-12 |
| raylib (C) / raylib-rs | 35 975 / 361 | 350 887 / 49 005 | 6.0.0 | — |

### 2.2 Доля движков на Steam (выпущенные игры)

- Отчёт VGI за 2024 год, выборка более 13 000 игр: Unity 51%, Unreal 28%, **Godot 5%**, GameMaker 4% ([VGI Big Game Engines Report 2025](https://vginsights.com/assets/reports/The_Big_Game_Engines_Report_of_2025.pdf), [обсуждение](https://discussions.unity.com/t/game-engines-report-2025-video-game-insights-steam-only/1681939)).
- GameDiscoverCo за 2025 год: **Godot 7.1%** релизов (в 2020-м было 0.9%), Unity 49.4% ([GameDiscoverCo](https://newsletter.gamediscover.co/p/hows-pc-game-engine-usage-changing)). В абсолютных числах: 819 Godot-игр в 2024-м и 1 229 в 2025-м.
- **Bevy:** количества игр на Steam найти не удалось. SteamDB определяет движки по именам файлов ([steamdb.info/tech](https://steamdb.info/tech)), отдельной цифры по Bevy в выдаче не было. Доля пренебрежимо мала, но она неизвестна.

### 2.3 Риски

**Bevy ломает API каждый релиз.**
- 0.17 вышел 2025-09-30 через 161 день после 0.16 ([анонс 0.17](https://bevy.org/news/bevy-0-17/)). По crates.io к 2026-10-28 вышел уже 0.20.1, то есть около 4 мажорных релизов в год.
- У каждого релиза свой гайд миграции ([0.16→0.17](https://bevy.org/learn/migration-guides/0-16-to-0-17/), [0.17→0.18](https://bevy.org/learn/migration-guides/0-17-to-0-18/), …).
- Как жить с этим: зафиксировать версию и обновляться редко. Симуляция в `core` от Bevy не зависит, ломаться будет только клиент.

**Итерация на Rust.** Студия LogLog Games (2 человека, более 100k строк Rust, 3 года) ушла из Rust-геймдева обратно в Unity. Главные причины: скорость итерации важнее поддерживаемости, нет hot reload, мелкие геймдизайн-изменения тянут за собой большие рефакторинги ([оригинал](https://loglog.games/blog/leaving-rust-gamedev/), [обсуждение на r/rust](https://redlib.hackliberty.org/r/rust/comments/1cdqdsi/lessons_learned_after_3_years_of_fulltime_rust/l1i2sas)). Важная поправка: у них жанр с активным геймплеем. Пошаговая 4X с детерминированным ядром — как раз тот случай, где строгость Rust окупается.

**Godot + Rust.** gdext ещё до 1.0 (0.5.6), но активно развивается: 419k загрузок за 90 дней. Минус — два языка и два инструментария.

### 2.4 Оценка по критериям (1–5)

| | K1 детерм. | K2 UI | K3 итерация | K4 скорость | K5 зрелость | K6 раздача | **Итог (взвеш.)** |
|---|---|---|---|---|---|---|---|
| **Rust core + Bevy + bevy_egui** | 5 | 3 | 3 | 5 | 3 | 5 | **высокий** |
| Rust core + Godot (gdext) — *снят D-005* | 5 | 5 | 3 | 5 | 4 | 4 | высокий |
| Godot целиком (GDScript/C#) | 2 | 5 | 5 | 3 | 5 | 4 | средний |
| Rust + macroquad | 5 | 2 | 4 | 5 | 2 | 5 | средний |
| C++ + raylib/SDL | 3 | 2 | 3 | 5 | 4 | 4 | средний |

Оценки — моё суждение на основе метрик выше, а не объективное измерение. Вес K1 у «Godot целиком» низкий потому, что в GDScript нет fixed-point типов и контроля над порядком float-операций.

---

## 3. Сеть

| Крейт | Звёзды | Загрузки (всего / 90 дн.) | Для чего |
|---|---|---|---|
| quinn (QUIC) | 5 380 | 493 млн / 189 млн | Надёжный транспорт; загрузки раздуты, потому что quinn стоит в зависимостях HTTP/3-стеков |
| **renet** | 968 | 239 010 / 64 850 | Игровые каналы (reliable/unreliable) поверх UDP, интеграция с Bevy |
| lightyear | 1 256 | 213 084 / 85 767 | Полный фреймворк репликации и предсказания для Bevy — для пошаговой игры избыточен |
| bevy_replicon | 667 | 305 136 / 112 791 | Репликация состояния сервер→клиент — нам не нужна, мы шлём команды |
| ggrs | 710 | 165 108 / 32 132 | Rollback-неткод для файтингов/экшена — не наш случай |
| matchbox | 1 163 | 111 382 / 25 085 | WebRTC P2P, полезен, только если понадобится браузер |

**Вывод:** у пошаговой игры с командным lockstep требования к сети минимальные. Хватит **renet** (проще, есть каналы) или голого **quinn**. Rollback и репликация состояния не нужны.

## 4. Сериализация — ⚠ bincode заброшен

**`bincode` больше не поддерживается.**
- Репозиторий `bincode-org/bincode` на GitHub **архивирован** (флаг `archived: true` в API, последний пуш 2025-08-15).
- Релиз 3.0.0 на crates.io — «надгробие» с README о прекращении разработки и `lib.rs`, который намеренно не компилируется.
- Выпущено предупреждение RUSTSEC-2025-0141.
- Источники: [README bincode 3.0.0 на docs.rs](https://docs.rs/crate/bincode/3.0.0/source/README.md), [ветка на users.rust-lang.org](https://users.rust-lang.org/t/whats-going-on-with-bincode/136942).

| Альтернатива | Звёзды | Загрузки (всего / 90 дн.) | Последнее обновление | Заметка |
|---|---|---|---|---|
| **postcard** | 1 578 | 117 млн / 55 млн | 2026-11-29 | Стабильный формат (1.x), serde, компактный |
| bitcode | 682 | 13.6 млн / 4.0 млн | 2025-12-18 | Самый компактный, хорош для сети |
| rkyv | 4 417 | 199 млн / 43 млн | 2026-08-05 | Zero-copy, сложнее; полезен для больших снапшотов |
| serde (база) | 11 174 | 1.9 млрд / 522 млн | 2026-12-08 | — |

**Вывод:** `serde` + **`postcard`** для команд и снапшотов.

## 5. Детерминизм

- Индустриальная практика — fixed-point вместо float в симуляции. Пример: Frontier (Warhammer Age of Sigmar: Realms of Ruin) на GDC 2024 ([слайды](https://media.gdcvault.com/gdc2024/Slides/GDC+slide+presentations/Pollard_Bradley_CrossPlatformDeterminism+2024-03-26+09.34.19.pdf)); также [Cross-platform RTS synchronization and floating point indeterminism](https://gamedeveloper.com/programming/cross-platform-rts-synchronization-and-floating-point-indeterminism).
- Rust-крейты:

| Крейт | Загрузки (всего / 90 дн.) | Роль |
|---|---|---|
| `fixed` | 18.3 млн / 4.0 млн | Fixed-point типы (`I32F32` и т.п.) |
| `rand_chacha` / `rand_pcg` | 1.85 млрд / 335 млн | Сидированный воспроизводимый RNG |
| `indexmap` (или `BTreeMap` из std) | 2.1 млрд | Стабильный порядок обхода вместо `HashMap` |
| `hexx` | 186 198 / 25 247 | Гекс-координаты, расстояния, поиск пути |

- Хэш состояния: стабильный некриптографический хэш (например, `xxhash`/`blake3`) по сериализованному `postcard`-снапшоту.

## 6. Инструменты

| Инструмент | Метрика | Зачем |
|---|---|---|
| Tracy + `tracy-client` | 17 265 звёзд; 15.2 млн загрузок крейта | Профилирование кадров и ходов ИИ |
| puffin | 7.4 млн загрузок | Встроенный профайлер (есть окно в egui) |
| rayon | 744 млн загрузок | Параллельный ИИ |
| cargo-nextest, `insta` (снапшот-тесты) | — | Тест «две симуляции → одинаковый хэш» |

---

## 7. Итоговая рекомендация

1. **Язык — Rust.** По скорости как C++ (±10% по Benchmarks Game), но без UB/неинициализированных переменных, а именно они дают десинки. Плюс безопасный `rayon`.
2. **`core` — чистый Rust без движка:** `fixed`, `rand_chacha`, `indexmap`/`BTreeMap`, `hexx`, `serde` + `postcard`. Тестируется headless. Это страховка от смены клиента.
3. **Клиент — Bevy + bevy_egui** как старт: один язык, одна сборка (`cargo build`), простая раздача 6 людям. Bevy держать на зафиксированной версии.
   ~~План B — Godot 4 через gdext~~ — снят решением D-005 (только чистый Rust). Запасной вариант теперь macroquad — см. [CLIENT.md](CLIENT.md).
4. **Сеть — renet** (или quinn), только команды и хэши.
5. **Профилирование — Tracy с первого дня.**

### Чего в анализе нет
- Числа игр на Bevy в Steam (не найдено).
- Свежего (2025–2026) опроса именно Rust-геймдева: [State of Rust 2025](https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/) (7 156 ответов) не выделяет геймдев отдельно в доступных выдержках.
- Собственного бенчмарка на задачах 4X (поиск пути на гекс-карте, ход ИИ). Его стоит сделать первым же прототипом `core`.

## Источники
- Benchmarks Game, Rust vs C++: https://benchmarksgame-team.pages.debian.net/benchmarksgame/fastest/rust-gpp.html
- JetBrains, Rust vs C++ 2026: https://blog.jetbrains.com/rust/2025/12/16/rust-vs-cpp-comparison-for-2026/
- arXiv 2209.09127: https://arxiv.org/pdf/2209.09127.pdf
- VGI, Big Game Engines Report 2025: https://vginsights.com/assets/reports/The_Big_Game_Engines_Report_of_2025.pdf
- GameDiscoverCo, движки на PC: https://newsletter.gamediscover.co/p/hows-pc-game-engine-usage-changing
- SteamDB Tech: https://steamdb.info/tech
- Bevy 0.17: https://bevy.org/news/bevy-0-17/ ; миграции: https://bevy.org/learn/migration-guides/0-16-to-0-17/
- LogLog Games, Leaving Rust gamedev: https://loglog.games/blog/leaving-rust-gamedev/
- bincode 3.0.0 README: https://docs.rs/crate/bincode/3.0.0/source/README.md ; https://users.rust-lang.org/t/whats-going-on-with-bincode/136942
- GDC 2024, Cross-Platform Determinism (Frontier): https://media.gdcvault.com/gdc2024/Slides/GDC+slide+presentations/Pollard_Bradley_CrossPlatformDeterminism+2024-03-26+09.34.19.pdf
- Game Developer, RTS sync & float: https://gamedeveloper.com/programming/cross-platform-rts-synchronization-and-floating-point-indeterminism
- State of Rust 2025: https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/
- GitHub REST API (`/repos/{owner}/{repo}`, `/search/repositories?q=language:…`, `/repos/odin-lang/Odin/releases`), crates.io API (`/api/v1/crates/{name}`, `/api/v1/summary`), дерево `ports/` microsoft/vcpkg — снято 2026-12-13

**Добавлено к сравнению C++ / Rust / Odin:**
- Compiler benchmark (nordlow): https://github.com/nordlow/compiler-benchmark
- Odin: форум о производительности https://forum.odin-lang.org/t/is-it-true-that-odin-cant-be-as-fast-as-zig-rust-because-all-llvm-optimizations-arent-possible/221 ; игры https://odin-lang.org/games/ ; витрина https://odin-lang.org/ ; hot reload шаблон https://github.com/karl-zylinski/odin-raylib-hot-reload-game-template
- Google, Rust in Android (2025): https://blog.google/security/rust-in-android-move-fast-fix-things/ ; SecurityWeek: https://www.securityweek.com/google-sees-drop-in-memory-safety-bugs-in-android-as-code-matures/amp/
- FMA-контракция: GCC https://gcc.gnu.org/pipermail/gcc/2026-October/249010.html ; https://kristerw.github.io/2021/11/09/fp-contract ; LLVM https://discourse.llvm.org/t/fp-contraction-fma-on-by-default/64975 ; Rust fmuladd https://doc.rust-lang.org/nightly/core/intrinsics/fn.fmuladd.html
- Hot reload в Rust: https://docs.rs/subsecond/0.7.10/src/subsecond/lib.rs.html ; https://docs.rs/crate/bevy_hotpatching_experiments/latest ; https://vleue.github.io/bevy_workshop-eurorust-2025/0-intro/hot-patching.html
- JetBrains State of C++ 2025: https://lp.jetbrains.com/the-state-of-cpp-2025/
- Stack Overflow Developer Survey 2025: https://survey.stackoverflow.co/2025/technology/
- LLM и малоресурсные языки: https://arxiv.org/html/2410.03981v3 ; https://arxiv.org/pdf/2508.19268
