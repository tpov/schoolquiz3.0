---
title: 'Фикс-пак по ретро 2026-12: клиент денег — расчёт покупок, входной проход серии, заявка подарка, ключ покупки'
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
  - '_bmad-output/implementation-artifacts/epic-m1-retro-2026-12-19.md'
  - '_bmad-output/mvp-candidate/epic-commerce/RETROSPECTIVE-2026-12-19.md'
  - '_bmad-output/implementation-artifacts/spec-e7-retro-fixes.md'
warnings: ['oversized']
deferred: []
---

<intent-contract>

## Intent

**Problem:** Перепроверка ретро денежных линий (монетизация m1/m2, epic-commerce) подтвердила на HEAD пять клиентских дефектов: расчётчик неоплаченных покупок после сбоя магазина может ждать нового события без ограничения, хотя магазин так и не спросили; перехват расчёта после отмены владельца не исполнен ни одним тестом; входной проход серии запускается без разбора исхода; путь resolve заявки подарка называет отсутствие сети «транспортом»; покупка премиума за золото не имеет клиентского ключа идемпотентности, и повтор после потерянного ответа списывает золото второй раз.

**Approach:** Точечные правки в `shared/feature/economy/{data,domain}`, `android/feature/quest/presentation`, `platform/firebase` с тестами в существующих сюитах. Денежная инварианта из фикс-пака e7 не трогается: намерение держится, пока сервер мог принять решение. Клиентский ключ покупки — дополнение к серверному F11 из `spec-sync-server-retro-fixes.md`; без серверной половины он безвреден (старый сервер поле игнорирует).

## Boundaries & Constraints

**Always:**
- Денежная инварианта (спека e7, Boundaries): отказ разбора ОТВЕТА держит намерение; отказ формы ТЕЛА до вызова — отпускает. Правки M4 её не двигают.
- `CancellationException` всегда пробрасывается — образец `SettlePurchaseUseCase.kt:116-117`.
- Ключ покупки — UUID, один на жест, живёт до доказанного исхода; хранится так же, как хранятся намерения подарка (см. `GiftBoxIntentStore.kt:70-71`), по `uid`.
- Цена, срок и таблица экономики читаются только с сервера; клиент ничего не считает и не кэширует нового.

**Block If:**
- Для удержания ключа покупки требуется новая таблица Room или миграция базы — остановиться со статусом `blocked`: миграция ради одного ключа непропорциональна, нужно решение.
- Поведение `UnsettledPurchaseSettler` после правки меняет число раундов или порядок обработки для свежих (не отказанных) токенов — остановиться: меняется ровно одна ветка, описанная в M1.

**Never:**
- Не менять `retry.maxRounds`, `retry.coolDownMs`, backoff и порядок очереди расчётчика, кроме условия M1.
- Не трогать биллинг-путь и состояние «биллинг недоступен» (silent-Buy) — предмет решения владельца, не этой пачки.
- Не менять константы экономики, `premiumRegenDivisor`, витрину и SKU.
- Не отправлять `purchaseId` для слотов сердец: у них свой путь, в этой пачке его не смотрели.

## I/O & Edge-Case Matrix

| # | Сценарий | Вход / состояние | Ожидаемое поведение | Отказ/граница |
|---|----------|------------------|---------------------|---------------|
| M1 | Магазин недоступен при непустом снимке | `refreshQueue()` вернул `false`; в снимке только отказанные токены или исчерпавшие `maxRounds` | Цикл ждёт ограниченно (`coolDownMs`), затем спрашивает магазин снова | Сегодня — ожидание без тайм-аута (`UnsettledPurchaseSettler.kt:142-152`) |
| M1b | Всё живое, магазин отвечает | Обычный снимок | Поведение прежнее | Регрессионный тест |
| M2 | Владелец расчёта отменён под ждущим | Первый `settleOrAwait` бросил `SettlementInterrupted` | Ждущий доводит покупку до исхода, игрок не видит отказа | `SettlePurchaseUseCase.kt:85-109` |
| M3 | Входной проход серии упал | `syncBoxStreak()` вернул отказ | Отказ назван в журнале и счётчике аналитики; состояние кнопки не меняется | Успех — ни записи, ни счётчика |
| M4 | Resolve заявки без сети | Транспорт бросил исключение отсутствия сети | Причина `OFFLINE`, намерение живёт — как на submit-пути (`GiftClaimRepositoryImpl.kt:46`) | Прочие исключения — `TRANSPORT` как прежде (`:95-103`) |
| M5 | Повтор жеста после потерянного ответа | Первый звонок по `purchaseId` P дошёл до сервера, ответ потерян; игрок нажал снова | Второй звонок уходит с тем же P; сервер отвечает состоянием, списание одно | Доказанный исход (успех или отказ формы) стирает P |
| M5b | Первый звонок не дошёл | Транспорт отказал до сервера | Тот же P уходит повторно в пределах одного вызова; на сервере одна выдача | — |

</intent-contract>

## Code Map

- `shared/feature/economy/data/src/commonMain/kotlin/com/tpov/schoolquiz/shared/feature/economy/data/UnsettledPurchaseSettler.kt` -- цикл расчётчика: `stillWorthWaking` (`:137-141`), условие ограниченного ожидания (`:142`), ожидания (`:146`, `:151`).
- `shared/feature/economy/domain/src/commonMain/kotlin/com/tpov/schoolquiz/shared/feature/economy/domain/use_case/SettlePurchaseUseCase.kt` -- перехват `SettlementInterrupted` (`:89`), `finally` (`:103-110`).
- `android/feature/quest/presentation/src/main/kotlin/com/tpov/schoolquiz/android/feature/quest/presentation/DefaultHomeQuestsComponent.kt` -- запуск входного прохода (`:225-231`).
- `shared/feature/economy/data/src/commonMain/kotlin/com/tpov/schoolquiz/shared/feature/economy/data/GiftClaimRepositoryImpl.kt` -- submit-путь называет офлайн (`:46`); resolve-путь: терминальные отказы (`:89-93`), общий catch (`:95-103`).
- `shared/feature/economy/data/src/commonMain/kotlin/com/tpov/schoolquiz/shared/feature/economy/data/remote/ShopPurchaseRequest.kt` -- запрос покупки: одно поле `itemId`.
- `shared/feature/economy/data/src/commonMain/kotlin/com/tpov/schoolquiz/shared/feature/economy/data/EconomyRepositoryImpl.kt` -- `purchase()` (`:44-61`).
- `platform/firebase/src/main/kotlin/com/tpov/schoolquiz/platform/firebase/economy/FirebaseEconomyRemoteDataSource.kt` -- вызов `applyShopPurchase` (`:22`), имя callable (`:92`).
- Тесты: `shared/feature/economy/data/src/commonTest/kotlin/com/tpov/schoolquiz/shared/feature/economy/data/UnsettledPurchaseSettlerTest.kt`, `GiftClaimRepositoryTest.kt`; `shared/feature/economy/domain/src/commonTest/kotlin/com/tpov/schoolquiz/shared/feature/economy/domain/use_case/SettlePurchaseUseCaseTest.kt`; `android/feature/quest/presentation/src/test/kotlin/com/tpov/schoolquiz/android/feature/quest/presentation/DefaultHomeQuestsComponentTest.kt`.
- `shared/core/analytics/src/commonMain/kotlin/com/tpov/schoolquiz/shared/core/analytics/AnalyticsTracker.kt` -- порт аналитики (`:13-15`); реализация по умолчанию `NoOpAnalyticsTracker` в том же пакете.
- `deferred-work.md:561` -- запись отложенной находки no-network-mislabel (закрывается задачей M4).

## Tasks & Acceptance

**Execution:**
- [ ] `UnsettledPurchaseSettler.kt` -- M1: условие ограниченного ожидания (`:142`) дополнить `|| !refreshed`; комментарий `:107-110` («worth another go») привести в соответствие.
- [ ] `UnsettledPurchaseSettlerTest.kt` -- M1: сбой магазина + снимок из отказанных токенов → цикл ждёт не дольше `coolDownMs` и спрашивает магазин повторно. M1b: regression — живой снимок при недоступном магазине ведёт себя как прежде.
- [ ] `SettlePurchaseUseCaseTest.kt` -- M2: владелец отменяется, пока второй вызов ждёт тот же токен → ждущий получает доказанный исход покупки (не `SettlementInterrupted`, не отказ).
- [ ] `DefaultHomeQuestsComponent.kt` -- M3: разобрать исход `syncBoxStreak()` (`:230`): отказ — одно событие аналитики и запись в журнал; успех — ничего. У компонента сегодня нет ни аналитики, ни журнала (конструктор `:62-80`): добавить `AnalyticsTracker` параметром конструктора по образцу `android/feature/economy/presentation/src/main/kotlin/com/tpov/schoolquiz/android/feature/economy/presentation/component/DefaultShopComponent.kt:52`, с умолчанием `NoOpAnalyticsTracker`, чтобы существующие тесты и места сборки компилировались; событие — новое подтип `AnalyticsEvent` (`shared/core/analytics/src/commonMain/kotlin/com/tpov/schoolquiz/shared/core/analytics/AnalyticsEvent.kt`), если реестр запинован тестом — перепиновать.
- [ ] `DefaultHomeQuestsComponentTest.kt` -- M3: отказ прохода даёт одно событие; успех — ноль.
- [ ] `GiftClaimRepositoryImpl.kt` -- M4: в общем catch resolve-пути (`:95-103`) исключение отсутствия сети (тот же распознаватель, что на submit-пути, `:46`) называть `GiftClaimFailureReason.OFFLINE`; намерение не отпускать.
- [ ] `GiftClaimRepositoryTest.kt` -- M4: resolve без сети → `OFFLINE`, намерение живёт; иная ошибка транспорта → `TRANSPORT` как прежде.
- [ ] `deferred-work.md` -- M4: запись `:561` закрыть со ссылкой на коммит.
- [ ] `ShopPurchaseRequest.kt`, `EconomyRemoteDataSource.kt`, `FirebaseEconomyRemoteDataSource.kt`, `EconomyRepositoryImpl.kt` -- M5: необязательное поле `purchaseId`; для элемента `premium` репозиторий берёт сохранённый незавершённый ключ этого `uid` или чеканит новый UUID, хранит его до доказанного исхода, передаёт в `mapOf(ITEM_ID to …, PURCHASE_ID to …)` (`FirebaseEconomyRemoteDataSource.kt:22`).
- [ ] Тесты репозитория и источника (рядом с существующими в `shared/feature/economy/data/src/commonTest` и `platform/firebase/src/test`) -- M5: два вызова после потерянного ответа несут один `purchaseId`; доказанный успех стирает ключ; отказ формы стирает ключ; transport-отказ — оставляет.
- [ ] Evidence: `docs/agents/evidence/2026-12-<day>-money-client-retro-fixes/README.md` -- прогнанные сюиты; связка с серверной половиной F11 (`spec-sync-server-retro-fixes.md`).

**Acceptance Criteria:**
- Given сбой магазина и снимок без живых токенов, when проходит `coolDownMs`, then расчётчик спрашивает магазин снова, а не ждёт внешнего события.
- Given отмена владельца расчёта под ждущим, when ждущий берёт расчёт, then покупка доводится до исхода — закреплено тестом.
- Given отказ входного прохода серии, when он происходит, then он наблюдаем в журнале и аналитике.
- Given отсутствие сети на resolve-пути заявки, when ошибка маппится, then причина `OFFLINE`, а не `TRANSPORT`.
- Given потерянный ответ на покупку премиума, when игрок повторяет жест, then уходит тот же `purchaseId` и списание одно (при серверной половине F11).
- Сюиты `economy` (domain, data), `quest` (presentation), `platform:firebase` зелёные; ktlint и detekt без новых подавлений.

## Design Notes

- **M1, почему именно так.** Ограниченное ожидание сегодня нужно только когда в снимке есть кому «стоит ещё попытаться», или когда снимок пуст. Ветвь «снимок непуст, но магазин не спросили» выпала: покупка, ставшая непогашенной во время сбоя магазина, подхватывалась только новым излучением очереди. Условие `|| !refreshed` возвращает её в ограниченное ожидание, ничего не меняя для живых токенов.
- **M5, что считает доказанным исходом.** Любой ответ сервера (успех, replay, отказ формы) — доказанный: сервер видел ключ. Transport-отказ и таймаут — недоказанный: ключ сохраняется. Так повтор жеста никогда не превращается во вторую покупку.

## Verification

**Commands:**
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew :shared:feature:economy:domain:test :shared:feature:economy:data:test :android:feature:quest:presentation:test :platform:firebase:testDebugUnitTest --no-configuration-cache` -- expected: BUILD SUCCESSFUL.
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew ktlintCheck detektMetadataCommonMain --no-configuration-cache` -- expected: BUILD SUCCESSFUL.

**Manual checks (if no CLI):**
- Прочитать условие в `UnsettledPurchaseSettler.kt`: ветка `!refreshed` присутствует и прокомментирована.
- Убедиться, что `purchaseId` уходит только для элемента `premium`: grep по `PURCHASE_ID` в источнике данных.
