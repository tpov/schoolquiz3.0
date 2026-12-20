---
title: 'Фикс-пак по ретро 2026-12: задачи за решениями владельца (draft — запускать после ответов по дайджесту)'
type: 'bugfix'
created: '2026-12-20'
status: 'draft'
baseline_revision: '51071ce7629dcebc48b738009975abbedfde67d3' # HEAD на момент спеки; код тот же, что в 2ccfedc6, где сверена каждая ссылка «файл:строка»
route: 'full'
route_source: 'pinned'
review: 'thorough'
review_source: 'pinned'
review_loop_iteration: 0
followup_review_recommended: false
context:
  - 'docs/agents/owner-decisions-digest-2026-12-20.md'
  - '_bmad-output/implementation-artifacts/retro-rollup-2026-12-19.md'
warnings: ['oversized', 'multiple-goals']
deferred: []
---

<intent-contract>

## Intent

**Problem:** Перепроверка всех ретро (2026-12-19/20) нашла четырнадцать кодовых дефектов, у которых правильное поведение — выбор владельца: где граница права разработчика, что показывать на экране экзамена, как назвать отсутствие сети, сколько ждать callable. Чинить их вслепую — подменять решение; оставлять в ретро — терять ещё три месяца.

**Approach:** Каждая задача помечена номером решения из дайджеста (`DEC-n`, `docs/agents/owner-decisions-digest-2026-12-20.md`). Владелец отвечает по дайджесту; выбранные подмножества переносятся в `ready-for-dev` (этот файл или отдельные пачки). Задача без записанного решения не выполняется.

## Boundaries & Constraints

**Always:**
- Перед каждой задачей прочитать ответ владельца по её `DEC` в дайджесте (раздел «Решения» внизу файла) и действовать ровно по выбранному варианту.
- Право, деньги и тексты игроку меняются только так, как записано в решении; сомнение в трактовке — остановиться.
- Каждая правка закрепляется тестом на границе решения (уровень 100/101, ровно один SKU, три локали).

**Block If:**
- По `DEC` задачи нет записанного ответа владельца — задачу пропустить, не угадывать; в конце прогона перечислить пропущенные.
- Ответ владельца расходится с вариантами дайджеста — остановиться со статусом `blocked` и процитировать ответ.

**Never:**
- Не объединять задачи разных `DEC` в одну правку: решения независимы.
- Не менять значения, которых решение не называет (цены, TTL, лимиты).
- Не выполнять прод-действия (деплой, консоль) — только код, тесты, записи.

## I/O & Edge-Case Matrix

| # | Задача | Решение | Что меняется | Закрепление |
|---|--------|---------|--------------|-------------|
| D-a | Граница права разработчика | DEC-7 | 12 сравнений `developerLevel` в `functions/index.js` (`:293`, `:371`, `:1051`, `:3536`, `:4534`, `:4894`, `:4962`, `:5032`, `:5093`, `:5179`, `:5193`, `:5241`, `:5301`, `:7532`) + формулировка ADR (`docs/architecture/0005-quest-lifecycle.md:290`) | Тест на 100 и 101 в `functions/profile-qualification-guard.test.js` |
| D-b | Ровно одна золотая строка | DEC-4 | `functions/config/economy-constants.json` (`premiumProducts`) либо текст истории 2.2 | `premiumGoldSaleOffer(readEconomyConstants(null))` — exactly-one тест |
| D-c | Истории 1.4 и 1.5 линии sync | DEC-13 | `ShopMessage.kt:63` (`NoConnection`), `DefaultShopComponent.kt:575`, `:599`, ресурс `no_connection` ×3 локали; предпроверка четырёх действий (`FirebaseEconomyRemoteDataSource.kt:38`) | JVM-тест компонента + тест id ресурса (AC 1.5-a/b/c) |
| D-d | Таймаут callable | DEC-12 | `CallableErrors.kt:25` и KDoc `:19-23` | `CallableTimeoutCoverageTest` |
| D-e | Снятие чужого токена | DEC-15 | `functions/push-notifications.js:228-237`, `functions/index.js:3781-3792` | Тесты лимита и отказа |
| D-f | Обход сезона | DEC-8 | `functions/economy-season.js:290-293` | Тест на документ без реферера |
| D-g | Тексты экранов экзамена | DEC-22 | `ExamRunContent.kt:44-58` (`ExamText`), `:68` (`view.mode.name`) | Строки трёх локалей; тест «ни одного плейсхолдера» |
| D-h | Состояние биллинга на пути Buy | DEC-10 | Экран магазина | Тест компонента |
| D-i | Запрос состояния ключа / 3.7 | DEC-14 | Новый callable или запись отмены | Три исхода + чужой `uid` (AC 3.5) |
| D-j | `JournalReadPolicy.TOLERANT` | DEC-16 | `SyncModule.kt:207` или AC 7.6 | Тест STRICT-прохода |
| D-k | Тест переноса токена | DEC-21 | `DeviceTokenSwitchEmulatorTest.kt:31`, `:41`, `:49-53` или AC 10.5-1 | Прогон на эмуляторе |
| D-l | Пауза подписки | DEC-9 | `functions/purchase-verification.js:327-336` | Тест PAUSED/ON_HOLD |
| D-m | Версионировка `quest.SET_SHELF` | DEC-17 | `MUTATION_VERSION_SOURCES` (`functions/index.js:2208-2211`) и клиент | Тест конфликта |
| D-n | Три прямых callable | DEC-19 | `functions/index.js:4813`, `:4075`, `:4278` | Пин набора экспортов |

</intent-contract>

## Code Map

- `functions/index.js` -- гейты прав (`:292-293` и 12 сравнений), приёмник, прямые callable.
- `functions/premium-shop.js`, `functions/config/economy-constants.json` -- витрина премиума за золото (`:33-41`, `:55-57`).
- `android/feature/economy/presentation/src/main/kotlin/com/tpov/schoolquiz/android/feature/economy/presentation/component/DefaultShopComponent.kt`, `ShopMessage.kt` -- сообщения магазина.
- `android/feature/lesson-runner/presentation/src/main/kotlin/com/tpov/schoolquiz/android/feature/lesson_runner/presentation/exam/ExamRunContent.kt` -- плейсхолдеры экранов экзамена; проводка — `LessonRunnerPresentationModule.kt:127-128`.
- `functions/economy-season.js`, `functions/purchase-verification.js`, `functions/push-notifications.js` -- предметы решений D-e, D-f, D-l.
- `apps/android-next/src/androidTest/java/com/tpov/schoolquiz/apps/android_next/push/DeviceTokenSwitchEmulatorTest.kt`, `firestore.rules:29` -- предмет D-k.
- `docs/agents/owner-decisions-digest-2026-12-20.md` -- решения; таблица «Решения» заполняется владельцем.

## Tasks & Acceptance

**Execution:**
- [ ] D-a … D-n — по одной задаче на строку матрицы; порядок — по номерам решений в дайджесте; перед каждой сверить ответ владельца.
- [ ] После выполнения: перенести сделанные задачи в раздел «Не пункты» дайджеста одной записью с коммитами.

**Acceptance Criteria:**
- Given записанное решение по `DEC-n`, when выполняется задача, then поведение и тест соответствуют выбранному варианту дословно.
- Given отсутствие решения, when прогон завершён, then задача не тронута и названа в отчёте.

## Design Notes

- Пачка остаётся `draft`, пока у задач нет решений: `bmad-build-auto` не переходит к реализации из `draft`. Когда ответы появятся, перенести выбранные задачи в отдельные спеки `ready-for-dev` (по 3–5 задач) — так review не будет мешать несвязанные решения.

## Verification

**Commands:**
- `docker exec schoolquiz-functions-emu sh -c "env -u FIRESTORE_EMULATOR_HOST -u GCLOUD_PROJECT npm --prefix /repo/functions test"` -- expected: зелёный.
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew <затронутые модули> --no-configuration-cache` -- expected: BUILD SUCCESSFUL.

**Manual checks (if no CLI):**
- Раздел «Решения» дайджеста содержит ответ по каждой выполненной `DEC`.
