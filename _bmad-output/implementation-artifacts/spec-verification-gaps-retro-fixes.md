---
title: 'Фикс-пак по ретро 2026-12: verification gaps — детектор связи, ветви SyncError, таймаут callable, строки push, скан SDK'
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
  - '_bmad-output/implementation-artifacts/epic-1-retro-2026-12-19.md'
  - '_bmad-output/implementation-artifacts/epic-10-retro-2026-12-19.md'
  - '_bmad-output/implementation-artifacts/epic-m3-retro-2026-12-19.md'
  - '.claude/rules/testing.md'
warnings: ['oversized']
deferred: []
---

<intent-contract>

## Intent

**Problem:** Перепроверка ретро подтвердила пять дыр проверки, висящих с сентября: детектор связи — самый нагруженный класс предпроверок — не исполнен ни одним тестом (AC 1.2 требует Robolectric-тесты с 03.09); тест «перечисляет все ветви» держит ручной список из шести при семи ветвях; таймаут callable не запинен ни порогом, ни единственностью объявления; тест строк push по чтению кода красный на HEAD (реестр событий расширен, строки лежат в другом модуле); скан «SDK рекламы в дереве только именем ключа» не покрывает `legacy/` и молчит об этом.

**Approach:** Только тесты и одна правка размещения строк. Продакшн-код не меняется, кроме случая, когда тест вскроет настоящий дефект, — тогда остановиться и записать (Block If). Каждый новый тест исполняет утверждение спеки, а не форму исходника.

## Boundaries & Constraints

**Always:**
- Тест читает поведение: для детектора — Robolectric (`ShadowConnectivityManager`), для ветвей — рефлексия запечатанной иерархии, для таймаута — значение константы.
- Строки push живут в одном доме: там, где их читает уведомитель приложения; дублирование между модулями запрещено.
- Сканы по исходнику — только с отрицательными утверждениями (`.claude/rules/testing.md:67`).
- Gradle — через `sgw`, `JAVA_HOME=/opt/jdks/jdk-27`, одна тяжёлая задача за раз.

**Block If:**
- `apps/android-next/src/debug/google-services.json` отсутствует и юнит-гейты `:apps:android-next` не запускаются — задачи G4 проверить статически (какие ключи где лежат), прогон записать как NOT_RUN, статус не закрывать по этому пункту.
- Новый тест детектора или ветвей красный на HEAD по причине продакшн-кода — остановиться со статусом `blocked`, записать найденный дефект в evidence; продакшн-код в этой пачке не правится.

**Never:**
- Не менять значение `CALLABLE_TIMEOUT_SECONDS` (`CallableErrors.kt:25`): 20 или 30 секунд — решение владельца; пиняется только предел.
- Не переносить и не переименовывать события реестра `PushEvents`.
- Не включать `legacy/` в сборку и не удалять её: судьба старого приложения — отдельное решение.
- Не трогать `DeviceTokenSwitchEmulatorTest` — его судьба в спеке решений (REST эмулятора или переписанный критерий).

## I/O & Edge-Case Matrix

| # | Сценарий | Вход / состояние | Ожидаемое поведение | Отказ/граница |
|---|----------|------------------|---------------------|---------------|
| G1a | Портал точки доступа | Активная сеть: `INTERNET` без `VALIDATED` | `isOnline()` = `false` | AC 1.2 (`epics-sync.md:209-211`) |
| G1b | Сервис недоступен | `getSystemService(ConnectivityManager)` вернул `null` | `isOnline()` = `true`, поток излучает `true` | Отдельный тест (`:212`) |
| G1c | Уход одной из двух сетей | Две пригодные сети, `onLost` у одной | Поток остаётся `true`; после потери второй — `false` | Своя таблица сетей (`AndroidNetworkMonitor.kt:39-57`) |
| G1d | Сеть потеряла валидацию | Единственная сеть: `onCapabilitiesChanged` без `VALIDATED` | `false` | — |
| G2 | Добавлена новая ветвь `SyncError` | В иерархии семь классов, в списке шесть (`SyncErrorTest.kt:81-88`) | Тест по иерархии красный, пока ветвь не получит решение о повторе | Ветвей без `disposition` не существует по построению |
| G3 | Таймаут callable | `CALLABLE_TIMEOUT_SECONDS` = 30 | `0 < T < 70`; объявление ровно одно в main-источниках | Значение не меняется |
| G4 | Строки событий push | Реестр `PushEvents.all` — 5 событий; 4 строки `QUEST_PROPOSAL_*` лежат в модуле авторинга | Тест зелёный на HEAD; строки в одном доме | JVM-гейт `:apps:android-next` — при наличии `google-services.json` |
| G5 | Скан SDK и `legacy/` | `legacy/app/build.gradle.kts:74` объявляет `play-services-ads` | Тест утверждает: `legacy` не входит в `settings.gradle.kts`; исключение названо в комментарии и в спеке | Критерий 3.4: «SDK в дереве только именем ключа» верен для собираемых модулей |

</intent-contract>

## Code Map

- `platform/android-services/src/main/kotlin/com/tpov/schoolquiz/platform/android_services/network/AndroidNetworkMonitor.kt` -- класс (`:23-26`), подписка (`:28-63`), `isOnline()` (`:65`), пригодность (`:69-71`).
- `platform/android-services/src/test/kotlin/com/tpov/schoolquiz/platform/android_services/` -- существующие Robolectric-тесты модуля (например `platform/android-services/src/test/kotlin/com/tpov/schoolquiz/platform/android_services/sync/SyncWorkerTest.kt`); зависимость уже объявлена (`platform/android-services/build.gradle.kts:27-29`).
- `shared/core/network/src/commonTest/kotlin/com/tpov/schoolquiz/shared/core/network/SyncErrorTest.kt` -- ручной перечень (`:79-91`); ветви — `shared/core/network/src/commonMain/kotlin/com/tpov/schoolquiz/shared/core/network/SyncError.kt` (`SettlementAlreadyRecorded` — `:64`, `TermsConsentRequired` — `:82`).
- `platform/firebase/src/main/kotlin/com/tpov/schoolquiz/platform/firebase/network/CallableErrors.kt` -- `CALLABLE_TIMEOUT_SECONDS` (`:25`).
- `apps/android-next/src/test/java/com/tpov/schoolquiz/apps/android_next/push/PushStringsResourceTest.kt` -- читает `src/main/res/<locale>/strings.xml` (`:58-62`), регистр событий (`:22-33`).
- `platform/firebase/src/main/kotlin/com/tpov/schoolquiz/platform/firebase/push/PushEvents.kt` -- реестр событий (5; `QUEST_PROPOSAL_RECEIVED/DECIDED` добавлены `7dd3ed61`).
- `android/feature/quest-authoring/presentation/src/main/res/values*/strings.xml:181-186` -- строки `push_quest_authoring_quest_proposal_*`.
- `shared/feature/ads/domain/src/jvmTest/kotlin/com/tpov/schoolquiz/shared/feature/ads/domain/AdsHomePinsTest.kt` -- корни скана (`:40`, `:45-47`).
- `legacy/app/build.gradle.kts:74`, `legacy/app/src/main/AndroidManifest.xml:48`, `settings.gradle.kts` -- необъявленное в сборке старое приложение.

## Tasks & Acceptance

**Execution:**
- [ ] Новый `platform/android-services/src/test/kotlin/com/tpov/schoolquiz/platform/android_services/network/AndroidNetworkMonitorTest.kt` -- G1a–G1d: Robolectric, `ShadowConnectivityManager` для активной сети и возможностей; для G1b — обёртка контекста, чей `getSystemService(ConnectivityManager::class.java)` возвращает `null`.
- [ ] `shared/core/network` -- G2: тест, выводящий перечень из запечатанной иерархии (`SyncError::class.sealedSubclasses` в JVM-тесте модуля), сверяет с множеством ветвей, у которых спрашивается `disposition`; ручной список `SyncErrorTest.kt:81-88` заменить производным. Если для рефлексии нужен переход теста в `jvmTest` — перенести, общая часть (решения о повторе) остаётся в commonTest; `kotlin-reflect` подключить как testImplementation модуля, если его там нет.
- [ ] Новый тест в `platform/firebase/src/test` -- G3: `CALLABLE_TIMEOUT_SECONDS` в интервале `(0, 70)` и объявлен ровно один раз в main-источниках модуля.
- [ ] `PushStringsResourceTest.kt`, `apps/android-next/src/main/res/values*/strings.xml`, `android/feature/quest-authoring/presentation/src/main/res/values*/strings.xml` -- G4: сначала прогнать тест на HEAD и записать результат; если красный — перенести четыре строки событий `QUEST_PROPOSAL_*` в модуль приложения (там же, где остальные строки push), из модуля авторинга удалить, если их никто больше не читает (проверить grep по ключам).
- [ ] `AdsHomePinsTest.kt` -- G5: утверждение «`settings.gradle.kts` не включает `legacy`» и комментарий, называющий исключение; в `spec-m3-1` (или заметке Spec Change Log фикс-пака m3) — одна строка о границе критерия 3.4.
- [ ] Evidence: `docs/agents/evidence/2026-12-<day>-verification-gaps-retro-fixes/README.md` -- прогнанные сюиты, результат `PushStringsResourceTest` на HEAD, что NOT_RUN.

**Acceptance Criteria:**
- Given сеть без валидации, when спрашивается `isOnline()`, then `false` — исполнено тестом.
- Given добавленная ветвь `SyncError` без решения о повторе, when гоняется сюита, then тест красный.
- Given `CALLABLE_TIMEOUT_SECONDS` вне `(0, 70)` или второе объявление, when гоняется сюита, then тест красный.
- Given реестр `PushEvents.all`, when гоняется `PushStringsResourceTest`, then для каждого события есть заголовок и текст в трёх локалях — и тест зелёный на HEAD после правки.
- Затронутые сюиты зелёные; продакшн-код не изменился, кроме перемещения строк.

## Design Notes

- **G4, почему перенос, а не чтение чужого модуля.** Тест читает файлы ресурсов своего модуля; учить его пути чужого модуля — связать тест с чужой раскладкой. Строки push-уведомлений нужны только уведомителю приложения (`AndroidPushNotifier`), значит их дом — модуль приложения.
- **G5.** `legacy/app` не собирается (`settings.gradle.kts` слова `legacy` не содержит), поэтому SDK не попадает в APK; тест обязан это утверждать, а не молчать.

## Verification

**Commands:**
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew :platform:android-services:testDebugUnitTest :shared:core/network:jvmTest :platform:firebase:testDebugUnitTest :shared:feature:ads:domain:jvmTest --no-configuration-cache` -- expected: BUILD SUCCESSFUL.
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew :apps:android-next:testDebugUnitTest --tests '*PushStringsResourceTest*' --no-configuration-cache` -- expected: BUILD SUCCESSFUL (только при наличии `apps/android-next/src/debug/google-services.json`).
- `JAVA_HOME=/opt/jdks/jdk-27 sgw ./gradlew ktlintCheck detektMetadataCommonMain --no-configuration-cache` -- expected: BUILD SUCCESSFUL.

**Manual checks (if no CLI):**
- Grep ключей `push_quest_authoring_quest_proposal_` по дереву: каждое ключевое имя встречается в ресурсах ровно одного модуля.
