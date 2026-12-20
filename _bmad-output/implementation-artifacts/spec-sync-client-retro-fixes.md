---
title: 'Фикс-пак по ретро 2026-12: клиент синхронизации — очередь, ресинк, смена аккаунта, транспорт'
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
  - '_bmad-output/implementation-artifacts/epic-2-retro-2026-12-19.md'
  - '_bmad-output/implementation-artifacts/epic-5-retro-2026-12-19.md'
  - '_bmad-output/implementation-artifacts/epic-6-retro-2026-12-19.md'
  - '_bmad-output/implementation-artifacts/epic-7-retro-2026-12-19.md'
  - 'docs/architecture/0004-sync-contract.md'
warnings: ['oversized']
deferred: []
---

<intent-contract>

## Intent

**Problem:** Перепроверка ретро линии sync (2026-12-19) подтвердила на HEAD восемь дефектов клиентской половины синхронизации, висящих с сентября: отмена прогона очереди выглядит шагом с ошибкой; предельный возраст записи очереди равен недельной каденции, из-за чего запись, созданную сразу после планового прогона, следующий прогон уводит в карантин по возрасту, ни разу не отправив; кнопка «Перечитать всё» не имеет состояния занятости и перечитывает один журнал из тех, чьи курсоры сбрасывает; исход слива очереди перед сменой аккаунта выбрасывается; читатели и уборка owner-данных не разделены воротами; транспорт мутации — без теста; у профильной очереди не записана причина политики.

**Approach:** Точечные правки в `shared/core/{outbox,sync}`, `shared/feature/quest-authoring/data`, `platform/firebase` и проводке `apps/android-next`; каждая закреплена тестом в существующих сюитах. Один параметр контракта меняется скоординированно с сервером (предельный возраст записи 7 → 8 суток, обе половины пинуются `SyncParamsContractTest`). Формы wire-данных, состав операций очереди и правила сервера не меняются.

## Boundaries & Constraints

**Always:**
- Порядок захватов один и всюду: сначала ворота чтения (`SyncGate`), затем замок движка очереди (`engine.withoutPasses`). Обратный порядок — потенциальная взаимная блокировка; ни один путь не держит замок движка, ожидая ворота.
- `SyncGate` один на приложение и реентерабелен (`shared/core/sync/src/commonMain/kotlin/com/tpov/schoolquiz/shared/core/sync/SyncGate.kt:23-29`): вложенный `withPass` идёт насквозь — этим пользуются ресинк и составной читатель.
- Ветка ошибки игроку — только типом AD-15 (`SyncError`), не разбором текста; слова предупреждения — в трёх локалях (`values`, `values-ru`, `values-uk`).
- Числа контракта синхронизации меняются в двух местах сразу: `OutboxLimits.maxAgeMs` (`OutboxPolicy.kt:183`) и `queueRecordMaxAgeMs` (`functions/config/sync-params.json:16`); `SyncParamsContractTest` остаётся зелёным.
- Gradle — через `sgw`, одна тяжёлая задача за раз, `JAVA_HOME=/opt/jdks/jdk-27`.

**Block If:**
- `apps/android-next/src/debug/google-services.json` отсутствует в дереве и `:apps:android-next:testDebugUnitTest` не запускается — правки проводки в `MainActivity.kt` проверить компиляцией (`:apps:android-next:compileDebugKotlin`), юнит-гейт модуля записать как NOT_RUN в evidence, статус не считать `done` по одному этому пункту.
- Для разделения читателей и уборки требуется поменять порядок «замок движка → ворота» или сделать ворота реентерабельными иначе, чем контекстом корутины, — остановиться со статусом `blocked`: это смена инварианта, а не фикс.

**Never:**
- Не менять `mutationId`, состав `OutboxOperations`, форму конверта мутации, политику повторов (`maxAttempts`, backoff).
- Не включать `OutboxSyncable` (слив очереди) в список перечитывания ресинка: ворота не должны держаться во время сетевых отправок очереди.
- Не трогать `JournalReadPolicy` (`SyncModule.kt:207`): снятие `TOLERANT` — решение владельца со сроком.
- Не чинить тремя строками то, что вынесено в спеку решений: `ShopMessage.NoConnection` (критерии 1.4/1.5), таймауты callable, `localRevision` заявки арены.

## I/O & Edge-Case Matrix

| # | Сценарий | Вход / состояние | Ожидаемое поведение | Отказ/граница |
|---|----------|------------------|---------------------|---------------|
| C1 | Отмена во время слива | `engine.drain()` бросает `CancellationException` (смена аккаунта через `collectLatest`, уход экрана) | Исключение пробрасывается; шаг не возвращает `Result.failure`, след прогона не пишется | Прочие исключения — как прежде: `Result.failure` (`OutboxSyncable.kt:39`) |
| C2 | Запись создана сразу после недельного прогона | Каденция `WEEKLY` = 604 800 000 мс (`SyncScheduler.kt:24`); возраст при следующем прогоне ≥ интервала за счёт сдвига WorkManager | Возраст < `maxAgeMs` → запись отправляется; `maxAgeMs` строго больше максимального `intervalMs` | Нарушение ронит JVM-тест; срок хранения ключа на сервере (30 суток) по-прежнему больше |
| C3a | Второе нажатие «Перечитать всё» во время прогона | Первый `run()` держит ворота | Курсоры не сбрасываются повторно, второй проход не запускается; кнопка недоступна, пока `isRunning` | Первый прогон доводится до конца, его исход записывается как раньше |
| C3b | Ресинк при непустой очереди | В очереди ждущие записи | После ресинка записи на месте: число и статусы не изменились | Потерянный пункт сентябрьского ретро № 3 |
| C4 | Ресинк при нескольких журналах | Сброшены все курсоры (`RoomSyncStateRepository.kt:25-28`) | Перечитаны и каталог, и содержимое уроков — в одном проходе под воротами | Читатели берут те же ворота; вложенность реентерабельна |
| C5 | Слив перед сменой аккаунта не удался | `drain` вернул сводку с `retried > 0` или `quarantined > 0`, либо бросил | Предупреждение называет ветвь AD-15: «нет сети» / «отказ» / «неизвестно» | Успех слива и пустая очередь — строк не добавляется |
| C6 | Конверт мутации | `expectedVersion` есть / нет; `capturedTermsJson` есть / нет | Ключ `expectedVersion` присутствует ровно при наличии версии; остальные ключи постоянны | Имена совпадают с серверным `validateMutation` (`functions/index.js:2713-2719`) |
| C7 | Чтение и уборка сталкиваются | Плановый проход `QuestPrivateSync` в полёте, приходит `switchAndForget` | Уборка ждёт окончания чтения; после неё строк прежнего владельца нет | Взаимной блокировки нет: порядок захватов «ворота → замок» |
| C8 | Профильный ручной прогон | Комментарий у `REPLACE` (`WorkManagerSyncScheduler.kt:35`) | Причина политики продублирована, как у контентной (`:24-26`) | Код не меняется |

</intent-contract>

## Code Map

- `shared/core/sync/src/commonMain/kotlin/com/tpov/schoolquiz/shared/core/sync/OutboxSyncable.kt` -- шаг слива очереди: `runCatching` (`:23`), возврат ветви (`:39-45`).
- `shared/core/outbox/src/commonMain/kotlin/com/tpov/schoolquiz/shared/core/outbox/OutboxPolicy.kt` -- `isExpired` (`:95-98`), `OutboxLimits` (`:179-191`).
- `shared/core/sync/src/commonMain/kotlin/com/tpov/schoolquiz/shared/core/sync/SyncScheduler.kt` -- `SyncFrequency.WEEKLY` (`:24`).
- `functions/config/sync-params.json` -- `queueRecordMaxAgeMs` (`:16`), `mutationKeyTtlMs` (`:17`); комментарий файла называет `SyncParamsContractTest`.
- `shared/core/sync/src/commonMain/kotlin/com/tpov/schoolquiz/shared/core/sync/ForceResync.kt` -- `run()` (`:43-49`): сброс курсоров и чтение под воротами.
- `apps/android-next/src/main/java/com/tpov/schoolquiz/apps/android_next/MainActivity.kt` -- `onForceResync` (`:89-95`): запуск в `appScope`, результат отброшен.
- `apps/android-next/src/main/java/com/tpov/schoolquiz/apps/android_next/di/SyncModule.kt` -- ворота (`:200`), `ForceResync` (`:208-216`), `QuestPrivateSync` без ворот (`:301-309`), плановый список синхронизируемых (`:340-360`).
- `android/feature/local/settings/presentation/src/main/kotlin/com/tpov/schoolquiz/android/feature/local/settings/presentation/ui/NoirSettingsScreen.kt`, `android/feature/app-shell/presentation/src/main/kotlin/com/tpov/schoolquiz/android/feature/app_shell/presentation/ui/AppShellScreen.kt` -- кнопка «Перечитать всё» и передача колбэка.
- `shared/core/outbox/src/commonMain/kotlin/com/tpov/schoolquiz/shared/core/outbox/AccountSwitchGuard.kt` -- слив (`:47`), `withoutPasses` (`:71`, `:84`), `SwitchReadiness` (`:210`).
- `shared/feature/internet/profile/domain/src/commonMain/kotlin/com/tpov/schoolquiz/shared/feature/internet/profile/domain/model/GoogleLink.kt` -- `AccountSwitchLoss` (`:67-78`).
- `platform/firebase/src/main/kotlin/com/tpov/schoolquiz/platform/firebase/auth/AccountSwitch.kt` -- маппинг `toLoss()` (`:119-128`).
- `android/feature/internet/profile/presentation/src/main/kotlin/com/tpov/schoolquiz/android/feature/internet/profile/presentation/uistate/AccountSwitchWarning.kt` -- `toWarning()` (`:47-59`); строки — `android/feature/internet/profile/presentation/src/main/res/values-ru/strings.xml:75-110` и соседние локали; рендер — `android/feature/internet/profile/presentation/src/main/kotlin/com/tpov/schoolquiz/android/feature/internet/profile/presentation/component/DefaultProfileComponent.kt:232`.
- `shared/feature/quest-authoring/data/src/commonMain/kotlin/com/tpov/schoolquiz/shared/feature/quest_authoring/data/sync/QuestPrivateSync.kt` -- читатель приватных квестов без ворот.
- `platform/firebase/src/main/kotlin/com/tpov/schoolquiz/platform/firebase/network/FirebaseMutationTransport.kt` -- `mutationEnvelope` (`:96-112`).
- `platform/android-services/src/main/kotlin/com/tpov/schoolquiz/platform/android_services/sync/WorkManagerSyncScheduler.kt` -- очереди (`:24-35`).
- Тесты: `shared/core/sync/src/commonTest/kotlin/com/tpov/schoolquiz/shared/core/sync/OutboxSyncableTest.kt`, `ForceResyncTest.kt` (шесть случаев: `:35`, `:49`, `:71`, `:101`, `:121`, `:139`), `shared/core/outbox/src/commonTest/kotlin/com/tpov/schoolquiz/shared/core/outbox/AccountSwitchGuardTest.kt` (`:131`), `shared/core/outbox/src/jvmTest/kotlin/com/tpov/schoolquiz/shared/core/outbox/SyncParamsContractTest.kt`, `shared/feature/quest-authoring/data/src/commonTest/kotlin/com/tpov/schoolquiz/shared/feature/quest_authoring/data/sync/QuestPrivateSyncTest.kt`.

## Tasks & Acceptance

**Execution:**
- [ ] `OutboxSyncable.kt` -- C1: заменить `runCatching` (`:23`) на try/catch с `catch (e: CancellationException) { throw e }` перед общим catch — как в `SettlePurchaseUseCase.kt:116-117`. Тест в `OutboxSyncableTest.kt`: отмена прогона не возвращает `Result.failure` и не пишет ветвь.
- [ ] `OutboxPolicy.kt` + `functions/config/sync-params.json` -- C2: `maxAgeMs` = 8 суток (`691200000L`), `queueRecordMaxAgeMs` = то же число; комментарий у обеих констант называет причину (возраст строго больше самой редкой каденции). Новый JVM-тест в `shared/core/sync` (`OutboxAgeVsCadenceTest.kt`): `OutboxLimits().maxAgeMs > SyncFrequency.entries.filter { it.intervalMs != null }.maxOf { it.intervalMs }`. Других вхождений старого числа в дереве нет (grep `604800000` и `7L * 24` даёт только три объявления: конфиг, `OutboxLimits`, `WEEKLY`).
- [ ] `ForceResync.kt` -- C3a: состояние занятости (`isRunning: StateFlow<Boolean>`); повторный `run()` во время прогона не сбрасывает курсоры, не запускает проход и не пишет след, возвращая отказ с именованной причиной.
- [ ] `MainActivity.kt`, `NoirSettingsScreen.kt`, `AppShellScreen.kt` -- C3a: передать состояние занятости до кнопки; кнопка недоступна во время прогона.
- [ ] `ForceResyncTest.kt` -- C3a: два одновременных `run()` — один сброс, один проход, один след. C3b: при непустой очереди (фейк движка с ждущими записями) записи не изменяются.
- [ ] `SyncModule.kt` -- C4: `readSide` ресинка (`:211`) — составной читатель из `CatalogSyncListOrchestrator` и `LessonContentSyncOrchestrator` (оба уже берут `get<SyncGate>()`, `:280`, `:295`); без `OutboxSyncable` и профилей. Тест: после ресинка вызваны оба читателя в одном проходе.
- [ ] `AccountSwitchGuard.kt` -- C5: разобрать исход `engine.drain(uid)` (`:47`): сводку с `retried`/`quarantined > 0` и брошенное исключение переводить в ветвь AD-15 и нести в новом поле `SwitchReadiness.drainFailure` (`:210`); при успехе слива поле пустое.
- [ ] `GoogleLink.kt`, `AccountSwitch.kt`, `AccountSwitchWarning.kt`, строки трёх локалей, `DefaultProfileComponent.kt` -- C5: донести ветвь до предупреждения: три строки (нет сети / отказ / неизвестно) по образцу `profile_switch_warning_unsent_unknown` (`android/feature/internet/profile/presentation/src/main/res/values-ru/strings.xml:107`); модель предупреждения получает поле, `toWarning()` заполняет.
- [ ] `AccountSwitchGuardTest.kt` -- C5: исход слива доезжает до модели в трёх ветвях; прежняя проверка числа (`:131`) остаётся.
- [ ] `platform/firebase/src/test/kotlin/com/tpov/schoolquiz/platform/firebase/network/FirebaseMutationTransportTest.kt` (новый) -- C6: `mutationEnvelope` с версией и без, с согласием и без; ключи ровно `mutationId`, `operation`, `payload`, [`expectedVersion`], [`capturedTerms`].
- [ ] `QuestPrivateSync.kt`, `SyncModule.kt`, `AccountSwitchGuard.kt` -- C7: `QuestPrivateSync.sync()` — под `gate.withPass`; параметр `gate` с умолчанием без блокировки, чтобы существующие тесты компилировались. `AccountSwitchGuard` получает абстракцию ворот чтения, объявленную в `shared/core/outbox` (модуль не видит `shared/core/sync`), с умолчанием «без ворот»; оба `withoutPasses` (`:71`, `:84`) оборачиваются в неё снаружи. Проводка в `SyncModule.kt` (`:246`, сборка `AccountSwitchGuard`) передаёт адаптер над общим `SyncGate` (`:200`).
- [ ] Перед правкой C7 проверить все вызовы `switchAndForget` и `forgetAfterSwitch`: они инициируются пользователем вне прохода синхронизации. Вызов изнутри `gate.withPass` (в чужом `scope`, без метки реентерабельности) взаимно заблокировал бы ворота — найден, остановиться со статусом `blocked`.
- [ ] `QuestPrivateSyncTest.kt` -- C7: чтение в полёте удерживает ворота; `forget` того же владельца не начинается, пока чтение не закончилось; после `forget` строк прежнего владельца нет.
- [ ] `WorkManagerSyncScheduler.kt` -- C8: продублировать комментарий-причину у `ExistingWorkPolicy.REPLACE` (`:35`): профильный прогон квитанций не несёт, поэтому заменяет летящий.
- [ ] Evidence: `docs/agents/evidence/2026-12-<day>-sync-client-retro-fixes/README.md` -- прогнанные сюиты, что NOT_RUN (`:apps:android-next` без `google-services.json`), смена `maxAgeMs` с обоснованием.

**Acceptance Criteria:**
- Given отмена корутины во время `drain`, when шаг синхронизации завершается, then исключение проброшено, а не превращено в ветвь ошибки.
- Given каденция `WEEKLY`, when запись создана сразу после планового прогона, then к следующему прогону она не достигла предельного возраста.
- Given идущий ресинк, when игрок нажимает кнопку второй раз, then ничего не сбрасывается и не запускается, кнопка недоступна.
- Given сброшенные курсоры нескольких журналов, when ресинк завершён, then каждый журнал перечитан с нуля в этом же прогоне.
- Given неуспешный слив перед сменой аккаунта, when показано предупреждение, then игрок видит, что именно не отправилось.
- Given чтение приватных данных в полёте, when выполняется уборка прежнего владельца, then уборка ждёт чтения — и наоборот не ждёт вечно.
- Затронутые сюиты зелёные; `SyncParamsContractTest` зелёный; ktlint и detekt без новых подавлений.

## Design Notes

- **C2, почему 8.** `isExpired` берёт `>=` (`OutboxPolicy.kt:98`), а WorkManager запускает периодическую работу с опозданием: при равенстве 7 = 7 возраст записи к следующему прогону уже не меньше предела. Сутки запаса — минимальное целое значение, которое строго больше интервала; срок хранения ключа на сервере (30 суток) остаётся много больше.
- **C7, почему абстракция.** `shared/core/outbox` — нижний слой; `SyncGate` живёт в `shared/core/sync`, который зависит от outbox. Импорт наверх запретен, поэтому outbox объявляет минимальный интерфейс «пропустить через ворота чтения», а `SyncModule` связывает его с общим `SyncGate`.

## Verification

**Commands:**
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew :shared:core:outbox:jvmTest :shared:core:sync:jvmTest :platform:firebase:testDebugUnitTest :shared:feature:quest-authoring:data:jvmTest :android:feature:internet:profile:presentation:testDebugUnitTest --no-configuration-cache` -- expected: BUILD SUCCESSFUL (для KMP-модулей — их задача `jvmTest`; для Android — `testDebugUnitTest`).
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew :apps:android-next:compileDebugKotlin --no-configuration-cache` -- expected: BUILD SUCCESSFUL (проводка занятости компилируется).
- `docker exec schoolquiz-functions-emu sh -c "env -u FIRESTORE_EMULATOR_HOST -u GCLOUD_PROJECT npm --prefix /repo/functions test"` -- expected: зелёный; сюита `mutation-queue.test.js` следует числу из `sync-params.json`.
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew ktlintCheck detektMetadataCommonMain --no-configuration-cache` -- expected: BUILD SUCCESSFUL.

**Manual checks (if no CLI):**
- На устройстве или эмуляторе: два быстрых нажатия «Перечитать всё» — один проход в следе `RESYNC`, кнопка занята на время прогона.
- Смена аккаунта в авиарежиме при ждущей записи — в предупреждении названа ветвь «нет сети».
