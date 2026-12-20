---
epic: 7
date: 2026-12-19
verdict: accepted-with-open-items
criteria: declared
headless: false
track: mvp-candidate
epic_slug: epic-commerce
spec_folder: _bmad-output/mvp-candidate/epic-commerce
previous_retro: _bmad-output/implementation-artifacts/epic-7-retro-2026-10-25.md
head: 2ccfedc6
---

# Ретроспектива — epic-commerce («Store, premium, boxes, gift claims, purchases»), mvp-candidate эпик 7, прогон 2026-12-19

Свежий прогон workflow bmad-retrospective по всем ретро проекта SchoolQuiz. Прошлое ретро — `_bmad-output/implementation-artifacts/epic-7-retro-2026-10-25.md` (25.10, accepted-with-open-items по «принимаю» владельца поверх четырёх заблокированных историй; 12 пунктов) — не переписано; здесь они сверены с HEAD `2ccfedc6`. Не путать с «эпиком 7» линий sync и монетизации. Эпик закрыт во второй волне прогона.

## Epic summary

- **Режим и критерии:** stories mode; `tickets.toml`: 8 историй — `done` 7.4 (`:73`), 7.5 (`:86`), 7.7 (`:111`), 7.8 (`:122`); **`blocked` 7.1** (`:34`), **7.2** (`:47`), **7.3** (`:60`), **7.6** (`:100`). Критерии — declared (9 AC спеки + критерии историй).
- **Решение человека:** «принимаю» поверх blocked 7.1/7.2/7.3/7.6 от 25.10 записано в ретро (`epic-7-retro-2026-10-25.md:16`, `:100`) — им и держится вердикт.
- **После ретро:** фикс-пак `spec-e7-retro-fixes.md` (25.10, `status: done`; evidence `docs/agents/evidence/2026-10-27-e7-retro-fixes/README.md`).

## Findings

### 1. Пункты ретро 25.10 на HEAD

| № | Пункт | На HEAD `2ccfedc6` | Итог |
|---|---|---|---|
| 1 | полный пин конверта + SHA-пин источника | **fixed:** `functions/economy-handler.test.js:92-100` (`deepEqual` набора ключей `result`); `platform/firebase/src/test/…/economy/BoxServiceSourcePinTest.kt` (SHA-256 `functions/box-service.js`) | done |
| 2 | re-arm премиум-подарка по возвращении сети | **fixed:** `DefaultHomeQuestsComponent.kt:270-292` — `combine(observePending(), observeOnline())` → `rearmPremiumGift()` | done |
| 3 | база местного счёта без `boxCount` | **fixed:** `SyncBoxStreakUseCase.kt:77-84` — совпадение по паре `(streakDays, nextBoxAtMs)` | done |
| 4 | CONFLICTING_REPLAY терминален | **fixed:** `SyncBoxStreakUseCase.kt:104-114`; репозиторий отпускает намерение (`GiftClaimRepositoryImpl.kt:86-94`) | done |
| 5 | перечитывать профиль на DAILY_LIMIT/PREMIUM_REQUIRED; карантин испорченных тел | **fixed:** `GiftClaimRepositoryImpl.kt:111-116` (`ensureCurrentProfile()`); испорченное тело — `REQUEST_INVALID`, намерение отпущено (`:89-94`) | done |
| 6 | форма completion-записей `OPEN_GIFT_BOX` (две формы) | **fixed по записи фикс-пака:** `GiftBoxRemoteDataSource.kt:7` (`openingFromReceipt`, обе формы) — в этом прогоне не перечитано | done — по записи |
| 7 | пин `mvp-isolation` отстал от NSC | **fixed:** `c1f07487`; LAN-домен остался в NSC (`apps/android-next/src/mvp/res/xml/mvp_network_security_config.xml:14`) — пин расширен, адрес не убран | done |
| 8 | пакет возобновления 7.6 (AAB → internal testing → покупка) | **open:** 7.6 `blocked` (`tickets.toml:100`), sandbox-матрица NOT_RUN | open — owner |
| 9 | 7.3: x2-регенерация | **open:** `premiumRegenDivisor: 1` — `functions/config/economy-constants.json:15`, `:27` | open — owner |
| 10 | статусная сверка `tickets.toml` | **частично:** комментарий 7.1 (`:34`) записывает «внешний вход ПОЛУЧЕН» 19.10, статус остаётся `blocked` ради хвоста с проверкой Google; формулировки «принимаю с открытыми хвостами» в 7.2/7.3/7.6 в этом прогоне не сверялись | частично |
| 11 | сверка спеки `spec-epic-7-commerce.md` | **fixed:** `:181` — «No server changes» отозвано с записью причины | done |
| 12 | архивировать сентябрьский трекер | **fixed:** `19393f2f` | done |

### 2. Aggregate views

Не выполнялись в этом прогоне (сужение).

### 3. Линзы bmad-review — inline, один проход (сужение записано)

Объём: строки фиксов (файл:строка в §1), `DefaultHomeQuestsComponent.kt:214-234`, `GiftClaimRepositoryImpl.kt:84-118`, `SyncBoxStreakUseCase.kt:74-114`. Магазин (`NoirShopStore`), Play-путь и биллинг не читались, кроме поиска по именам. Контракт «не меньше 10 находок» adversarial-линзы не достигнут — сужение, не «чисто».

| ID | Линза | Где | Условие | Последствие | Правка |
|---|---|---|---|---|---|
| E1 | verification-gap | `DefaultHomeQuestsComponent.kt:225-231` | входной проход запускается как `scope.launch { syncBoxStreak() }` — результат (`Result<GiftStreakSyncReport>`) не разбирается и никуда не пишется; тип отчёта читается только внутри самого use case | систематически падающий проход входа ненаблюдаем: ни счётчика, ни журнала, ни состояния | разбирать исход: журнал отказа и счётчик (телеметрия) |
| E2 | edge-case (записанный defer) | `GiftClaimRepositoryImpl.kt:94-97`; `:46` | путь submit называет офлайн `OFFLINE`, путь resolve любую ошибку (в том числе отсутствие сети) заворачивает в `TRANSPORT` | намерение живёт в обоих случаях, но телеметрия и слова расходятся | маппить `NoNetwork` → `OFFLINE` и в resolve (запись в `deferred-work.md:561`) |
| E3 | edge-case (из ретро 25.10, вне фикс-пака) | магазин; поиск `billing(Unavailable\|NotAvailable)\|BillingUnavailable\|billingAvailable` по `shared`, `android`, `apps` — 0 | тап Buy при недоступном `BillingClient` не даёт обратной связи — состояния «биллинг недоступен / нет аккаунта» на пути Buy нет | игрок тапает без ответа (дефект записан 19.10, `74d7fbea`) | состояние billing-unavailable/no-account на пути Buy |

Проверено и чисто (на указанном объёме): неудачная попытка премиум-подарка возобновляется по возвращении сети; терминальные отказы отпускают намерение. Не проверялось: всё вне перечисленных строк.

### 4. Качество предыдущего ретро

- **Находки точны:** девять из девяти кодовых пунктов закрыты фикс-паком в названных местах; процессный урок «обе стороны зелёные против противоположных контрактов» закреплён пином конверта.
- **Человеческое решение записано в момент:** «принимаю» и его границы (какие четыре истории и почему) — единственное ретро mvp-линии, где override оформлен явно.
- **Три линзовые находки остались вне пунктов:** silent-buy, no-network-mislabel, entry-pass-blind описаны в Findings, но в Action items не попали — и не исполнялись.
- **Один документ — две линии нумерации:** «эпик 7» здесь и сентябрьский `epic-7-retro-2026-09-02.md`; в frontmatter поля линии нет.

### 5. Process lessons

- **Живое устройство нашло то, что не видели гейты:** плоский-против-конверта прожил весь JVM-гейт. Ответ — один полный пин формы у производителя и SHA-пин источника у читателя.
- **Находка без пункта — находка без судьбы:** три линзовые находки ретро не стали пунктами и не исполнялись месяц.

## Behavior verification

- **В этом прогоне:** `functions`-гейт на HEAD `2ccfedc6` — 143 of 143 suites passed, exit 0 (фактически 142: `submit-mutation-terms.test.js` пропустила себя и учтена как PASS). Сюиты эпика — PASS.
- **Не исполнено (сужение записано):** JVM/Android-гейты, устройство, Play. Приняты как записанные: сессии эпика 19–20.10 на Samsung A14 и Pixel (входной грант, открытие коробки, выживание премиума, регенерация 0→500), не перепроверялись.

## Previous-retro follow-through

Селектор — номер пункта «Action items» (`epic-7-retro-2026-10-25.md:83-96`); stories mode — трекера нет.

| # | Item (сокр.) | Landed? | Evidence (HEAD) | Argued status |
|---|---|---|---|---|
| 1 | пин конверта | **yes** | `economy-handler.test.js:92-100`; `BoxServiceSourcePinTest.kt` | **done** |
| 2 | re-arm подарка | **yes** | `DefaultHomeQuestsComponent.kt:270-292` | **done** |
| 3 | база без `boxCount` | **yes** | `SyncBoxStreakUseCase.kt:77-84` | **done** |
| 4 | CONFLICTING_REPLAY терминален | **yes** | `SyncBoxStreakUseCase.kt:104-114` | **done** |
| 5 | перечитывание профиля; карантин тел | **yes** | `GiftClaimRepositoryImpl.kt:86-94`, `:111-116` | **done** |
| 6 | две формы completion-записи | yes — по записи | `GiftBoxRemoteDataSource.kt:7` (запись фикс-пака) | **done** — по записи |
| 7 | пин `mvp-isolation` | **yes** | `c1f07487` | **done** |
| 8 | 7.6: пакет возобновления | not observable | 7.6 `blocked` | open — owner |
| 9 | 7.3: x2-регенерация | no evidence found | `premiumRegenDivisor: 1` | open — owner |
| 10 | статусная сверка `tickets.toml` | частично | комментарий 7.1 | open — owner |
| 11 | сверка спеки | **yes** | `spec-epic-7-commerce.md:181` | **done** |
| 12 | трекер | **yes** | `19393f2f` | **done** |

Итог: 12 items — **9 landed** (1–7, 11, 12; из них 6 — по записи), **3 open — owner** (8, 9, 10).

## Action items

Новые items (предложены; stories mode — трекера нет).

| # | Item | Source | Owner | Kind |
|---|---|---|---|---|
| 1 | Входной проход серии: разбирать исход `syncBoxStreak()` — журнал отказа и счётчик (E1) | E1 | android-dev | verification |
| 2 | Resolve-путь заявки: `NoNetwork` → `OFFLINE`, как на submit-пути (E2; запись в `deferred-work.md:561`) | E2 | android-dev | remediation |
| 3 | Состояние «биллинг недоступен / нет аккаунта» на пути Buy — обратная связь на тап (E3) | E3 | android-dev | remediation |
| 4 | Решения: x2-регенерация (`premiumRegenDivisor`), 7.6 sandbox-матрица, формулировки «принимаю» в статусах 7.1/7.2/7.3/7.6 | §1 | owner | decision |

## Acceptance verdict

**accepted-with-open-items** — критерии **declared**; `pending_stories` = 7.1, 7.2, 7.3, 7.6 (все `blocked`, внешние hitl/Play-истории). Машинный вердикт — `rejected`; его перекрывает записанное решение владельца от 25.10 («принимаю» поверх этих четырёх историй, `epic-7-retro-2026-10-25.md:16`, `:100`). Все девять кодовых пунктов ретро закрыты фикс-паком; открыты три линзовые находки (E1–E3) и владельческие хвосты.

## Open questions

1. **7.6:** когда sandbox-матрица покупок на Pixel — и входит ли туда проверка silent-buy?
2. **x2-регенерация:** включать версионированной таблицей или записать x1 как поставляемую?
3. **LAN-домен** `192.168.31.218` в mvp NSC — оставлять (пин уже расширен) или убирать?
