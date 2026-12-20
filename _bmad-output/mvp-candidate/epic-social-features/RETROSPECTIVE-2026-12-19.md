---
epic: 8
date: 2026-12-19
verdict: accepted-with-open-items
criteria: declared
headless: false
track: mvp-candidate
epic_slug: epic-social-features
spec_folder: _bmad-output/mvp-candidate/epic-social-features
previous_retro: _bmad-output/mvp-candidate/epic-social-features/RETROSPECTIVE.md
head: 2ccfedc6
---

# Ретроспектива — epic-social-features («Polls, private quizzes, operation history»), mvp-candidate эпик 8, прогон 2026-12-19

Свежий прогон workflow bmad-retrospective по всем завершённым эпикам SchoolQuiz (запрос владельца от 2026-12-19). Предыдущее ретро — `RETROSPECTIVE.md` (разбор 2026-10-25 → **rejected** → перевёрстка 2026-10-28 → `accepted-with-open-items` → независимая верификация второй сессией) — не переписано; здесь его 10 открытых пунктов перевёрстки и 2 action item исходного разбора сверены с HEAD `2ccfedc6`. Stage A (доказательства) выполнен агентом полностью; вошедшие сюда утверждения перепроверены оркестратором на HEAD. Не путать с «эпиком 8» сентябрьской линии sync.

## Epic summary

- **Режим и критерии:** stories mode (тикетинг mvp-candidate: `epic-social-features.md` + `tickets.toml`, отдельных файлов историй нет). **6/6 стори `done`** (8.1–8.6), `pending_stories` пуст. У 8.3, 8.4, 8.6 при `done` открыты waits `hitl: device proof …` (`tickets.toml:49`, `:64`, `:91`; `hitl = true` — `:51`, `:66`, `:93`) — по записанному правилу объёма «код + тесты» (`tickets.toml:5-7`), с пометкой «device-пруф — рецепт для владельца» (`:52`, `:67`). Критерии — declared («Done when» 1–5, CAP-24/25/26).
- **Диапазон:** `0d25ac8c^..aaf82ac7` (инсепшн 08.10 → закрытие документации 23.10) на общей линии ночных веток; собственных коммитов эпика **24** по subject: инцепшн `0d25ac8c`; 8.1 — `f8505214`; 8.2 — `bfc9ce43`, `ae29ce67`, `65facba7`, `c39b1157`, `cf7a0a6f`, `724b75fd`, поправка ключа голоса `402c5882`, `681b93d7`; двухустройственный прогон и его записи `2b92b123`, `5060ed67`, `e40049f8`, `e8dab358`; 8.3–8.6 — `f4094df8`, `6a7d25b1`, `d9c8821f`, `d713bade`, `affb8b18`, `45f7e9c8`, `620b3b84`, `283537bc`, `287f4ada`, `aaf82ac7` (таблица прошлого ретро и первая редакция этого списка знали 15). После ретро: фикс-пак перевёрстки (`d2071203`, `87e8fef7`, `7d64d4c7`, `8a370756`, 2026-10-28) и «ретро-2» (`43f9358e`, 2026-10-28 — серверная половина; `2ccfedc6`, 2026-11-04 — клиентская, он же HEAD).
- **Ретро-2** оформлено не ретро, а багфикс-спекой `_bmad-output/implementation-artifacts/spec-e8-social-retro2-dev-fixes.md` (`status: done`, `baseline_revision: 8a370756`): закрытие открытых пунктов перевёрстки записано в другом артефакте.
- **Inventory:** эпик-документ, `tickets.toml` со статус-комментариями, контракты `ux-o7-poll-contract.md`, `ux-o10-own-ledger-projection-contract.md`, evidence 22–23.10, спека ретро-2 с triage-логом. Журналов сессий нет. В папке эпика лежит нетрекнутый `._ux-o7-poll-contract.md` (SMB AppleDouble; в Git его нет).

## Findings

### 1. Открытые пункты перевёрстки (10) на HEAD

| № | Пункт | На HEAD `2ccfedc6` | Источник |
|---|---|---|---|
| 1 | миграция/слив очередей со старым ключом голоса | **landed:** механика `OutboxKeyRepair.rewritePendingKeys` (только `WAITING`/`WAITING_PRECONDITION`, занятый ключ пропускается), правило `PollVoteKeyRepair.migratedKey` (дописывает `-u-<uid>`), реализация `RoomOutboxStore.rewritePendingKeys`, защищённый `UPDATE … WHERE mutation_id = :from` | `2ccfedc6`; `OutboxKeyRepair.kt`, `PollVoteKeyRepair.kt`, `OutboxDao.kt:313-320`, `RoomOutboxStore.kt:50-62` |
| 2 | наблюдение очереди поверхностью опросов; resume-индекс | **landed:** `PollOutboxRepository.observe(ownerUid, seriesIds)` поверх `OutboxStore.observeEntity`; `restartOutboxObservation()` — `DefaultPollsComponent.kt:110`, `:188`, `:418`; resume-индекс — `:98` `(entry?.answeredCount ?: 0).coerceIn(0, maxIndex)` → `:102` | `2ccfedc6`; `PollOutboxRepository.kt` (45 строк), `DefaultPollsComponent.kt` |
| 3 | громкое усечение списка серий | **landed:** `fail("SOURCE_TOO_LARGE")`, когда список серий упёрся в потолок (`:164`; `:73` — прежний предел байтов ответа) | `43f9358e`; `functions/poll-views.js:164` |
| 4 | гигиена поправки §2 (одна формула, KDoc, литералы, journey-ключ) | **landed по содержанию:** контракт `ux-o7-poll-contract.md:57-59` — `…-u-<uid>` «единственная нормативная форма», `:64-66` — прежняя формула «историческая сноска»; journey `scripts/demo-fixtures/poll-journey.js:138`; литералы `UxO7PollVoteIdentityContractTest.kt:31`, `:42`, `:89-92`. **Атрибуция в теле `2ccfedc6` не подтверждается:** коммит относит гигиену контракта/journey к `43f9358e`, а там три других файла; оба файла попали в HEAD только через выпадение `503e5413` и возврат `199cc8ac` | Stage A §7; `git diff 7b1ca469 HEAD` |
| 5 | композитные индексы против index-enforcing Firestore до первого боевого вызова | **open — owner (hitl):** из репозитория не наблюдаемо; `firestore.indexes.json` содержательно не менялся с `283537bc` (23.10; далее только выпадение и возврат) | `git log -- firestore.indexes.json` |
| 6 | device-пруфы 8.3/8.4/8.6; решения UX-16, кивок §2, масштаб опросов, округление | **open — owner:** записей о решениях не найдено; масштаб и округление на месте: `maxVoteScan: 500` (`functions/poll-views.js:30`; выход за потолок — громкий отказ, `:182`, `:224`), `percentOf` усекает до целого (`PollsScreen.kt:391`) | grep |
| 7 | refactor: разбиение `DefaultQuestCreateComponent.kt` (1920), стратегия разгрузки `index.js` (9193) | **open, оба числа изменились:** `DefaultQuestCreateComponent.kt` — 1920 на закрытии эпика (`aaf82ac7`) → **2138**; `index.js` — 9 185 → 8 514 (−671), из них −1 556 — удаление мира живых проверяющих (`60d5484a`: +52 / −1 608), не стратегия разгрузки; `QuestCreateScreen.kt` вошёл в красную зону после эпика: 820 → 1037 | `wc -l`; `.claude/rules/kotlin-conventions.md:26-28` |
| 8 | атомарность публикации под контеншном (строгий эмулятор) | **частично:** тест `poll-vote-handler.test.js:257` («two publications over the same basis resolve by retry to one revision and a named conflict») есть; заглушка однопоточна (`spec-e8-social-retro-fixes.md:18-25`), прогона под строгим эмулятором нет | `43f9358e` |
| 9 | три ветки `applyPublishPollSeries` без тестов | **landed:** `poll-vote-handler.test.js:212` (повтор намерения), `:226` (expected на отсутствующей серии), `:236` (sameContent и порядок ключей; комментарий `:239` «Open item 9») | `43f9358e` |
| 10 | процесс: тесты агрегатов наследуют продакшн-генераторы id; ранние истории получают линзовый проход до ретро | **open:** письменного правила нет (`git grep` по `_bmad-output/mvp-candidate`, `.claude/rules`, `AGENTS.md` — 0); частичное применение — `PublishPollSeriesOptionIdsTest.kt` | Stage A §7 |

### 2. Aggregate views (Stage A; сужения — в тексте)

- **God-классы:** `DefaultQuestCreateComponent.kt` 1920 → 2138 (красная зона > 1000 — `.claude/rules/kotlin-conventions.md:26-28`; рос и после эпика); `QuestCreateScreen.kt` 820 → 1037 — красная зона после эпика; `DefaultPollsComponent.kt` 487 → 602 (жёлтая после факт-пака `2ccfedc6`); `functions/index.js` 9 185 → 8 514 — уменьшение в основном за счёт удаления ревью (`60d5484a`), не стратегии разгрузки.
- **Границы (проверено, чисто):** domain/data в `shared/feature/*`, presentation в `android/feature/*`, state holders — Decompose-компоненты (`AGENTS.md:13-15`); ViewModel в собственных путях эпика — 0; `Repository|RemoteDataSource|Firebase|Firestore` в пяти экранах эпика — 0 (`AGENTS.md:16`); обратные рёбра quizzes-screen → android app-shell, shared app-shell → social, social ↔ economy — 0. Новые модули: `shared/feature/internet/social/{domain,data}` (`ae29ce67`), `android/feature/internet/social/presentation` (`65facba7`); social/data → `:shared:core:outbox`.
- **Дублирование:** `function unavailable(condition) { if (!condition) fail("UNAVAILABLE"); }` — `arena-lifecycle-views.js:53`, `arena-ticket-recovery.js:16`, `poll-views.js:47`; `private const val MIN_MULTIPLE_CORRECT = 2` — `DefaultQuestCreateComponent.kt:99` и `QuestQuestionEditorUiState.kt:13`; `OperationHistoryScreen.kt` ↔ `LessonEarningsScreen.kt` — 26 одинаковых строк Compose-каркаса (без import, ≥ 34 символа; оба экрана 8.6 из одного коммита `45f7e9c8`).
- **Расхождение обработки ошибок внутри эпика:** «нет сессии» — типизированный отказ `PrivateQuizEntry.Refused(PrivateQuizEntryRefusal.AUTH_REQUIRED)` (`StartPrivateQuizAttemptUseCase.kt:33`, 8.4) и `Result.failure(IllegalStateException("own history requires a session"))` (`ObserveOwnHistoryUseCase.kt:25`, 8.6); правило `.claude/rules/use-cases.md:9`, `:19` предписывает `Result<T>` — от правила отклоняется типизированная ветка.
- **Дрейф ссылки в трекере:** `tickets.toml:67` называет тестом 8.4 `PrivateCompletionPresentationTest` — удалён `283537bc` («Removed dead privateCompletionOnly field/branch/test»), на HEAD — 0 файлов.
- Новая механика ремонта ключей — общий интерфейс в `core/outbox` (33 строки), правило — у фичи (39 строк), реализация — в persistence: слои соблюдены, ядро в тело записи не смотрит.

### 3. Линзы bmad-review — inline, один проход (сужение записано)

Три линзы выполнены оркестратором за один проход. Объём — самый свежий код репозитория, коммит HEAD: `OutboxKeyRepair.kt` (целиком), `PollVoteKeyRepair.kt` (целиком), `PollOutboxRepository.kt` (целиком), `OutboxDao.rewriteMutationKey` (`:305-320`), `RoomOutboxStore.rewritePendingKeys` (`:50-62`). Клиентская поверхность опросов (`DefaultPollsComponent`), серверные poll-обработчики, тесты не читались. Контракт «не меньше 10 находок» adversarial-линзы не достигнут — сужение, не «чисто».

| ID | Линза | Где | Условие | Последствие | Правка |
|---|---|---|---|---|---|
| E1 | edge-case (записанный defer) | `RoomOutboxStore.kt:55-59`; `OutboxDao.kt:306-311` | чтение ожидающих рядов и построчная проверка-обновление идут без транзакции: проход очереди, стартовавший между ними, отправит ряд со старым ключом (один отказ «belongs to another account», +1 попытка); вставка того же ключа писателем между проверкой и `UPDATE` ронит проход на уникальном индексе | один потерянный шаг попытки; следующее прохождение ремонтирует; в спеке ретро-2 обе гонки записаны как defer | без правки; держать как записанный defer |

Проверено и чисто (на указанном объёме): повтор прохода ничего не переписывает (`WHERE mutation_id = :from`); занятый целевой ключ пропускается до обновления (`:58`); карантин и конфликт не вскрываются; правило различает формы ключа точным хвостом (`PollVoteKeyRepair.kt:34-37`); пустой список серий даёт пустой ответ без запросов (`PollOutboxRepository.kt:37-39`). Не проверялось: всё вне пяти файлов.

### 4. Качество предыдущего ретро (25.10 → 28.10)

- **Полный цикл по правилам:** `rejected` вынесен при невыполненном критерии 1 и блокирующей находке владения (`:113-120`) → фикс-пак → перевёрстка с восстановленным критерием (`:166-173`) → **независимая верификация второй сессией с воспроизведением RED→GREEN** (`:196-211`). Лучший образец среди 18 эпиков.
- **Открытые пункты перевёрстки не доведены до того же документа:** шесть из десяти закрыты ретро-2 (`43f9358e`, `2ccfedc6`), а `RETROSPECTIVE.md` об этом не знает — follow-through разнесён по двум артефактам (ретро и багфикс-спека).
- **Frontmatter без `epic:`** (только `date`, `rerack-date`, `verdict`, `criteria`, `headless`) — как у ретро эпика 2 этой линии.
- **Метаданные ретро-2:** `review_loop_iteration: 0` при трёх исполнённых линзах и triage-логе 2026-11-04 (`spec-e8-social-retro2-dev-fixes.md:12-13`, `:156-177`) — тот же симптом, что m1-8: ревью было, счётчик — нет.
- **Два раздела вердикта в одном файле:** «Acceptance verdict» `:113` — `rejected` (исходный разбор) и «Acceptance verdict (перевёрстка)» `:166` — `accepted-with-open-items`; так же сдвоены Behavior verification (`:82`, `:160`) и Assumptions (`:130`, `:188`). Читатель по первому вхождению получит `rejected`; гейт по frontmatter — правильный вердикт.
- **`headless: false` (`:6`) при перевёрстке, которая называет себя headless** (`:188`, `:213`).
- **Таблица коммитов неполна:** 15 собственных коммитов по subject (`:17`, `:134`) против 24; `git_evidence.py` по полному диапазону не завершён (`:134`).
- **Две находки без пунктов:** № 12 (валидация авторинга, `:66` «low, отложить») — ни в action items, ни в open items; № 11 (uid по чарсету) — только в Open questions (`:127`).
- **Список открытых пунктов устарел относительно HEAD:** шесть из десяти (`:175-186`) закрыты позже, документ об этом не знает.
- **Выборочная сверка восьми находок прошлого ретро по HEAD:** держатся 3 (масштаб `maxVoteScan`, усечение процентов, индексы), уже исправлены 4 (countsFor, владение/транзакция, усечение списка серий, resume-индекс), неверных — 0.

### 5. Process lessons

- **rejected → fix → независимая проверка работает:** обе блокирующие находки закрыты за три дня и воспроизведены.
- **Второй раунд без второго ретро:** закрытие десяти пунктов шло по спеке багфикса; читателю ретро нужно знать о её существовании.
- **Отложенный refactor не сдерживает рост:** god-компонент вырос на 218 строк после того, как его разбиение отложили; следом в красную зону вошёл `QuestCreateScreen.kt`.
- **«Закрыто» в теле коммита без файла в стате:** `2ccfedc6` приписывает гигиену контракта `43f9358e`, где её нет; истина восстановилась только по diff'у `7b1ca469..HEAD`.
- **Правка жила вне Git:** контракт и journey удалены из индекса `503e5413` и правились в рабочем дереве; в Git вернулись `199cc8ac` — три дня коммиты факт-пака существовали без них.
- **Параллельные сессии в общем дереве:** `e8dab358` (18.10) — «epic-8 run HALTed — shared tree held by active sibling session».

## Behavior verification

- **Исполнено в этом прогоне:** functions-гейт на HEAD `2ccfedc6`, no-env форма — **143 of 143 suites passed, exit 0** (фактически 142: `submit-mutation-terms.test.js` пропустила себя и учтена как PASS, `functions-gate-noenv.log:5218`, `:6091`; ещё один кейс пропущен, `:1349`). Сюиты эпика — PASS: `own-history-views.test.js` (`functions-gate-noenv.log:6047`), `poll-views.test.js` (`:6049`), `poll-vote-handler.test.js` (`:6050`), `private-quiz-gate.test.js` (`:6056`), `private-quiz-negative.test.js` (`:6057`), `private-quiz-run.test.js` (`:6058`), `private-quiz-settings.test.js` (`:6059`); смежные `mvp-isolation.test.js` (`:6042`), `arena-tickets.test.js` (`:5988`).
- **Не исполнено (сужение записано):** JVM/Android-гейты (`social/domain`, `social/data`, `core/outbox`, `core/persistence` — тесты ремонта ключей `PollVoteKeyRepairTest`, `OutboxKeyRepairPersistenceTest` не гнались: canonical `ciCheck` красный без owner-local `apps/android-next/src/debug/google-services.json`; тяжёлые gradle-прогоны на общем хосте не запускались); двухустройственный прогон опросов, строгий эмулятор Firestore, device-пруфы 8.3/8.4/8.6 — не упражнены. Приняты как записанные: прогоны перевёрстки и её независимой верификации (`RETROSPECTIVE.md:160-165`, `:204-209`), не перепроверялись.

## Previous-retro follow-through

Селектор — номер пункта раздела «Open items» перевёрстки (`RETROSPECTIVE.md:175-186`) и action items 1–2 исходного разбора (`:100-111`); stories mode — трекера нет.

| # | Item (сокр.) | Landed? | Evidence (HEAD) | Argued status |
|---|---|---|---|---|
| 1 | миграция ключей голоса | **yes** | `2ccfedc6`: `OutboxKeyRepair`, `PollVoteKeyRepair`, `rewritePendingKeys` (`OutboxDao.kt:313-320`, `RoomOutboxStore.kt:50-62`); тесты `PollVoteKeyRepairTest`, `OutboxKeyRepairPersistenceTest` | **done** |
| 2 | наблюдение очереди поверхностью; resume-индекс | **yes** | `PollOutboxRepository.observe`; `DefaultPollsComponent.kt:98`, `:102`, `restartOutboxObservation()` `:110` | **done**; остаток — три low-defer ретро-2 «решение за владельцем» (`spec-e8-social-retro2-dev-fixes.md:18-62`) |
| 3 | громкое усечение списка серий | **yes** | `43f9358e`: `poll-views.js:164` | **done** |
| 4 | гигиена поправки §2 | **yes** (по содержанию) | контракт `ux-o7-poll-contract.md:57-59`, `:64-66`; journey `poll-journey.js:138`; литералы `UxO7PollVoteIdentityContractTest.kt:31`, `:42`, `:89-92` | **done**; атрибуция в теле `2ccfedc6` неверна |
| 5 | композитные индексы до прода | no evidence found | `firestore.indexes.json` не менялся с `283537bc` | open — owner (hitl) |
| 6 | device-пруфы и продуктовые решения | no evidence found | `maxVoteScan: 500` (`poll-views.js:30`), усечение `PollsScreen.kt:391`; evidence-каталогов private/history/polls после 22.10 нет | open — owner (hitl) |
| 7 | refactor god-компонента и `index.js` | no evidence found | 1920 → 2138; 9 185 → 8 514 (−1 556 — чужое удаление) | open — отложено |
| 8 | атомарность под контеншном | landed как тест ветки | `poll-vote-handler.test.js:257`; реальный контеншн не демонстрировался | done (ветка) / open (реальный контеншн) |
| 9 | три ветки публикации без тестов | **yes** | `poll-vote-handler.test.js:212`, `:226`, `:236` | **done** |
| 10 | правила волны | no evidence found (письменного правила) | `git grep` — 0; частично: `PublishPollSeriesOptionIdsTest.kt` | open |
| AI 1 (25.10) | `countsFor` без оси вопроса (находка 1) | **yes** | `d2071203`: `poll-views.js:133-135`; `poll-views.test.js:187` | **done** — подтверждено в коде |
| AI 2 (25.10) | владение серией + транзакция (находки 2, 3) | **yes** | `d2071203`: `index.js:2421` (`applyPublishPollSeries`), `:2445` (`runTransaction`), `:2453-2454` («Poll series belongs to another account») | **done** — подтверждено в коде |

Итог: 12 пунктов — **8 landed** (1, 2, 3, 4, 9 и оба action item 25.10 — подтверждено в коде; 8 — как тест ветки), **4 без свидетельств** (5, 6 — owner/hitl; 7 — refactor; 10 — правило).

## Action items

Новые items (предложены, не применены; stories mode — трекера нет).

| # | Item | Source | Owner | Kind |
|---|---|---|---|---|
| 1 | Records: дописать в `RETROSPECTIVE.md` след закрытия пунктов 1–4, 8, 9 ретро-2 (`43f9358e`, `2ccfedc6`) — follow-through разнесён по двум артефактам | §4 | orchestrator | records |
| 2 | `DefaultQuestCreateComponent.kt` (2138): завести историю разбиения или записать принятие — отложенный с 25.10 рост продолжается | §2 | owner | decision |
| 3 | Удалить нетрекнутый `._ux-o7-poll-contract.md` из папки эпика (SMB AppleDouble; общий пункт m1-9) | Epic summary | owner | cleanup |
| 4 | `tickets.toml:67`: статус 8.4 называет тестом `PrivateCompletionPresentationTest`, удалённый `283537bc` (на HEAD — 0 файлов); обновить статус-комментарий | §2 | orchestrator | records |
| 5 | Одна форма отказа «нет сессии» в use case: типизированный `Refused` (8.4) или `Result.failure(IllegalStateException)` (8.6) — правило `use-cases.md:9`, `:19` говорит за `Result<T>` | §2 | owner | decision |
| 6 | Находки № 11 и № 12 (`RETROSPECTIVE.md:66`, `:127`): завести пункты или записать отказ — в action items и open items их нет | §4 | orchestrator | records |
| 7 | `ux-o7-poll-contract.md:57-59`: поправка §2 объявлена «единственной нормативной формой»; запись подтверждения владельца не найдена — подтвердить или аннулировать | §1 | owner | decision |
| 8 | До первого боевого вызова истории операций и начислений — прогон композитных индексов против index-enforcing Firestore (пункт 5 перевёрстки) | §1 | owner | hitl |

## Acceptance verdict

**accepted-with-open-items** — критерии **declared** («Done when» 1–5); 6/6 стори `done`, `pending_stories` пуст. Статусы честны по записанному правилу объёма «код + тесты» (`tickets.toml:5-7`); у 8.3, 8.4, 8.6 waits `hitl: device proof` открыты, device-пруфов после 22.10 нет (вопрос 4). Основание — перевёрстка 2026-10-28 и её независимая верификация (обе блокирующие находки закрыты, RED→GREEN воспроизведён); в этом прогоне серверные сюиты эпика зелёные, клиентские гейты не гнались (сужение). Открыты: подтверждение индексов, device-пруфы и продуктовые решения владельца, отложенный refactor. Решение человека может перекрыть этот вердикт.

## Open questions

1. **Композитные индексы:** был ли строгий эмулятор/прод-проект до первого боевого вызова истории операций и начислений (пункт 5)?
2. **Масштаб опросов и правило округления процентов** — решения владельца с 25.10 не найдены (пункт 6).
3. **God-компонент 2138 строк:** история разбиения или принятие?
4. **`done` с открытым `hitl`:** могут ли 8.3, 8.4, 8.6 оставаться `done`, пока waits «hitl: device proof …» (`tickets.toml:49`, `:64`, `:91`) не закрыты?
5. **Кивок владельца по поправке §2** (ключ голоса) и **UX-O16** (обнаружение приватных квизов; в `_bmad-output/specs/spec-schoolquiz3.0/contract-map.md` — 0 вхождений) — решений в записях нет.
6. **Три low-defer ретро-2** (`spec-e8-social-retro2-dev-fixes.md:18-62`): остаются за владельцем или снимаются?
