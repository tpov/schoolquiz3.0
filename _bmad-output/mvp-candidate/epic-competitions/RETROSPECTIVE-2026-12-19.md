---
epic: 5
date: 2026-12-19
verdict: rejected
criteria: declared
headless: false
track: mvp-candidate
epic_slug: epic-competitions
spec_folder: _bmad-output/mvp-candidate/epic-competitions
previous_retro: _bmad-output/mvp-candidate/epic-competitions/RETROSPECTIVE.md
head: 2ccfedc6
---

# Ретроспектива — epic-competitions («Competitions: qualification tournament to championship»), mvp-candidate эпик 5, прогон 2026-12-19

Свежий прогон workflow bmad-retrospective по всем ретро проекта SchoolQuiz. Прошлое ретро — `RETROSPECTIVE.md` (19.10, **rejected**: двенадцать линзовых находок на швах историй и незакрытая 5.13; 17 пунктов) — не переписано; здесь они сверены с HEAD `2ccfedc6`. Не путать с «эпиком 5» линий sync и монетизации. Эпик закрыт во второй волне прогона.

## Epic summary

- **Режим и критерии:** stories mode; `tickets.toml`: 13 историй — 12 `done`, **5.13 `blocked`** (hitl device proof). Критерии — declared (Done when 1–6, `epic-competitions.md`).
- **После ретро:** фикс-пак `spec-e5-retro-fixpack.md` (25.10, `status: in-progress`) — код пунктов 1–9, 11 на HEAD; evidence `docs/agents/evidence/2026-10-27-e5-retro-fixpack/README.md`.
- **Локальная кампания 03.11:** джорни 5.13 — **PARTIAL** (`docs/agents/evidence/2026-11-03-local-device-513/README.md:59`): маршрут организатора и допуск доказаны, старт раунда показал общий `FAILED_PRECONDITION`.

## Findings

### 1. Находки ретро 19.10 на HEAD

| № | Находка | На HEAD `2ccfedc6` | Итог |
|---|---|---|---|
| L3/F1 | клиент отвергает легальный список из 16 призовых строк | **fixed:** `MAX_PRIZE_ROWS = 16` (`shared/feature/tournament/data/…/remote/TournamentEventWireParser.kt:256`) | done |
| L2 | именованные причины отказа в допуске гибнут на границе сервиса | **fixed:** `functions/tournament-service.js:281` — `fail(admission.reason, admission.reason)` | done |
| L7 | деградировавший `prizes: {}` роняет всю страницу поиска | **fixed:** `functions/course-tournament-controller.js:99` — парсируемый пустой список | done |
| L5 | `recordDownload` аттестует любой существующий квест | **fixed:** `:371` — `SOURCE_NOT_ELIGIBLE` для не-COURSE-источника | done |
| L1 | READY_ACK недостижим из приложения (гейт по top-level окну операции) | **fixed:** `TournamentSessionPlayComponent.kt:10`, `:223-227` — `view.window ?: view.session?.window`, гейт по `WINDOW_DELIVERED` | done |
| L6 | петля перечитывания по часам устройства на краю окна | **fixed:** `:36`, `:283`, `:322-333` — серверные часы, нижняя граница, backoff | done |
| L4 | токен ссылки-приглашения — тупик на клиенте | **fixed:** `TournamentSessionModels.kt:139` (`admissionLink`), парсер `:56` | done |
| L8 | страж отказов меряет не ту поверхность | **fixed:** `TournamentRefusalsBindingTest.kt:105-108` — читает модули эмиттеров | done |
| L9 | `attestedDownload` бросает вместо честного «нет записи» | **fixed:** `functions/tournament-policy.js` — `if (record.schemaVersion !== 1) return false;` | done |
| F3 | мёртвая ветка `if (!opened)` | **fixed:** ветки в `functions/tournament-session.js` нет | done |
| F12 | статусы 5.1/5.2 «КОНТРАКТ ОЖИДАЕТ УТВЕРЖДЕНИЯ» | **fixed:** `tickets.toml:40`, `:52` — `done` с записью о принятии 16.10 | done |
| F2 | в круговом прогоне доказан только single-choice | **частично:** в `functions/tournament-session.test.js` появились другие типы ответа (3 вхождения) — глубина покрытия в этом прогоне не читалась | не проверялось |
| 10 (rig) | sink-driven фаза жизненного цикла в `course-tournament-lifecycle-demo.test.js` | **фаза добавлена, полный прогон PASS не достигнут:** четыре попытки, общий эмулятор под нагрузкой (`…-e5-retro-fixpack/README.md:36-60`) | open — hitl |
| F8 | `local.properties` закоммичен с VPS-путём | **принято как норма владельца (E1 снята):** файл отслеживается намеренно — он числится в `.gitignore:20`, но возвращён в индекс (`86980580`) и правился под SDK VPS (`ee50a40c`: «repointed to the VPS SDK»); `local.properties:8` `sdk.dir=/usr/lib/android-sdk`; `ANDROID_HOME` на VPS не задан | accepted |
| F10, L12, F9 | решения владельца: семантика окна воркера, поверхность завершённых событий, CAP-11 | **open:** записей решений нет | open — owner |
| F5, F6, F13 | дубли парсеров, скаффолд `act()`, мёртвый экспорт | не перепроверялись | defer |

### 2. Aggregate views

Не выполнялись в этом прогоне (сужение); прошлые выводы (архитектура чистая, дублирование внутри 5.9) не опровергнуты.

### 3. Линзы bmad-review — inline, один проход (сужение записано)

Объём: строки фиксов (файл:строка в §1), `tickets.toml`, README фикс-пака. Дифф эпика (28 коммитов) и клиентские компоненты не читались. Контракт «не меньше 10 находок» adversarial-линзы не достигнут — сужение, не «чисто».

| ID | Линза | Где | Условие | Последствие | Правка |
|---|---|---|---|---|---|
| E1 | edge-case (hygiene) | `local.properties:8` | машинный файл с путём SDK отслеживается (`ee50a40c`) | снята при перепроверке 20.12: вся работа идёт на VPS (AGENTS.md), остальные worktree собираются без `ANDROID_HOME` — снятие с отслеживания удалило бы файл в них после pull и сломало сборки | без правки; решение записано в дайджест решений 2026-12-20 («Не пункты») |
| E2 | verification-gap (records) | `spec-e5-retro-fixpack.md:5` | `status: in-progress` при девяти закрытых кодовых пунктах; флажки задач не отмечены ни в одном спеке проекта | по спеке не отличить «не начинали» от «остался риг» | в Auto Run Result спеки записать остаток одной строкой (rig-фаза) |

Проверено и чисто (на указанном объёме): одиннадцать кодовых и бухгалтерских пунктов ретро закрыты в месте, названном ретро. Не проверялось: прочие поверхности эпика.

### 4. Качество предыдущего ретро

- **Находки точны:** одиннадцать из одиннадцати перечитанных подтверждены и закрыты; все блокирующие дефекты жили на швах историй — вывод P1 подтверждён.
- **Поведение проверено живым ригом** (rules probe 18/18, HTTP journey, lifecycle) — а не только чтением.
- **Вердикт по правилам:** `rejected` при незакрытой 5.13 и блокирующих находках; вопрос об override задан и остался без ответа.
- **Записи разъехались после ретро:** код фикс-пака на HEAD, спека — `in-progress`, а `RETROSPECTIVE.md` не обновлялся (последний коммит — выпадение/возврат файлов) — читатель ретро считает L1–L9 открытыми.

### 5. Process lessons

- **Каждый блокирующий дефект — на шве двух историй:** ревью каждой истории проходило, ни одна сессия не видела обе стороны. Лекарство — стражи, читающие эмиттеры другой стороны; фикс-пак их добавил (L8).
- **Зелёные тесты кодировали недостижимые формы:** тесты компонентов строили вручную квитанции, которых сервер не производит (L1, L2).

## Behavior verification

- **В этом прогоне:** `functions`-гейт на HEAD `2ccfedc6` — 143 of 143 suites passed, exit 0 (фактически 142: `submit-mutation-terms.test.js` пропустила себя и учтена как PASS). Сюиты эпика — PASS.
- **Не исполнено (сужение записано):** JVM-гейты клиента, риг (полный жизненный цикл с sink-фазой), устройство. Приняты как записанные: прогоны ретро 19.10 и фикс-пака 27.10, кампания 03.11 (5.13 PARTIAL).

## Previous-retro follow-through

Селектор — номер пункта «Action items» (`RETROSPECTIVE.md:113-133`); stories mode — трекера нет.

| # | Item (сокр.) | Landed? | Evidence (HEAD) | Argued status |
|---|---|---|---|---|
| 1 | L3: кап 16 строк + граничная фикстура + hash-pin | **yes** | `TournamentEventWireParser.kt:256` | **done** |
| 2 | L1: ACK по доставленному окну; тесты через вывод парсера | **yes** | `TournamentSessionPlayComponent.kt:223-227` | **done** |
| 3 | L2: причина отказа на проводе | **yes** | `functions/tournament-service.js:281` | **done** |
| 4 | L4: токен ссылки на клиенте | **yes** | `TournamentSessionModels.kt:139` | **done** |
| 5 | L5: `recordDownload` требует COURSE | **yes** | `course-tournament-controller.js:371` | **done** |
| 6 | L6: перечитывание по серверным часам | **yes** | `TournamentSessionPlayComponent.kt:322-333` | **done** |
| 7 | L7: парсируемый пустой список призов | **yes** | `course-tournament-controller.js:99` | **done** |
| 8 | L8: страж отказов по эмиттерам | **yes** | `TournamentRefusalsBindingTest.kt:105-108` | **done** |
| 9 | L9: `attestedDownload` возвращает false | **yes** | `functions/tournament-policy.js` | **done** |
| 10 | rig: sink-driven сессия с READY_ACK и FORCED_CUTOFF | частично | фаза в тесте есть; полный PASS не достигнут (`…-e5-retro-fixpack/README.md:36-60`) | open — hitl |
| 11 | F3/L10/F12: мёртвая ветка, `Advance`, статусы 5.1/5.2 | **yes** (F3, F12) | ветки нет; `tickets.toml:40`, `:52` | **done** — L10 не сверялся |
| 12 | F10: семантика окна воркера | no evidence found | — | open — owner |
| 13 | L12: поверхность завершённых событий | no evidence found | 5.13 PARTIAL показывает общий `FAILED_PRECONDITION` на старте раунда | open — owner |
| 14 | 5.13 device proof по списку L | частично | PARTIAL 03.11 | open — owner (hitl) |
| 15 | F9: CAP-11 «курс остаётся в библиотеке» | no evidence found | — | open — owner |
| 16 | конвенции P1/P2 | no evidence found | записи правила нет | open — process |
| 17 | F5/F6/F8/F13 | no evidence found | F8 принят как норма (см. E1) | defer; F8 — accepted |

Итог: 17 пунктов — **10 landed** (1–9, 11), **1 частично** (10 — rig), **4 open — owner** (12–15), **1 open — process** (16), **1 defer** (17).

## Action items

Новые items (предложены; stories mode — трекера нет).

| # | Item | Source | Owner | Kind |
|---|---|---|---|---|
| 1 | Закрыть F8 fix-пака как принятую норму: `local.properties` отслеживается намеренно (VPS-конвенция); снимать нельзя без `ANDROID_HOME` в остальных worktree (E1) | E1 | orchestrator | records |
| 2 | Прогнать полный `course-tournament-lifecycle-demo.test.js` со sink-фазой на спокойном риге до PASS и записать в evidence (пункт 10) | §1 | owner | hitl |
| 3 | Records: в `spec-e5-retro-fixpack.md` отметить закрытые задачи и записать остаток (rig-фаза); в `RETROSPECTIVE.md` — след закрытия L1–L9 (E2) | E2 | orchestrator | records |
| 4 | Решения: семантика окна воркера (F10), поверхность завершённых событий (L12), формулировка CAP-11 (F9) | §1 | owner | decision |

## Acceptance verdict

**rejected** — машинный вердикт. Критерии **declared**; `pending_stories` = **5.13** (`tickets.toml:188`).

- **Незавершённая стори:** 5.13 — PARTIAL (маршрут организатора и допуск доказаны; старт раунда на устройстве не пройден).
- **Блокирующие находки ретро 19.10 закрыты** фикс-паком (L1–L9 на месте); полный жизненный цикл на риге с sink-фазой не достигнут.
- **Решение человека перекрывает вердикт:** вопрос об override задан 19.10 и остался без ответа.

## Open questions

1. **5.13:** какая часть джорни осталась — старт раунда с именованным отказом вместо общего `FAILED_PRECONDITION`?
2. **Завершённые события:** отдельная поверхность для участника или включить FINISHED в список обнаружения (L12)?
3. **Окно воркера:** воркер закрывает окно только через sweep — подтверждается ли как семантика O1 (F10)?
