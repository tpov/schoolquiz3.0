---
epic: 2
date: 2026-12-19
verdict: accepted-with-open-items
criteria: declared
headless: false
track: mvp-candidate
epic_slug: epic-ordinary-delivery
spec_folder: _bmad-output/mvp-candidate/epic-ordinary-delivery
previous_retro: _bmad-output/mvp-candidate/epic-ordinary-delivery/RETROSPECTIVE.md
head: 2ccfedc6
---

# Ретроспектива — epic-ordinary-delivery («Ordinary learning and durable delivery»), mvp-candidate эпик 2, прогон 2026-12-19

Свежий прогон workflow bmad-retrospective по всем завершённым эпикам SchoolQuiz (запрос владельца от 2026-12-19). Предыдущее ретро — `RETROSPECTIVE.md` (2026-10-22, headless, + таблица «Fix pack 2026-10-28») — не переписано и остаётся записью своего дня; здесь его записи сверены с HEAD `2ccfedc6` и добавлены новые находки. Going-in concerns владельца: качество самих ретро, заблокированные стори, follow-through action items.

## Epic summary

- **Режим и критерии:** stories mode. Спека — `epic-ordinary-delivery.md` (6 «Done when», CAP-1/16/18/19, посадка контракта ONLINE-O2). Авторитет статусов — `tickets.toml`: **12/12 стори `done`** (2.1–2.10, 2.12, 2.13), `pending_stories` пуст. Форма папки — `epic-*.md` + `tickets.toml` (тикетинг mvp-candidate), а не `SPEC.md`/`stories.yaml`; evidence-README историй — `docs/agents/evidence/2026-10-06…09-*`, markdown без frontmatter.
- **Диапазон:** `14595c8a..0f464f54` — якорь предыдущего ретро (`RETROSPECTIVE.md:15`), перепроверен: `14595c8a == 0064f01d^`, `0f464f54` — предок HEAD. Конец диапазона **выведен**, а не записан: ни одна запись историй не называет конечный коммит, взят последний коммит на истории HEAD с историей эпика 2 в subject.
- **Объём:** 41 коммит (40 не-merge + merge `57e0d63c`); subject называет историю эпика у 18 коммитов, 2 смежных коммита — продукты сессий эпика без истории в subject (`c9aa372e` — google-services plugin only when config present; `4003a978` — debug App Check provider для demo-бэкенда), 21 — чужие эпики/инсепшены/close-out'ы, кодовых путей эпика 2 не трогают (`diff-scope.md`). 220 путей, +13 401 / −877; код/конфиг/тесты — 84 пути; 42 бинарные ревизии — только `docs/agents/evidence/**`.
- **Per-story диапазков нет:** `baseline_commit` в записях эпика отсутствует; атрибуция — по коммитам, названным в `tickets.toml` и evidence, сверенная с subject'ами (таблица — `RETROSPECTIVE.md:18-38`, подтверждена Stage A этого прогона).
- **Реестр:** порядок файла ≠ порядок сборки — 2.10 (`e7b610b1`) закоммичена раньше зависимости 2.9 (`bde3f864`); 2.6 закрыта раньше 2.9 по явному решению владельца 06.10 (`tickets.toml:113`, `069fe4a8`); 2.10 попала в `tickets.toml` постфактум, 2026-10-28 (`tickets.toml:137-144`, `f90396db`) — на дату прошлого ретро в файле было 11 стори.
- **Что изменилось после прошлого ретро (всё 2026-10-28):** fix-pack `d111fb47` (items 2–4, 6), `e48ac699` (items 1/5/7/8), `6c38a53c` (перенос `functions/lesson-proposals.js`, уехавшего в `d111fb47` без файла — «a clean checkout of HEAD could not load the receiver»), контрольный обзор `6dc356f5`, статусы `f90396db`. Позже пути эпика 2 менялись один раз: `SyncModule.kt` +18 строк под kinds эпика 8 (`2ccfedc6`, 2026-11-04).
- **Inventory:** спека, контракт `online-o2-contract.md` (+draft), `tickets.toml`, evidence-README 12 историй, коммиты историй, прошлое ретро, спека fix-pack `_bmad-output/implementation-artifacts/spec-retro-fixpack-e1-e2-e3-e6-m.md`. Логи сессий в этом прогоне не разыскивались — process lessons опираются только на коммиты и записи трекера.

## Findings

### 1. Прошлые находки на HEAD (сверка кода, а не записи таблицы «Fix pack»)

| F# | Было (2026-10-22) | На HEAD `2ccfedc6` | Источник |
|---|---|---|---|
| F7 | неполные capturedTerms → `invalid-argument` вместо ветки согласия | **частично**: зеркало kinds закреплено (`ActivityKindRegistryTest`), серверная семантика не менялась — за владельцем (Open question 1) | `e48ac699`; `RETROSPECTIVE.md:152` |
| F8 | таблица цен читалась дважды — сверка согласия и обработчик | **fixed**: один read, тот же снимок идёт в обработчик | `functions/index.js:2823`, `:2838`; комментарий `:3101-3102`; `d111fb47` |
| F9 | отказ в блоке версий оставлял ключ RESERVED | **fixed**: version- и terms-блоки под одним release-on-throw, отказ тела — под вторым | `functions/index.js:2829-2832`, `:2839-2845` |
| F10 | окна без владельца | **fixed**: `ownerUid` хранится и проверяется на begin/fetch/ready-ack | `functions/lesson-question-window.js:138-140`; `functions/index.js:2960`, `:3021`, `:3080` |
| F11 | щупало пула до ветки существующего окна | **fixed**: existing-ветка возвращает окно до чтения пула; чтение пула — внутри транзакции | `functions/index.js:2957-2975` |
| F12 | NaN-часы из испорченных захваченных секунд | **fixed с зазором**: строки и нечисла закрываются как WINDOW_EXPIRED; `undefined`-дедлайн и `expiresAtMs` не закрыты — E1–E3 ниже | `functions/lesson-question-window.js:159-161`; `lesson-question-window.test.js:158-169` |
| F13 | отсутствующий `premiumRegenDivisor` — фантомное «изменилось» | **fixed**: отсутствие поля — ошибка формы | `functions/mutation-terms.js:63-73`; `d111fb47` |
| F15 | `READY_ACK` без обработчика в карантин-роутере | **fixed**: `READY_ACK → NoLocalEffect()` | `SyncModule.kt:169-173`; `ReadyAckQuarantineWiringTest.kt` |
| F16 | cross-half fixture не проверялась серверным ридером | **fixed**: литерал `PayableTermsCodec` принят дословно | `functions/mutation-terms.test.js:46` |
| F17 | consent chain без теста графа | **closed with substitution**: пин четырёх связок вместо Koin-резолюции; при лендинге содержал неразрешимые пути и строку 148 символов — исправлено контрольным обзором | `ConsentChainWiringTest.kt`; `e48ac699`; `6dc356f5` |
| F18 | устаревшие SHA-пины арена-фикстур, красный `:platform:firebase` | **закрыто раньше, иным коммитом**: генератор на истории HEAD; хэш в записи dangling (Q2) | `functions/generate-arena-client-fixtures.js` — tracked, первый коммит на истории HEAD — `c415d09d`; в записи назван `19f8c255` — не предок HEAD, нет ни в одной ветке. `:platform:firebase` в этом прогоне не гнался |
| F19/F21 | скип без маркера, без happy-path | **частично**: громкий SKIP есть; happy-path осознанно отклонён — постоянное отклонение | SKIP-строка — `functions-gate-noenv.log:5218` |
| F22 | мёртвые константы в транспорте | **fixed**: остались только `KEY_*` | `FirebaseMutationTransport.kt:101-111`; `e48ac699` |
| F1 | 2.10 сделана, но без тикета; контракт §8/§10.3 разъехался | **наполовину**: стори дописана в `tickets.toml`; сверка контракта не сделана | `tickets.toml:137-144`; `online-o2-contract.md` по содержанию менялся последний раз в `bde3f864` (2026-10-08), дальше только drop/restore `503e5413`/`86980580` |
| F2 | закрытие consent-surface после эпика не записано | **open (owner)**: `tickets.toml` после fix-pack не менялся | `git log f90396db..HEAD -- _bmad-output/mvp-candidate/epic-ordinary-delivery` → только `503e5413`, `86980580` |
| F3 | неверная дата утверждения в README 2.6 | **fixed** записью; README в этом прогоне не перечитывался | `f90396db` |
| F4, F5, F6, F14, F20, F23–F27 | отложены без action items | по замыслу не менялись; F25 виден на HEAD: сложность следующего вопроса объявляет клиент | `functions/index.js:2945` (`isHard` из тела запроса) |

### 2. Aggregate views (сужены: из детерминативных мер снят только размер файлов)

| Файл | `14595c8a` | конец эпика `0f464f54` | HEAD `2ccfedc6` |
|---|---|---|---|
| `functions/index.js` | 6 818 | 7 085 | 8 514 |
| `functions/lesson-question-window.js` | — | 223 | 241 |
| `functions/mutation-terms.js` | — | 205 | 208 |
| `shared/core/outbox/…/OutboxOperations.kt` | н/д | 139 | 241 |
| `apps/android-next/…/di/SyncModule.kt` | н/д | 358 | 364 |
| `platform/firebase/…/network/FirebaseMutationTransport.kt` | н/д | 145 | 155 |

- **God-file растёт, новая логика — в чистых модулях.** `functions/index.js` принял +269/−2 внутри эпика и с тех пор вырос ещё на 1 429 строк (7 085 → 8 514). Ответ эпика — вынести вердикты в чистые модули без Firebase (`lesson-question-window.js`, `mutation-terms.js`), оставив в `index.js` проводку; fix-pack правил и модуль (F12), и проводку (F9–F11).
- **Реестр операций растёт вместе с риском F7.** `OutboxOperations.kt`: 139 → 241 строки после эпика (+102 — kinds последующих эпиков). Зеркало kinds клиент/сервер закреплено пином только для платных операций (`ActivityKindRegistryTest`); для остальных видов в этом прогоне не проверялось.
- **Контракт двух полов живёт как тест-фикстур, а не как общий артефакт:** литерал `PayableTermsCodec` закоммичен в `mutation-terms.test.js:46`, серверный ридер проверяется против него; сгенерированного общего артефакта нет (F23 отложен осознанно).
- **Спека ↔ реализация:** §8/§10.3 контракта не сверены с кодом после 2.9 (F1, вторая половина); стори 2.9 «adopt-online-o2» закрыта записью (заголовок контракта +4 строки, трекер, evidence) — приёмка редакции решением владельца, кода в стори нет.

### 3. Линзы bmad-review — inline, один проход (сужение записано)

Отдельные рецензенты под линзы не получили слотов у провайдера и были остановлены без результата; три линзы (adversarial, edge-case-hunter, verification-gap) выполнены оркестратором в один проход — это **не** три независимых взгляда. Объём: HEAD-код серверной половины эпика — `functions/lesson-question-window.js` (целиком, 241 строка), `functions/index.js:2778-2850` (terms-блок и release-on-throw) и три точки входа окна `:2940-2975`, `:3008-3040`, `:3070-3086`; клиентская половина границы истории 2.6 — `ReadyAckReceiptParser.kt`, `ReadyAckOutboxCodec.kt` (целиком). Стейдженный `diff.patch` (3 987 строк, 45 файлов) от начала до конца не читан; Kotlin-половина историй 2.1–2.4, 2.12 принята по таблице fix-pack и наличию тестов, без перечитывания. Контракт «не меньше 10 находок» adversarial-линзы на этом объёме не достигнут — записано как сужение, а не как «чисто».

| ID | Линза | Где | Условие | Последствие | Правка |
|---|---|---|---|---|---|
| E1 | edge-case | `functions/lesson-question-window.js:160` | защита F12 исключает `undefined` (`issued.answerDeadlineMs !== undefined && …`): выдача без поля `answerDeadlineMs` — не «испорченная», а действующая | `:166` отдаёт `remainderMs = Math.max(0, undefined − nowMs)`, то есть `NaN`; вердикт DELIVERED с нечисловым остатком уходит из callable, а перевыдачи по правилу no-reissue (§5) не будет. Тест `lesson-question-window.test.js:164-168` закрепляет только строку `"soon"` | убрать `!== undefined &&` (тогда `!Number.isFinite(undefined)` закрывает окно) + строка теста с `answerDeadlineMs: undefined` |
| E2 | edge-case | `functions/lesson-question-window.js:161` | в ветке ISSUE защищены `allocatedSeconds`, но не `expiresAtMs`: при нечисловом или отсутствующем `expiresAtMs` сравнение `nowMs >= record.expiresAtMs` всегда ложно | невыданное окно не истекает по времени — «no infinite pause» (§3) держится на одном поле документа. Через `openQuestionWindow` недостижимо (пишет `nowMs + windowSeconds·1000`); только испорченные или ручные данные | добавить `!Number.isFinite(record.expiresAtMs)` в то же дизъюнктное условие |
| E3 | edge-case | `functions/lesson-question-window.js:198-223` ↔ `:156-163` | `readyAckVerdict` не применяет правило F12: документ в `DELIVERED` с нечисловым `answerDeadlineMs` выдача закрывает как WINDOW_EXPIRED, а ready-ack на том же документе возвращает `ok: true` и несёт испорченное значение в квитанции (`:219`) | один документ — два вердикта; клиентский `ReadyAckReceiptParser.kt:80` (`requiredWhole`) отказывает, то есть падает закрыто, но серверная квитанция «ACKED» для закрытого окна — факт | в `readyAckVerdict` требовать `deliveryVerdict(record, nowMs).status === "DELIVERED"`; тест на том же `corruptDeadline` |
| V1 | verification-gap | `functions/index.js:2785-2805`, `:2829-2832` | освобождение ключа после конфликта версии (`aborted`; F9, первая половина) не закреплено ни одной сюитой: строки конфликта нет ни в одном `functions/*.test.js`, `"aborted"` в тестах — только посторонние употребления (`arena-policy.test.js:39,49`, `attempt-handler.test.js:195` — ключ схемы) | закреплены отказы по согласию (`submit-mutation-terms.test.js:141`, `:151`, `:161`, `:171`) и отказ тела (`:93`); возврат ключа после `aborted` может регрессировать молча | одна сюита: seeded `expected_version` позади серверной → `aborted` → в `mutation_keys` ключа нет |
| V2 | verification-gap | раннер `functions/run-tests.js` ← `submit-mutation-terms.test.js` | сюита, пропустившая себя, учитывается как PASS: в no-env-гейте «143 of 143», из них `submit-mutation-terms.test.js SKIP (нет FIRESTORE_EMULATOR_HOST …)` (`functions-gate-noenv.log:5218`, PASS — `:6091`) | «всё зелёное» скрывает неисполненную сюиту приёмника — ту самую, что проверяет проводку F8/F9/F10 этого эпика | раннер пишет отдельную строку `SKIPPED n` и не считает скип успехом |

Проверено и чисто (на указанном объёме): `foreignWindowOwner` (`:138-140`) и его исключение для документов до появления поля закреплено тестом (`lesson-question-window.test.js:178`) — документированное отклонение; identity-проверки `readyAckVerdict` (`:200-209`) согласованы с клиентскими `requireIdentity` (`ReadyAckReceiptParser.kt:87-96`); `sourceId`/`mutationKey` ready-ACK (`ReadyAckOutboxCodec.kt:44-66`) детерминированы и проверяют charset. Не проверялось: серверный обработчик `submitMutation` до `:2778` и после `:2850`, модули экономики, все Kotlin-пути, кроме двух файлов выше.

### 4. Качество предыдущего ретро (2026-10-22 + «Fix pack 2026-10-28»)

- **Q1. Frontmatter без поля `epic`:** только `date/verdict/criteria/headless` (`RETROSPECTIVE.md:1-6`); линия и номер эпика живут в заголовке и пути. Машина, читающая ретро по frontmatter, документ без пути не опознает.
- **Q2. Трассируемость по хэшам:** item 12 таблицы fix-pack закрыт через `19f8c255`; на HEAD этот коммит — не предок и не содержится ни в одной ветке (dangling); фактический лендинг генератора — `c415d09d`. Тот же дефект — в ретро арены («Status update 2026-10-28», `73c54cfa`/`19f8c255`/`b5454b41`): сквозной, не частный.
- **Q3. «Closed» опередил гейты:** таблица fix-pack закрыта 2026-10-28; контрольный обзор того же дня (`6dc356f5`) пишет «functions 137/140» и «the F15/F17 pins still await their first real gradle execution», а строка гейтов `:166` («gradle for the touched modules via sgw, ktlint on touched files») этого не отражает. На HEAD functions-гейт зелёный (этот прогон); исполнение градл-пинов в ретро не записано.
- **Q4. Headless-прогон с записанными допущениями:** пять допущений (`:134-142`), включая выбор эпика среди трёх линий с «эпик 2», — сделано аккуратно.
- **Q5. Находки с источниками выдержали сверку:** проверенные в этом прогоне строки (F8–F13, F15–F18, F22) подтверждены кодом на HEAD; частичные статусы (F1, F7, F19/F21) записаны честно. Зазоры E1–E3 — в коде fix-pack, а не в находках ретро: ретро нашло класс (NaN-часы), fix-pack закрыл не все варианты поля.
- **Q7. Ошибка источника в aggregate-views:** «2.1–2.5 carry zero production diff» (`RETROSPECTIVE.md:45`) неверно — история 2.4 добавила 9 production-файлов (+366 строк: economy domain/data, platform/android-services, SyncModule), и та же F6 цитирует `TermsConsentGate.kt` из этого набора.
- **Q8. F1 без контекста:** отсутствие 2.10 в `tickets.toml` подано как пропуск, хотя тело коммита `1095820d` (07.10) записало это как решение; находка верна по последствиям, но снимает с записи причину.
- **Q6. Сужения прошлого прогона записаны прямо:** три чистые сюиты вместо полного гейта и отсутствие device-прогона (`:87-91`) — читатель отличает «проверено» от «не проверялось».

### 5. Process lessons

- **Стори без тикета невидима для полноты:** 2.10 была сделана и доказана (`e7b610b1`, 2026-10-06), но в `tickets.toml` попала только 2026-10-28 (`f90396db`). Completeness-гейт stories mode читает трекер, а не git: на дату прошлого ретро эпик выглядел 11-сторийным при 12 сделанных.
- **Общий чекаут с чужой работой в полёте ломает лендинг fix-pack:** `d111fb47` унёс require `lesson-proposals.js` без файла — чистый чекаут HEAD не грузил приёмник до `6c38a53c` в тот же день. Урок: после лендинга батча — одна загрузка на чистом чекауте; зелёные гейты рабочего дерева, где файл и так лежит, этого не ловят.
- **Пины лендируются до первого исполнения:** `6dc356f5` прямо пишет, что F15/F17 «await their first real gradle execution». «Закрыто» для теста — «исполнено зелёным хотя бы раз».
- **Зависимая стори закрыта раньше своей зависимости:** 2.6 закрыта раньше 2.9 по решению владельца — решение записано (`tickets.toml:113`, `069fe4a8`), но порядок файла, заявленный как build order (`tickets.toml:3`), при этом вводит в заблуждение.
- **Скип, посчитанный успехом, — системный риск гейтов:** единственная сюита, которая исполняет проводку этого эпика против эмулятора, в no-env-гейте PASS без исполнения (V2).

## Behavior verification

- **Исполнено в этом прогоне:** functions-гейт на HEAD `2ccfedc6`, no-env форма (`env -u FIRESTORE_EMULATOR_HOST -u GCLOUD_PROJECT npm --prefix /repo/functions test` в уже работающем контейнере `schoolquiz-functions-emu`, 2026-12-19 18:29–18:35 UTC) — раннер: **143 of 143 suites passed, exit 0**. Фактически исполнены 142: `submit-mutation-terms.test.js` пропустила себя с громкой причиной (нет эмулятора, `functions-gate-noenv.log:5218`) и учтена как PASS (`:6091`); ещё один тест-кейс пропущен (`# skipped 1`, `:1349`). Сюиты эпика: `lesson-question-window.test.js` OK (13 cases), `lesson-ready-ack-handler.test.js` OK (10 cases), `mutation-terms.test.js` OK, `entity-version.test.js`, `mutation-queue.test.js` — зелёные; `submit-mutation-terms.test.js` — SKIP.
- **Не исполнено (сужение записано):** сюиты против эмулятора Firestore — не гнались (эмулятор `127.0.0.1:18090` на хосте чужой; первый прогон с унаследованным `FIRESTORE_EMULATOR_HOST` завис и был снят, писать тестами в чужой эмулятор не стали); JVM/Android-гейты — не гнались (canonical `ciCheck` на этом чекауте красный без owner-local `apps/android-next/src/debug/google-services.json`; тяжёлые gradle-прогоны на общем хосте не запускались); потоки урока, outbox и перехода на устройстве не воспроизводились. Приняты как записанные: доказательства историй (JVM-тесты 2.1–2.4, 2.12; rig-прогоны 2.7 — `docs/agents/evidence/2026-10-09-*`), в этом прогоне не перепроверялись. Первое реальное исполнение градл-пинов fix-pack (F15 `ReadyAckQuarantineWiringTest`, F17 `ConsentChainWiringTest`) на 2026-10-28 ещё не состоялось (`6dc356f5`); состоялось ли позже — в этом прогоне не установлено.

## Previous-retro follow-through

Селектор — номер item из `RETROSPECTIVE.md:100-114` (2026-10-22); статусы таблицы «Fix pack 2026-10-28» (`:150-164`) сверены с HEAD.

| # | Item (сокр.) | Landed? | Evidence (HEAD) | Argued status |
|---|---|---|---|---|
| 1 | неполные capturedTerms → ветка согласия + пин зеркала kinds | частично | пин есть (`ActivityKindRegistryTest`); семантика сервера не менялась | **partial** — как записано; вторая половина = Open question 1 |
| 2 | один read `configs/economy` в обработчик | yes | `functions/index.js:2823`, `:2838`; `d111fb47` | **done** |
| 3 | hardening окна: ownerUid, pool probe, finite-guards | yes, с зазором | `lesson-question-window.js:138-140`, `:159-161`; `index.js:2957-2975`, `:2960`/`:3021`/`:3080`; зазор — E1–E3 | **done** (остаток — новые items 1–3) |
| 4 | `premiumRegenDivisor === undefined`, release-on-throw | yes | `mutation-terms.js:63-73`; `index.js:2829-2832` | **done** |
| 5 | `READY_ACK → NoLocalEffect` | yes | `SyncModule.kt:169-173` | **done** |
| 6 | cross-half capturedTerms fixture | yes | `mutation-terms.test.js:46` | **done** |
| 7 | Koin-граф consent chain | yes, заменой | `ConsentChainWiringTest.kt`; правка `6dc356f5` | **done (with substitution)** — как записано |
| 8 | мёртвые константы транспорта | yes | `FirebaseMutationTransport.kt:101-111` | **done** |
| 9 | записи: 2.10 в tickets.toml; контракт §8/§10.3 | наполовину | `tickets.toml:137-144` есть; контракт не сверен (`bde3f864` — последнее содержательное изменение) | **open** (вторая половина) |
| 10 | записи: consent-surface closure (`b6912655`, `0cba5717`) | no | `tickets.toml` после `f90396db` не менялся | **open (owner)** |
| 11 | запись: дата утверждения в README 2.6 | yes, записью | `f90396db` | **done** |
| 12 | регенерация арена-фикстур, зелёный `:platform:firebase` | yes, иным коммитом | генератор tracked, лендинг `c415d09d`; хэш в записи `19f8c255` dangling (Q2) | **done**; запись неточна |
| 13 | process: полный functions-гейт; loud skip + happy-path | частично | SKIP печатается (`functions-gate-noenv.log:5218`); happy-path отклонён; SKIP считается PASS (V2) | **partial** — как записано |

Итог: 13 items — **9 done** (2–8, 11, 12), **2 partial** (1, 13), **2 open** (9 — вторая половина, 10 — owner). Ни один item не устарел бесследно: у каждого есть код или запись на HEAD.

## Action items

Предложены, не применены. Stories mode — записи в трекере нет; items живут здесь, пока владелец их не отправит.

| # | Item | Source | Owner | Kind |
|---|---|---|---|---|
| 1 | `functions/lesson-question-window.js:160`: убрать исключение `undefined` у дедлайна выдачи + тест-строка (E1) | E1 | functions (малый батч) | remediation |
| 2 | `functions/lesson-question-window.js:161`: добавить `!Number.isFinite(record.expiresAtMs)` (E2) — тот же батч | E2 | functions | remediation |
| 3 | `readyAckVerdict`: считать выдачу через `deliveryVerdict` (правило F12 для обеих функций) + тест (E3) — тот же батч | E3 | functions | remediation |
| 4 | Сюита на освобождение ключа после `aborted`-конфликта версии в `submitMutation` (V1); гоняется против эмулятора | V1 | functions | verification |
| 5 | Раннер functions: скип — отдельная строка `SKIPPED`, не PASS; «all green» не считается при скипе (V2) | V2 | functions / rig | process |
| 6 | Records: сверка контракта §8/§10.3 циклом приёмки владельца (перенос item 9, вторая половина) | F1 | owner | spec reconciliation |
| 7 | Records: отметить закрытие consent-surface после эпика (`b6912655`, `0cba5717`) в `tickets.toml` или `deferred-work.md` (перенос item 10) | F2 | owner | spec reconciliation |
| 8 | Records: в таблице fix-pack прошлого ретро (item 12) заменить dangling-хэш `19f8c255` на фактический лендинг `c415d09d`; впредь проверять принадлежность хэша истории HEAD на дату записи | Q2 | orchestrator | records |
| 9 | Решение: серверная семантика для неполных capturedTerms (F7 / Open question 1 прошлого ретро) — до добавления нового вида активности на сервере | F7 | owner | decision |

## Acceptance verdict

**accepted-with-open-items** — критерии **declared** (6 «Done when», `epic-ordinary-delivery.md`); 12/12 стори `done` в `tickets.toml`, `pending_stories` пуст — машинный вердикт не принуждается к rejected.

- DW1–DW3, DW6 — опираются на записанные доказательства историй (JVM-тесты 2.1–2.3; rig-прогоны 2.7, 1.3/1.5); в этом прогоне не воспроизводились, серверные сюиты эпика на HEAD зелёные.
- DW4 — серверная половина сверена по коду на HEAD (`functions/index.js:2813-2827`: без согласия — окончательный отказ, изменившиеся условия — отказ с поименованным изменением); refusal-тесты с освобождением ключа (`submit-mutation-terms.test.js:135-171`) в этом прогоне не исполнялись — SKIP.
- DW5 — контракт написан (`online-o2-contract.md`), принят решением владельца 08.10 (`069fe4a8`), доказан переходом на rig (2.7, `0f464f54`); §8/§10.3 с кодом не сверены (item 6).
- Почему не **accepted**: открыты записи (items 6–7), решение по F7 (item 9) и три зазора hardening'а окна в HEAD-коде fix-pack (items 1–3); приёмниковая сюита в no-env-гейте не исполняется (V2).
- Почему не **rejected**: незавершённых стори нет; ни один критерий не опровергнут; E1–E3 достижимы только на испорчённых документах и платного эффекта не дают. Решение человека может перекрыть этот вердикт.

## Open questions

1. **F7 disposition** (перенос Open question 1 прошлого ретро, открыт с 2026-10-22): менять серверную семантику для неполных capturedTerms или держать пин зеркала и дисциплину release-note при добавлении видов активности?
2. **Форма follow-through-записи:** таблица «Fix pack 2026-10-28» дописана в документ от 2026-10-22 — у файла две даты и «HEAD `75193bfa+`» без обновления frontmatter. Считать ли правилом: follow-through — отдельной датированной секцией или документом со своим HEAD?
3. **Open questions 3–4 прошлого ретро** — формулировка EXAM:AD-3 (секунды EASY на экзамене: 0.24 в тексте против 0.36 в коде) и device-level consent (`schoolquiz_economy` preferences, не per-owner): ответа в папке эпика нет (спека и контракт после fix-pack не менялись); за пределами папки в этом прогоне решение не разыскивалось.
4. **Нетрекнутая ранняя копия генератора фикстур** `scripts/generate-arena-client-fixtures.js` (mtime 2026-10-25, 458 строк) лежит в рабочем дереве VPS; трекнутая версия — `functions/generate-arena-client-fixtures.js` (483 строк). Удалить или закоммитить?
