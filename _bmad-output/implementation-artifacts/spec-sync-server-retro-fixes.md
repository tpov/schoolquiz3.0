---
title: 'Фикс-пак по ретро 2026-12: сервер — ключ мутации, приёмник, окна вопросов, раннер functions'
type: 'bugfix'
created: '2026-12-20'
status: 'ready-for-dev'
baseline_revision: '51071ce7629dcebc48b738009975abbedfde67d3' # HEAD на момент спеки; код тот же, что в 2ccfedc6, где сверена каждая ссылка «файл:строка»
route: 'full'
route_source: 'pinned'
review: 'thorough'
review_source: 'pinned'
review_loop_iteration: 0
followup_review_recommended: false
context:
  - '_bmad-output/implementation-artifacts/retro-rollup-2026-12-19.md'
  - '_bmad-output/implementation-artifacts/epic-3-retro-2026-12-19.md'
  - '_bmad-output/implementation-artifacts/epic-8-retro-2026-12-19.md'
  - '_bmad-output/implementation-artifacts/epic-m2-retro-2026-12-19.md'
  - '_bmad-output/mvp-candidate/epic-ordinary-delivery/RETROSPECTIVE-2026-12-19.md'
warnings: ['oversized']
deferred: []
---

<intent-contract>

## Intent

**Problem:** Перепроверка всех ретро проекта (2026-12-19/20) подтвердила чтением кода на HEAD одиннадцать серверных дефектов `functions/`, которые висят с сентября–октября и которых не видит ни один гейт: резерв ключа мутации (60 с) равен таймауту callable по умолчанию и ничем с ним не связан; плановой чистки `mutation_keys` нет (AC 3.5); освобождение ключа после конфликта версии (`aborted`) не закреплено ни одной сюитой; пометки отказов живут копиями в JS и Kotlin без стража; ready-ACK и выдача вопроса дают два вердикта по одному испорченному документу; раннер учитывает пропустившую себя сюиту как PASS; тесты держат литералы вместо чисел модуля.

**Approach:** Небольшие правки серверного кода и тесты на существующих харнессах (`_firestore-stub.js`, настоящий `submitMutation.run`). Числа — из одного объявления, поведение — исполняемыми тестами, а не regex по исходнику. Денежная логика меняется ровно в двух названных местах (нормализация золота возврата и ключ идемпотентности покупки за золото); цены, константы экономики и правила не трогаются.

## Boundaries & Constraints

**Always:**
- Сроки и лимиты читаются из модуля: `functions/mutation-queue.js` и `functions/config/sync-params.json`. Ни одного литерала срока в тестах.
- Поведение приёмника проверяется вызовом настоящего `functions.submitMutation.run({auth, data})` против стаба — образец `functions/lesson-error-report.test.js:13-52` и `functions/economy-handler.test.js:67`.
- Новый запланированный экспорт — по образцу `exports.reconcileExamSittings` (`functions/index.js:1118-1130`); новая callable-опция — именованной константой рядом с соседями (`functions/index.js:274-281`).
- Новый экспорт меняет пин набора: `ACCEPTED_NON_LIFECYCLE_EXPORT_SET_SHA256` (`functions/arena-lifecycle-views-handler.test.js:123`, сверка `:271`) перепиновывается с комментарием-провенансом «ретро 2026-12, чистка mutation_keys».
- Гейт зелёный: `docker exec schoolquiz-functions-emu sh -c "env -u FIRESTORE_EMULATOR_HOST -u GCLOUD_PROJECT npm --prefix /repo/functions test"`; число сюит растёт только новыми файлами.
- Деплой не входит в пачку: изменения сервера выкатывает владелец.

**Block If:**
- Контейнер `schoolquiz-functions-emu` не запущен и не поднимается в read-only режиме на этом дереве — остановиться со статусом `blocked` и записать гейт как NOT_RUN, а не зелёный.
- Задача требует изменить тело обработчика мутации сверх двух названных мест (`offer-auction-settlement.js:164-165`, `index.js:4355-4378`) — остановиться: это предмет отдельного решения.

**Never:**
- Не менять `MUTATION_HANDLERS` (`functions/index.js:2096-2170`), `MUTATION_VERSION_SOURCES` (`:2208-2211`), `functions/config/economy-constants.json`, `firestore.rules`, `firestore.indexes.json`.
- Не перестраивать транзакции приёмника: эффект обработчика и запись завершения остаются двумя транзакциями (`functions/index.js:2836-2853`). Это архитектурное решение вне пачки.
- Не трогать обработку `localRevision` заявки арены (`functions/index.js:6404`, `:7248`, `:7574`) — записанный остаток 8.2, отдельное решение.
- Не добавлять regex-гейт по исходнику там, где поведение исполняемо тестом.

## I/O & Edge-Case Matrix

| # | Сценарий | Вход / состояние | Ожидаемое поведение | Отказ/граница |
|---|----------|------------------|---------------------|---------------|
| F1 | Резерв против таймаута callable | `RESERVATION_TIMEOUT_MS` = 60 000 (`mutation-queue.js:66`); таймаут `submitMutation` не задан — платформенные 60 с | `submitMutation` получает явный `timeoutSeconds`; модуль при загрузке требует `timeoutSeconds * 1000 < RESERVATION_TIMEOUT_MS` | Нарушение неравенства роняет `require` модуля — как инвариант AD-1 на `:52-57` |
| F2 | Плановая чистка ключей | Выполненный ключ с `expiresAtMs` в прошлом, свежий ключ, посторонняя коллекция | Удалён только старый ключ; список затронутых коллекций — ровно `mutation_keys` | Запись без срока (`expiresAtMs <= 0`) предикатом не берётся (`:184-187`) и не удаляется |
| F3 | Конфликт версии освобождает ключ | Засеянная версия сущности впереди `expected_version` мутации | `HttpsError("aborted")` с деталью `version-conflict` и `serverVersion`; в `mutation_keys` ключа нет; повтор с серверной версией исполняется | Тест гоняется на стабе, без эмулятора |
| F4 | Пометки расходятся между JS и Kotlin | Кто-то поменял `"precondition-pending"` в одной половине | JVM-тест, читающий `functions/mutation-queue.js`, красный | Образец чтения чужого источника — `OutboxOperationsRegistryTest.kt:27-29` |
| F5 | Возраст записи очереди меняется в конфиге | `queueRecordMaxAgeMs` 7 → 8 суток | Тест сравнивает `MUTATION_KEY_TTL_MS` с `QUEUE_RECORD_MAX_AGE_MS` из модуля, литерала `14 * 24 …` нет (`mutation-queue.test.js:73`) | — |
| F6 | Тест по исходнику с положительным утверждением | `entity-version.test.js:244-248` (`calls.length >= 3`) | Утверждение отрицательное или заменено поведением | Правило `.claude/rules/testing.md:67` |
| F7a | ready-ACK по испорченному окну | Документ `DELIVERED`, `answerDeadlineMs` — не число | `readyAckVerdict` отчитывает отказ, квитанции `ACKED` нет — тот же вердикт, что у выдачи (`lesson-question-window.js:156-164`) | Сегодня `:204` смотрит только на state |
| F7b | Окно без срока | `expiresAtMs` отсутствует или не число, выдачи не было | `deliveryVerdict` → `WINDOW_EXPIRED` | `undefined` у дедлайна выдачи закрывается так же (`:160`) |
| F8 | Сюита пропустила себя | `submit-mutation-terms.test.js` без хоста эмулятора | Отдельная строка `SKIPPED  <имя>`, итог «N of M suites passed, K skipped» | С флагом `--fail-on-skip` код выхода 1 |
| F9 | Push упал после коммита верификации | `messaging.send` бросает | Документ верификации записан, callable ответил успехом | AC 10.3-6 (`epics-sync.md:2229`) |
| F10 | Возврат ставки по испорченному золоту | `gold` пользователя — не safe integer | Сумма возврата считается от 0, как `storedGold` (`offer-auction.js:66-69`) | Сегодня инлайн даёт другое число (`offer-auction-settlement.js:164-165`) |
| F11 | Повтор звонка о покупке премиума | Тот же `purchaseId` приходит дважды после потерянного ответа | Один лот, одно списание; второй ответ — состояние как есть | Без `purchaseId` — прежнее поведение; кривой `purchaseId` — `invalid-argument` до транзакции |

</intent-contract>

## Code Map

- `functions/mutation-queue.js` -- ключ мутации: `RESERVATION_TIMEOUT_MS` (`:66`), `isExpired` (`:184-187`), инвариант AD-1 при загрузке (`:52-57`), экспорты (`:372-384`). Здесь объявляются таймаут callable и чистая выборка просроченных ключей.
- `functions/index.js` -- приёмник `submitMutation` (`:2709-2855`): гейт (`:2742-2759`), конфликт версии (`:2785-2805`), release-on-throw (`:2829-2832`), вызов обработчика (`:2836-2845`), завершение (`:2846-2853`); `PRECONDITION_PENDING_DETAIL` (`:2094`); `notifyUser` (`:3769-3775`); `applyShopPurchase` (`:4355-4380`); образец расписания (`:1118-1130`).
- `functions/premium-shop.js` -- `purchasePremiumWithGold`: `sourceId` из момента сервера (`:57`), ветка REPLAYED (`:68-72`).
- `functions/lesson-question-window.js` -- `deliveryVerdict` (`:156-178`), `readyAckVerdict` (`:198-223`).
- `functions/offer-auction-settlement.js` -- инлайн-нормализация золота возврата (`:164-165`); `storedGold` уже импортирован (`:33`) и используется (`:257`).
- `functions/run-tests.js` -- раннер: `runSuite` (`:43-59`), итоговая строка (`:81`), код выхода (`:83-86`).
- `functions/push-notifications.js` -- `sendPushToUser` (`:176-207`); тест `functions/push-notifications.test.js:250-273` — сегодня только страж исходника.
- `platform/firebase/src/main/kotlin/com/tpov/schoolquiz/platform/firebase/network/CallableErrors.kt` -- зеркала пометок: `:34`, `:43`, `:54`.
- Тесты: `functions/mutation-queue.test.js` (`:70-78`, `:220-292`), `functions/entity-version.test.js` (`:235-248`), `functions/lesson-question-window.test.js` (`:158-169`), `functions/premium-shop.test.js`, `functions/offer-auction-settlement.test.js`, `functions/arena-lifecycle-views-handler.test.js` (`:123`, `:271`).

## Tasks & Acceptance

**Execution:**
- [ ] `functions/mutation-queue.js` -- F1: объявить `MUTATION_CALLABLE_TIMEOUT_SECONDS = 45` рядом с резервом и при загрузке требовать `MUTATION_CALLABLE_TIMEOUT_SECONDS * 1000 < RESERVATION_TIMEOUT_MS` (по образцу инварианта `:52-57`); экспортировать. F4: перенести сюда `PRECONDITION_PENDING_DETAIL = "precondition-pending"` из `functions/index.js:2094`, экспортировать рядом с `VERSION_CONFLICT_DETAIL`. F2: добавить чистую функцию выбора просроченных ключей по `isExpired` -- чтобы адаптер был тонким.
- [ ] `functions/index.js` -- F1: `MUTATION_CALLABLE_OPTIONS = {...CALLABLE_OPTIONS, timeoutSeconds: MUTATION_CALLABLE_TIMEOUT_SECONDS}` и только для `submitMutation` (`:2709`); остальные callable не менять. F4: убрать локальную константу (`:2094`), брать из модуля. F2: `exports.cleanupMutationKeys` по образцу `:1118-1130` (расписание раз в сутки, `maxInstances: 1`, `retryCount: 0`), удаляет пачками, пишет в журнал число удалённых.
- [ ] `functions/mutation-queue.test.js` -- F1: неравенство резерва и таймаута. F5: убрать литерал `14 * 24 * 60 * 60 * 1000` (`:73`), сравнивать `MUTATION_KEY_TTL_MS` с `QUEUE_RECORD_MAX_AGE_MS`. F2: выборка берёт только просроченные; запись без срока не берётся.
- [ ] Новый `functions/mutation-key-cleanup.test.js` (или расширение соседней сюиты) -- F2: на стабе засеять старый ключ, свежий ключ и постороннюю коллекцию, вызвать `functions.cleanupMutationKeys.run()`, Assert: удалён ровно старый ключ; перечень коллекций, которых коснулась чистка, равен `["mutation_keys"]`.
- [ ] Новый `functions/mutation-conflict-release.test.js` -- F3: настоящим `submitMutation.run` по версионируемой операции из `MUTATION_VERSION_SOURCES` (`functions/index.js:2208-2211`): засеянная версия впереди → `aborted`, деталь `{code: "version-conflict", serverVersion}`; в `mutation_keys` документа нет; повтор с серверной версией исполняется и завершает ключ.
- [ ] `functions/arena-lifecycle-views-handler.test.js` -- перепинать `ACCEPTED_NON_LIFECYCLE_EXPORT_SET_SHA256` (`:123`) после добавления экспорта, с комментарием-провенансом.
- [ ] Новый JVM-тест `platform/firebase/src/test/kotlin/com/tpov/schoolquiz/platform/firebase/network/CallableErrorMarkerSourceTest.kt` -- F4: читает `../../../functions/mutation-queue.js` (образец `shared/core/outbox/src/jvmTest/kotlin/com/tpov/schoolquiz/shared/core/outbox/OutboxOperationsRegistryTest.kt:27-29`) и сверяет три пометки с `CallableErrors.kt:34`, `:43`, `:54` (для `TERMS_CONSENT_DETAIL` источник — `functions/mutation-terms.js`).
- [ ] `functions/entity-version.test.js` -- F6: заменить положительное `calls.length >= 3` (`:244-248`) отрицательным утверждением либо поведенческой проверкой; правило — `.claude/rules/testing.md:67`.
- [ ] `functions/lesson-question-window.js` + `functions/lesson-question-window.test.js` -- F7: в `deliveryVerdict` (`:160-161`) убрать исключение `undefined` у дедлайна выдачи и добавить `!Number.isFinite(record.expiresAtMs)` в условие истечения невыдачи; в `readyAckVerdict` (`:204`) требовать `deliveryVerdict(record, nowMs).status === "DELIVERED"`; тесты на те же испорченные документы для обеих функций. Примечание: E1/E2 ретро mvp-2 ревью фикс-пака 28.10 сочло недостижимыми без порчи хранилища — делать как укрепление в одном заходе с F7a, не как отдельный дефект.
- [ ] `functions/run-tests.js` -- F8: договор о пропуске — сюита, пропустившая себя, завершается кодом выхода 3 (не 0, не 1); раннер читает `result.status === 3` как `SKIPPED`, печатает строку `SKIPPED  <имя>` и итог вида `142 of 143 suites passed, 1 skipped`; флаг `--fail-on-skip` → код выхода 1. Без флага код выхода прежний, но формулировка «N of N passed» при скипе не появляется.
- [ ] `functions/submit-mutation-terms.test.js` -- F8: в ветке пропуска (`:23-24`) завершаться кодом 3 после строки SKIP — иначе раннер не отличит пропуск от успеха (`stdio: inherit`, вывод сюиты раннеру не виден).
- [ ] `functions/push-notifications.test.js` -- F9: поведенческий тест: подмена `admin.messaging()` стабом, чей `send` бросает; вызвать `functions.decideVerification.run`; документ верификации записан, ответ успешен. Страж исходника `testNotifyRunsAfterCommitAndSwallowsFailures` (`:255-273`) остаётся.
- [ ] `functions/offer-auction-settlement.js` + тест -- F10: `:164-165` заменить на `storedGold(...)`; тест на `gold = 1e21` и на отрицательном значении: возврат считается от 0.
- [ ] `functions/index.js` (`applyShopPurchase`, `:4355-4380`) + `functions/premium-shop.js` + `functions/premium-shop.test.js` -- F11: необязательное поле `purchaseId` (UUID, та же проверка формы, что у `mutationId`); при наличии `sourceId = premium_gold_<uid>_<purchaseId>` (`premium-shop.js:57`), при отсутствии — прежний `<now>`; кривое поле — `invalid-argument` до `runEconomyTransaction`. Тесты: тот же `purchaseId` дважды → один лот и один ответ; разные `purchaseId` → два лота; отсутствие поля → прежнее поведение.
- [ ] Evidence: `docs/agents/evidence/2026-12-<day>-sync-server-retro-fixes/README.md` -- что доказано, число сюит до и после, что сознательно NOT_RUN.

**Acceptance Criteria:**
- Given резерв 60 с и `MUTATION_CALLABLE_TIMEOUT_SECONDS = 45`, when модуль загружается, then инвариант выполняется; when кто-то поднимает таймаут до 60, then загрузка модуля падает с именованной ошибкой.
- Given версионируемая мутация с отставшей `expected_version`, when приёмник её обрабатывает, then ответ `aborted` с `serverVersion`, а в `mutation_keys` ничего не осталось — закреплено исполняемым тестом, а не чтением исходника.
- Given ключи старше срока хранения, when отрабатывает `cleanupMutationKeys`, then удаляются только они и только в `mutation_keys`.
- Given сюита без эмулятора, when гоняется no-env гейт, then итог называет число пропущенных и не читается как «все прошли».
- Given испорченный документ окна, when приходят и выдача, и ready-ACK, then оба дают один вердикт и ни один не выдаёт `ACKED`.
- Given один `purchaseId` в двух звонках, when оба доходят до сервера, then премиум выдан один раз.
- Гейт functions зелёный; ни одна существующая сюита не покраснела; пин набора экспортов перепинован с провенансом.

## Design Notes

- **F1, число 45.** Клиентский таймаут callable сегодня 30 с (`CallableErrors.kt:25`), резерв — 60 с. Серверный таймаут обязан быть меньше резерва (иначе легальный обработчик живёт дольше, чем чужая попытка ждёт ключ) и больше клиентского (иначе сервер бросает то, что клиент ещё ждёт). 45 — единственное круглое значение с запасом в обе стороны; оно не продукт, а связка трёх чисел.
- **F2, предикат без расширения.** Оба писателя ключа ставят срок (`mutation-queue.js:145`, `:155`), запись без срока — только порча. Чистка берёт ровно предикат истории 3.3 (`isExpired`), как требует AC 3.5 (`epics-sync.md:832-834`); удаление «застоявшихся резервов» в пачку не входит.
- **F8.** No-env гейт не становится красным от ожидаемого скипа — иначе им нельзя пользоваться; красным его делает флаг там, где эмулятор есть.

## Verification

**Commands:**
- `docker exec schoolquiz-functions-emu sh -c "env -u FIRESTORE_EMULATOR_HOST -u GCLOUD_PROJECT npm --prefix /repo/functions test"` -- expected: все сюиты PASS, одна `SKIPPED` (`submit-mutation-terms.test.js`), код выхода 0; с `--fail-on-skip` код выхода 1.
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew :platform:firebase:testDebugUnitTest --tests '*CallableErrorMarkerSourceTest*' --no-configuration-cache` -- expected: BUILD SUCCESSFUL.
- `cd functions && npm run lint` -- expected: без замечаний.

**Manual checks (if no CLI):**
- Прочитать итоговую строку раннера: при наличии скипа в ней есть слово `skipped` и число.
- Убедиться, что `timeoutSeconds` появился только у `submitMutation`: `git diff` не затрагивает другие `onCall(CALLABLE_OPTIONS, …)`.
