---
epic: 3
date: 2026-12-19
verdict: accepted-with-open-items
criteria: declared
headless: false
track: mvp-candidate
epic_slug: epic-arena-completion
spec_folder: _bmad-output/mvp-candidate/epic-arena-completion
previous_retro: _bmad-output/mvp-candidate/epic-arena-completion/RETROSPECTIVE.md
head: 2ccfedc6
---

# Ретроспектива — epic-arena-completion («Arena: durable attempts, ratings, season»), mvp-candidate эпик 3, прогон 2026-12-19

Повторный прогон по скиллу bmad-retrospective на текущих доказательствах (HEAD `2ccfedc6`, ветка `night/e7-commerce`). Предыдущее ретро — `RETROSPECTIVE.md` от 2026-10-22 (accepted-with-open-items) с «Status update 2026-10-28»; этот документ его не заменяет, а сверяет с деревом на HEAD и дописывает то, чего в нём не было.

## Epic summary

- **Что ретроспектируется:** mvp-candidate эпик 3 — `epic-arena-completion`, CAP-7..CAP-10 (`_bmad-output/mvp-candidate/tickets.toml:18-23`). Спека `_bmad-output/mvp-candidate/epic-arena-completion.md`, критерии объявлены — «Done when» 1–5 (`:23-29`).
- **Полнота (stories mode):** список стори — 12 записей `[[story]]` папочного `tickets.toml`; все 12 `done`, у каждой явный ключ `status`; `pending_stories` = **∅**. Blob `tickets.toml` (`48ce930c`) байт-в-байт одинаков на последнем коммите эпика `949cbc69`, на последнем story-коммите `0cba5717` и на HEAD — статусы после закрытия не менялись. `sprint-status*.yaml` к этой инициативе не относятся и не читались.
- **Диапазон диффа:** якорь прошлого ретро `afc55aaa^..949cbc69` перепроверен (оба конца существуют, `949cbc69` — предок HEAD; 298 коммитов, из них 1 чужой merge `bf4b32a7`). Окно общее для эпиков 4/5/6/7/8 и монетизации, поэтому читается **суженный по субъектам набор — 51 не-merge коммит** эпика (`bmad(epic3)` / `epic3(3.N)` / `epic3: story closed` / scope `(arena)` / fix-chain consent-settle-replay): 391 путь, 43 бинарные ревизии (все в `docs/agents/evidence/**`), текст +25 307/−68; из них код-или-конфиг — 49 файлов +3 973/−39, документация/свидетельства — 305 файлов +21 110. Production-код эпика — только стори 3.2 (семейство ONLINE-O2) и 3.9 (consent/settle-replay chain); остальные стори закрыты прогонами на риге и скриптами.
- **Инвентарь доказательств:** спека с критериями — есть; стори-файлов нет (стори живут в `tickets.toml`, отчёты — в комментариях строк); 15 evidence-папок `docs/agents/evidence/2026-10-09..10-arena-*`, `2026-10-20-arena-39-rig`, `2026-10-21-arena-39-settled`, `2026-10-21-consent-flow`; сменные отчёты `docs/agents/night-2026-10-08-evening|09|09-evening|10` — для 3.1–3.10, **для цепочки 3.9 (19–21.10) сменного отчёта нет** (только тела коммитов и README) → анализ процесса по логам для 3.9 сужен; предыдущее ретро и fix-pack-спека `implementation-artifacts/spec-e3-retro-fixpack.md` (status done) — есть.
- **Как шёл этот прогон (сужения записаны прямо):** сбор доказательств (полнота, диапазон, `git_evidence`, stage-дифф, инвентарь) сделал субагент (`evidence.md`, разделы 0–5); проверку прошлых находок на HEAD, три линзы bmad-review и консолидацию выполнил оркестратор **inline** — субагенты-ревьюеры не получили слотов у провайдера модели. Линзы шли по HEAD-коду двух production-сториз (3.2 и 3.9): `ArenaOnlineO2Adapter.kt` целиком, `ArenaRunHost.kt:128-192, 283-336`, `AttemptSettlementReceiptParser`/`SettlementReplayReceipt`, `OutboxEngine.kt:226`, `RoomSyncRunTraceStore`, `LessonRunnerScreen.kt:106-122`, обе `acceptTerms`; **не читались**: риг-драйверы `scripts/demo-fixtures/*.js` (1 371 строк диффа), тестовые секции диффа (1 160 строк) и обе семьи wire-парсеров — по ним используются находки прошлого ретро (A3–A5, L7–L10) с их HEAD-статусом, без повторного review.

## Findings

### 1. Прошлые находки на HEAD (сверка кода, а не записи)

| прошлый id | суть (RETROSPECTIVE.md) | HEAD-статус | источник на HEAD |
|---|---|---|---|
| L1+L2 | settle-replay ACK сохраняет фиктивную квитанцию; ветка без guard'а операции | **fixed** 455f19ee (2026-10-25) | `shared/core/outbox/…/OutboxEngine.kt:226` — `error is SyncError.SettlementAlreadyRecorded && record.operation == OutboxOperations.…`; маркерная квитанция вынесена в `shared/core/outbox/…/SettlementReplayReceipt.kt` |
| L3 | кнопка Send у NEEDS_RECOVERY ничего не отправляет | **fixed** c305427a — кнопка закрыта | `…/presentation/ui/ArenaRunnerContent.kt:361-372`: `SYNC_STATUSES = {PENDING_COMPLETION, PENDING_CANCEL, SETTLED_AWAITING_RECEIPT}`, комментарий называет «ретро L3» |
| L4 | асимметрия guard'а `acceptTerms` двух рановеров | **fixed** c305427a + c42d0c9c | `ArenaRunHost.kt:317-331` и `DefaultLessonRunnerRootComponent.kt:237-252`: оба ловят `Throwable`, оба пробрасывают `CancellationException` — расхождения нет |
| L5 | диалог условий: подъём по глобальному вердикту; «Позже» уводит с экрана | **fixed** c305427a | `LessonRunnerScreen.kt:111-122` — `onDismissRequest` и «Позже» → `onDismissTermsConsent`; `ArenaRunHost.kt:283-296` — диалог поднимается только при `pending != null && consentVerdict == true` |
| L6 | read-side синк-трейса не знает новую ветку | **fixed** 6521e5df | `shared/core/persistence/…/RoomSyncRunTraceStore.kt:138` |
| L7a–e | рёбра первого внедрения адаптера ONLINE-O2 | **fixed** 98539e88 — с остатком, см. находку E1 ниже | `ArenaOnlineO2Adapter.kt:52-56, 90-104, 153-155, 180, 222, 225-226` |
| L8 | демо-фикстуры деградируют молча | **fixed** ba915081 | `scripts/demo-fixtures/rating-pins.js`, `repair-pin.js`; `scripts/package.json:7` (`verify:demo-fixtures`) и lint-список включает `demo-fixtures/*.js` |
| L9 | SHA-пины фикстур поправлены правкой ожиданий | **fixed** (лендинг на истории HEAD — c415d09d, затем правка 42f5be89; не 19f8c255 — см. Q2) | `functions/generate-arena-client-fixtures.js`, `functions/_firestore-stub.js` — tracked |
| L10 | непокрытые SDK-маппинг и consent-flow | **fixed частично** | typed-refusal тесты (98539e88), `DefaultLessonRunnerRootComponentTest`/`ArenaRunHostTest` (c42d0c9c); слепое пятно `androidTest` = только компиляция в `ciCheck` — **осталось** (`build.gradle.kts:36, 74`) |
| L11 | `TournamentNotice`; вариант `mvpb` без guard'а | **fixed / открыто** | `TournamentNotice` — 919be5a5; по `mvpb` в `apps/android-next/build.gradle.kts` есть только создание варианта (`:115-118`), решения владельца нет (item 8) |
| A1 | у семейства ONLINE-O2 ноль production-caller'ов | **fixed** 98539e88 | `ArenaOnlineO2Adapter` вызывается из `…/component/ArenaRunHost.kt` (`requestServerResume`, `:131-192`) |
| A8 | fix-chain без строки в реестре; сиротские deferral'ы | **open** (owner) | `tickets.toml` blob не менялся с `0cba5717` |

### 2. Aggregate views (сужены: детерминативные меры — только размер файлов)

- **God-class / size growth — накопление за пределами эпика.** `DefaultLessonRunnerRootComponent.kt`: 651 строка до эпика (`44611fc8`) → 678 на конце эпика (`949cbc69`) → **916 на HEAD**; `ArenaRunHost.kt`: 471 → 514 → **645**; `LessonRunnerScreen.kt`: 587 → 610 → 655. Сам эпик дал +27/+43/+23; остальное — fix-pack (c305427a +26/−1, c42d0c9c +17/−1, 98539e88 +107 в `ArenaRunHost`) и стори 4.22/4.23 другого эпика (e51cfe5f, 63a98954). «Жёлтая зона 600», на которую ссылалось ретро epic-commerce (`implementation-artifacts/epic-7-retro-2026-10-25.md:28`), пройдена обоими компонентами — кандидат на выделение (terms-consent handling, side-channel окна) при следующем касании; это не дефект эпика, а межэпическая сумма.
- **Architecture delta:** новых модулей в суженном наборе нет утверждения — граф зависимостей не строился (сужение); проверено одно ребро, заявленное прошлым ретро как «machinery without a caller»: теперь доменный `ArenaOnlineO2Adapter` вызывается из presentation-компонента `ArenaRunHost` через `ArenaRunCoordinator` (98539e88), слои не перевёрнуты (домен не импортирует presentation).
- **Duplication / pattern divergence (A3–A5):** не перечитывались (сужение); на HEAD видно одно осознанное расхождение соглашений — `FirebaseQuestionWindowRemoteDataSource.kt:145-159` документирует вторую, нарочито отдельную таблицу маппинга SDK-кодов (`QuestionWindowFailureKind`: `ACCOUNT_UNAVAILABLE`, `ACCOUNT_CHANGED`, `MALFORMED_RESPONSE`, `INVALID_REQUEST`, `SERVER_FAILURE` — `QuestionWindowModels.kt:92-103`); принято как recorded deviation, но у него есть следствие — находка E2.
- **Spec-to-implementation (Done when 1–5):** 1 — доказан на риге (3.1, `docs/agents/evidence/2026-10-09-hitl-rig-matrix/31-arena-first-pass/`); 2 — каждая нога матрицы имеет записанный прогон, **хвост «one ticket two devices» не исполнялся на двух физических устройствах** (`tickets.toml:128`: «same-ticket-two-PHYSICAL-devices = hitl», оппонент — B-synthetic) — записанное отклонение без строки-владельца; 3 — аудит + тесты (`arena-policy.test.js`, `arena-eligible-universe.test.js`), на HEAD зелёные; 4 — аудит node/test-уровня, живой demo-settle сезона отложен на строки, которых в эпике нет (`tickets.toml:164`) — отклонение без владельца; 5 — доказан (3.8).
- **Дублирование констант (проверено на HEAD):** литерал `9_007_199_254_740_991` (предел безопасного целого JSON) объявлен своим `companion`-ом в **12 production-файлах** — 9 из них в `lesson-runner/data`/`domain`, 2 в `platform/firebase/economy`, 1 в `tournament/data` (`git grep -c 9_007_199_254_740_991`); общего `core`-определения нет. В `platform/firebase/arena` живут два намеренно отдельных соглашения маппинга SDK-кодов (`FirebaseQuestionWindowRemoteDataSource.kt:145-150`, «решение разработки, записано для владельца») — решения владельца в репозитории не найдено.

### 3. Линзы bmad-review — inline, HEAD-код стори 3.2 и 3.9 (один проход вместо трёх независимых)

- **E1 [edge-case, fix-now] Мёртвая кросс-проверка остатка: сравниваются длительность и абсолютная метка времени.** `ArenaOnlineO2Adapter.kt:153`: `require(verdict.remainderMs <= delivery.answerDeadlineMs)`. `answerDeadlineMs` — эпохальная метка (мс): `QuestionWindowModels.kt:57,63` («must not precede the issuance»), сервер ставит `nowMs + allocatedSeconds·1000` (`functions/lesson-question-window.js:175`, повтор — `:219`); `remainderMs` — длительность (`:166`, `max(0, answerDeadlineMs − nowMs)`). При реальных часах неравенство всегда истинно, т.е. «кросс-проверка двух серверных фактов» (комментарий `:151-152`, ретро L7b) не срабатывает никогда; проекцию ограничивает только зажим `:154` (`minOf(remainderMs, allocatedSeconds·1000)`). Тест `remainderLongerThanTheDeliveredDeadlineIsACorruptedDeliveryNotAClock` (`…/domain/ArenaOnlineO2AdapterTest.kt:137-149`) проходит лишь на синтетических не-эпохальных значениях (`remainder = 500_000`, `answerDeadline = ISSUED_AT_MS + 100_000`) — производственная форма в тесте не встречается. Последствие: испорченный вердикт с остатком между собственным дедлайном и полным окном проходит молча — клиент даёт отвечать дольше серверного срока, отказ приходит только на settle. Гвард: `require(verdict.remainderMs <= delivery.answerDeadlineMs - verdict.serverNowMs)` + эпохальные фикстуры.
- **E2 [edge-case, fix-now] Любой отказ `beginWindow`/`fetchNext` читается как «сети нет» и уходит в локальный resume.** `ArenaRunHost.kt:159-163` и `:165-169`: `getOrElse { … fallbackToLocalResume(token) }` стоит на `Result` целиком, а источник возвращает и транспортный отказ (`IOException → SyncFailure(SyncError.NoNetwork)`, `FirebaseQuestionWindowRemoteDataSource.kt:141`), и типизированные (`ACCOUNT_UNAVAILABLE`/`ACCOUNT_CHANGED`/`INVALID_REQUEST`/`MALFORMED_RESPONSE`/`SERVER_FAILURE`, `:137-159`). Явно offline обрабатывается только на `:153-158`. Последствие: отказ «сессия сменилась / запрос невалиден / ответ кривой» маскируется под обрыв связи — игрок продолжает HARD-попытку локально, расхождение вскрывается на settle (денежного эффекта нет: settle — серверный, но время игрока и «строгие доказательства» CAP-8 страдают). Гвард: локальный resume только для `NoNetwork`/таймаута; типизированные отказы → `controller.diverge()` (reload), как уже сделано для расхождений на `:140-145`.
- **V1 [verification-gap, regression-gap] Ветки fallback'а не подтверждены тестом.** В `…/presentation/component/ArenaRunHostTest.kt` единственное упоминание `beginWindow` — определение фейка (`:949`); упоминаний `offline()` и `fallbackToLocalResume` нет (grep 2026-12-19). Теста «отказ begin/fetch → локальный resume» и «типизированный отказ → diverge» не найдено; с E2 вместе — недостающие проверки именно там, где решается судьба попытки.
- **Проверено и чисто:** `windowRequestOrNull` (`:48-67`) — чужой индекс теперь `require`, а не молчаливый `null`; `reconfirmDelivered` (`:172-196`) не перезапускает часы; `requireExpiryConsistent` (`:211-234`) отказывает на уже идущем слоте; `resumeDelivered` зажимает остаток выделенным окном и защищён от переполнения (`:153-155`); `acceptTerms` обоих рановеров (`ArenaRunHost.kt:317-331`, `DefaultLessonRunnerRootComponent.kt:237-252`) — `CancellationException` пробрасывается, флаг сбрасывается только после успешного accept; диалог условий (`LessonRunnerScreen.kt:111-122`) не уходит с экрана.
- **Adversarial — чего не хватает (все пункты ниже имеют источник):** (a) хвост 3.9 «два физических устройства» и демо-засев сезона 3.12 остаются `done`-строками без владельца (`tickets.toml:128, 164`); (b) `waits` на закрытых строках не чистятся (3.7: «fixtures manifest отсутствует», `tickets.toml:98`, при `waits` 3.3 — «DONE 09.10», `:46`); (c) отчёт 3.9 — prepend-лог, чей хвост всё ещё описывает открытый дефект и «следующий шаг» под статусом `done` (`:128`); (d) реестр исчезал из Git между `503e5413` (2026-10-31) и `86980580` (2026-11-03) — Machine-гейт, читающий `tickets.toml`, в эти сутки не нашёл бы файла; (e) в рабочем дереве лежит untracked-вариант `scripts/generate-arena-client-fixtures.js` (25 484 байта), отличный от tracked `functions/generate-arena-client-fixtures.js` (24 601 байт).

### 4. Качество предыдущего ретро (2026-10-22 + Status update 2026-10-28)

- **Машиночитаемость:** frontmatter полный — `epic: 3`, `date`, `verdict` в словаре, `criteria`, `headless: false` (`RETROSPECTIVE.md:1-7`); линия опознаётся по заголовку и пути. Норма.
- **Сourcing:** все L1–L11 и A1–A8 ссылаются на файл:строку или коммит; выборочно перепроверены на HEAD L1, L3, L4, L5, L6, L7b, A1 — все семь держатся (таблица §1). Неверных находок не найдено.
- **Вердикт:** accepted-with-open-items был обоснован и подтверждается: критерии выполнены на канонических путях, находки были в post-done цепочке и риге.
- **Дефект записи follow-through (Q2):** «Status update» называет хэши `73c54cfa` (item 2) и `19f8c255` (item 5) и «re-land of b5454b41»; на HEAD **ни один из трёх не входит в историю**: `73c54cfa` и `19f8c255` — ни в одной ветке (dangling, merge-base с HEAD `1e793122` от 2026-10-26), `b5454b41` в репозитории отсутствует. Содержание пришло другими коммитами, которых запись не называет: item 5 (генератор `functions/generate-arena-client-fixtures.js`) — `c415d09d` (2026-10-26; первый коммит на истории HEAD, трогающий генератор; он же последний, трогающий обе JSON-фикстуры), затем `42f5be89`; item 2 (тест `ArenaRunnerSyncStatusesTest.kt`) — `c305427a` + `42f5be89` (2026-10-26, «fix(arena): retro items 2/5 — land the four blobs the concurrent index churn dropped from earlier commits»). Отдельно от истории: в рабочем дереве VPS лежит нетрекнутая ранняя версия генератора `scripts/generate-arena-client-fixtures.js` (mtime 2026-10-25, 458 строк; трекнутая версия — `functions/…`, 483 строк), её нет ни в одной ветке. Формулировка «all present in `night/e7-commerce` history (verified 2026-10-28)» была верной по содержанию в тот день и неверна по хэшам на HEAD.
- **Чего в прошлом ретро не было и не могло быть:** E1/E2/V1 — код этих guard'ов появился в fix-pack после ретро.

### 5. Process lessons

1. Fix-pack чинит по списку прошлых находок и не пересматривает сам себя: новый guard (E1) и новая ветка (E2) добавлены без теста на производственную форму значения → ревью fix-pack'а должно требовать по тесту на каждую новую ветку отказа.
2. Follow-through записывается хэшами коммитов, не проверяя их принадлежность ветке; после rebase/re-land доказательство «executed» повисает → проверять `git merge-base --is-ancestor <sha> HEAD` на дату записи и называть коммит-лендинг.
3. Реестр инициативы живёт в одном TOML с комментариями-отчётами: `waits` не чистятся, отчёты дописываются в голову, строка `done` не имеет хозяина для хвостов → нужна отдельная колонка/ключ «хвост» с владельцем.
4. Позитив: proof-эпик с 15 evidence-папками и оракулами «ровно один эффект» дал воспроизводимую базу — все находки прошлого ретро нашлись по адресам и починены в одном fix-pack'е.

## Behavior verification

- **Исполнено в этом прогоне:** functions-гейт на HEAD `2ccfedc6`, no-env форма (`env -u FIRESTORE_EMULATOR_HOST -u GCLOUD_PROJECT npm --prefix /repo/functions test` в уже работающем контейнере `schoolquiz-functions-emu`, 2026-12-19 18:29–18:35 UTC) — **143 из 143 suites passed, exit 0** — с одной оговоркой: сюита `submit-mutation-terms.test.js` пропустила себя с громкой причиной (нет `FIRESTORE_EMULATOR_HOST`, строка 5218 лога) и всё равно учтена раннером как PASS (строка 6091), ещё один тест-кейс пропущен (`# skipped 1`, строка 1349); фактически исполнены 142 сюиты; из них арена/попытки/окно/сезон — 22 suite (`arena-service`, `arena-tickets`, `arena-policy`, `arena-season-worker`, `arena-eligible-universe`, `lesson-question-window`, `attempt-*` …) плюс `economy-season.test.js`. Это юнит/контрактные suites без Firestore-эмулятора, на текущем HEAD — не прогон на demo-бэкенде и не повтор на коммите эпика.
- **Не исполнено (сужение записано):** JVM/Android-гейты не гнались (canonical `ciCheck` на этом чекауте заведомо красный без owner-local `apps/android-next/src/debug/google-services.json` — черновик 1.7 эпика candidate-rig; тяжёлые gradle-прогоны на общем хосте не запускались); потоки арены на устройстве не воспроизводились (устройство/эмулятор не подключены). Приняты как записанные: прогон полного прохода 3.1 и матрицы 3.4–3.10 на риге 09–10.10, device-сессии 3.9 20–21.10 (15 evidence-папок); после fix-pack'а матрица на риге повторно не прогонялась (прошлое ретро, Open questions) — на HEAD это по-прежнему открытый хвост.

## Previous-retro follow-through

Селекторы — пункты `RETROSPECTIVE.md` (stories mode: трекера `action_items` у инициативы нет — «нет трекера», а не «нет открытых пунктов»).

| п. | селектор | исполнено? | доказательство | статус, за который говорит доказательство |
|---|---|---|---|---|
| 1 | RETROSPECTIVE.md 2026-10-22, item 1 (settle-replay ACK) | yes | 455f19ee; `OutboxEngine.kt:226`, `SettlementReplayReceipt.kt` | done |
| 2 | item 2 (consent/recovery UI) | yes | c305427a + 42f5be89 (лендинг теста `ArenaRunnerSyncStatusesTest.kt`); `LessonRunnerScreen.kt:111-122`, `ArenaRunnerContent.kt:361-372` | done |
| 3 | item 3 (sync-trace read side) | yes | 6521e5df; `RoomSyncRunTraceStore.kt:138` + `SyncRunTracePersistenceTest` | done |
| 4 | item 4 (demo fixtures) | yes | ba915081; `scripts/package.json:7` и lint-список | done |
| 5 | item 5 (regenerate fixtures) | yes, иным коммитом | c415d09d — первый лендинг генератора на истории HEAD (затем 42f5be89); обе JSON-фикстуры — c415d09d; `functions/generate-arena-client-fixtures.js`, `functions/_firestore-stub.js` — tracked | done |
| 6 | item 6 (wire ONLINE-O2) | yes | 98539e88; `ArenaRunHost.kt:131-192` | done |
| 7 | item 7 (convention alignment) | yes | 919be5a5; `CallableErrors.kt:70` | done |
| 8 | item 8 (owner: registry/spec reconciliation) | **no evidence found** | `tickets.toml` blob `48ce930c` не менялся с `0cba5717` (2026-10-21): строки под fix-chain нет, владелец демо-засева 3.12 не назван, решение по `mvpb` не записано | — |
| 9 | item 9 (process lessons) | запись | — | — |

Итог: 7 из 7 dev-пунктов исполнены (два — коммитами, которых запись не называет), owner-пункт 8 открыт.

## Action items

Предложены, не применены. **dev** — ближайший fix-round; **owner** — решение человека.

1. **[dev, fix-now, remediation] Починить единицы кросс-проверки остатка** — `ArenaOnlineO2Adapter.kt:153`: сравнивать с `delivery.answerDeadlineMs - verdict.serverNowMs`; перевести фикстуры `ArenaOnlineO2AdapterTest.kt` на эпохальные значения, чтобы тест `:137-149` проверял производственную форму (E1).
2. **[dev, fix-now, remediation] Развести транспортный и типизированный отказ в `requestServerResume`** — `ArenaRunHost.kt:153-169`: локальный resume только для `NoNetwork`/таймаута, `QuestionWindowFailureKind.*` → `controller.diverge()`; тест на каждую ветку (E2, V1).
3. **[owner, spec reconciliation] Реестр и спека** — item 8 прошлого ретро: строка под fix-chain `b6912655…0cba5717`; владелец демо-засева сезона (3.12); хвост «два физических устройства» (3.9); решение по варианту `mvpb`.
4. **[owner, process] Трассируемость follow-through** — исправить «Status update 2026-10-28» прошлого ретро: назвать фактические лендинги — item 5: `c415d09d` (затем `42f5be89`), item 2: `c305427a` + `42f5be89`; убрать/пометить dangling-хэши `73c54cfa`, `19f8c255`, `b5454b41`; решить судьбу нетрекнутой копии генератора `scripts/generate-arena-client-fixtures.js` (удалить или закоммитить); на будущее — проверять принадлежность хэша HEAD на дату записи.
5. **[dev, hygiene] Рабочее дерево** — untracked `scripts/generate-arena-client-fixtures.js` (отличается от tracked) удалить или перенести намеренно; `run/device-farm/` — в `.gitignore` или в Git.
6. **[dev, defer] Размер компонентов** — `DefaultLessonRunnerRootComponent.kt` (916) и `ArenaRunHost.kt` (645): при следующем касании вынести terms-consent handling и side-channel окна; контекст — сумма эпика, fix-pack'а и 4.22/4.23.
7. **[owner, process] Реестр** — чистить `waits` на закрытых строках, запретить prepend-логи под `done`, завести ключ «хвост» с владельцем.

## Acceptance verdict

**accepted-with-open-items** — критерии **declared** (спека, «Done when» 1–5); 12/12 стори `done` в авторитетном `tickets.toml`, `pending_stories` пуст — машинный вердикт не принуждается к rejected.

- Done-when 1, 3, 5 — доказаны записанными прогонами и тестами, на HEAD серверные suites зелёные (143/143).
- Done-when 2 — матрица имеет записанные результаты по каждой ноге; хвост «два физических устройства» — записанное отклонение без владельца (item 3).
- Done-when 4 — аудит node/test-уровня; живой demo-settle сезона отложен на строки без владельца (item 3).
- Открытые находки E1, E2, V1 — в HEAD-коде fix-pack'а, не на путях доказанных критериев; именованы, имеют владельцев (items 1–2), не блокирующие. Решение человека может перекрыть этот вердикт.

## Open questions

- **Q1 (owner):** считать ли Done-when 2/4 выполненными при двух хвостах без владельца (3.9 два физических устройства, 3.12 демо-засев сезона), или завести под них стори?
- **Q2 (owner):** исправлять ли «Status update 2026-10-28» в прошлом ретро на месте (item 4) — или оставить как историческую запись с пометкой в этом документе?
- **Q3 (dev):** должен ли `reconfirmDelivered` (`ArenaOnlineO2Adapter.kt:172-196`) сверять серверный `remainderMs` с хранимым `deadlineMs`? Сегодня повторная выдача возвращает чекпоинт без изменений — расхождение серверных и локальных часов не обнаруживается (по контракту §7 его быть не должно; проверка была бы guard'ом от бага сервера).
- **Не разрешено анализами:** повторная прогонка матрицы арены на риге после fix-pack'а; `androidTest` по-прежнему только компилируется в `ciCheck`.
- **Q4 (owner):** судьба флаовора `mvpb` — второй изолированный клиент рига для 3.9 (`apps/android-next/build.gradle.kts:115-118`, отдельный `applicationId` и Room): оставить в основном модуле или вынести в риг-конфигурацию? В трекере строки нет, упоминается только в комментарии 3.9.
