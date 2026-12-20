---
epic: 3
date: 2026-12-19
verdict: accepted-with-open-items
criteria: declared
headless: false
track: monetisation
sprint_status_file: _bmad-output/implementation-artifacts/sprint-status-monetisation.yaml
previous_retro: _bmad-output/implementation-artifacts/epic-m3-retro-2026-10-26.md
head: 2ccfedc6
---

# Ретроспектива — эпик 3 линии монетизации (реклама: подтверждение награды, коробки, врата), прогон 2026-12-19

Свежий прогон workflow bmad-retrospective по всем завершённым эпикам SchoolQuiz (запрос владельца от 2026-12-19). Прошлое ретро — `epic-m3-retro-2026-10-26.md` (headless) — не переписано; здесь его 6 action items сверены с HEAD `2ccfedc6` и трекером. Не путать с «эпиком 3» линий sync и mvp-candidate. Stage A (доказательства) выполнен агентом полностью; вошедшие сюда утверждения перепроверены оркестратором на HEAD.

## Epic summary

- **Режим и критерии:** sprint mode; **4/4 стори `done`** (3.1 сеть подтверждает награду — SSV, ECDSA P-256; 3.2 пять реклам — одна коробка; 3.3 купленная и заработанная коробки — один дроп; 3.4 реклама не входит в урок), `epic-3: done`, `epic-3-retrospective: done`, detect-epic: `pending_stories: []`. Критерии — declared (AC четырёх спек с frozen-интентами и triage-логами).
- **Диапазон:** `814d72c3..7de873f2` — baseline спеки 3.1 → последний коммит эпика; **5 коммитов, 0 мержей** (11–12.10): `b7b908a0`, `ff5601a5`, `22f5077c`, `44289bed`, `7de873f2` (ревизия 3.2 — один магазинный слот, решение владельца 12.10). По историям: 3.1 `814d72c3..b7b908a0`, 3.2 `b7b908a0..ff5601a5`, 3.3 `ff5601a5..22f5077c`, 3.4 `22f5077c..44289bed`. Объём по git_evidence: 35 файлов, +2 789/−41 (код и тесты — 29 файлов, +1 728/−13); прошлое ретро оценивало его в «~1 330 / ~40». Основное — `ad-reward-verification.js` (+255), `ad-reward-progress.js` (+231), их тесты, `index.js` (+68).
- **После прошлого ретро пути эпика менял один коммит:** `05ae0873` (2026-10-28, m-pack монетизации): `purchase-settlement.js` (+7/−1) и его тест (+12). Спеки эпика в тот же день пополнил `f90396db` (записи Spec Change Log).
- **Владельческие действия не исполнены:** аккаунт рекламной сети закрыт с 01.09 (трекер, строки 159–163) — рекламная половина эпика в проде не живёт.

## Findings

### 1. Находки прошлого ретро на HEAD

| Было (10-26) | На HEAD `2ccfedc6` | Источник |
|---|---|---|
| AI-2 (m3-2): единый стиль громкого отказа на испорченный `boxCount` — кодированный `INVALID_ARGUMENT` против голого `Error` | **fixed:** `storedBoxCount` бросает `Error` с `code = "INVALID_ARGUMENT"` и текстом «stored boxCount is corrupt; repair required» | `functions/purchase-settlement.js:388-396`; `05ae0873` |
| AI-1 (m3-1): инвариант «одного магазинного слота» (оба часа равны после PREMIUM_DAILY и ad-выдачи) | **done** по трекеру: часы вынесены в `gift-boxes.js` (`BONUS_CLOCK_FIELD`, `AD_BOX_CLOCK_FIELD`); ad-выдача пишет `[AD_BOX_CLOCK_FIELD] = plan.nextAdBoxAtMs` | `functions/gift-boxes.js:38,45`; `functions/ad-reward-progress.js:139` |
| AI-3: владельческие действия (консоль AdMob, SSV URL, SKU коробки, живой SDK) | **open:** `functions/config/economy-constants.json:41` — `"boxPacks": {}` (покупная коробка 3.3 без SKU не работает); потребителей `shared:feature:ads:domain` нет — врата пассивны; клиентской половины AC 3.1 нет (поиск `RewardedAd` / `onUserEarnedReward` — только `AnalyticsEvent.kt:129`); деплой endpoint'а подтверждён только агрегатным субъектом `77042284` | item m3-3; Stage A §6.1, §6.5 |
| AI-4: сверить замороженные тексты спек (`planAdRewardBox` без `boxCount`; потолок query) | **done:** записи Spec Change Log — `spec-m3-1-network-confirms-the-reward.md:278` (потолок query 8192), `spec-m3-2-five-views-one-box.md:224` (`planAdRewardBox` без `boxCount`), обе — `f90396db` (28.10); замороженный текст не правился — так и задумано | item m3-4 |
| — | проектный override `_bmad/custom/bmad-build-auto.toml` | коммит истории 3.1 (`b7b908a0`) внёс `route = "full"`, `review = "thorough"` — «applies to every unattended build on this project»; на HEAD действует (`:4`, `:7-8`) | Stage A §6.1 |
| — | инвариант «один магазинный слот» | написан дважды без общего хелпера (`functions/ad-reward-progress.js:139`, `:142`; `functions/box-service.js:150`, `:153`); обе ноги запины тестами | Stage A §6.2 |
| AI-5: пишет ли рекламная коробка игроку квитанцию | **open:** решение владельца; код не менялся | item m3-5 |
| A3: судьба пина `EXPORT_SET` при росте `index.js` | посылка изменилась: `index.js` с 2026-10-26 уменьшился (9 193 → 8 514) | §2 m1/m4 |

### 2. Aggregate views (Stage A; сужения — в тексте)

- Код эпика — в двух модулях по ~250 строк (`ad-reward-verification.js`, `ad-reward-progress.js`) и хелпере `gift-boxes.js`; проводка — `index.js` (+68).
- `index.js` на HEAD — 8 514 строк (9 193 на дату прошлого ретро): вопрос «пин `EXPORT_SET` при росте» (`epic-m3-retro-2026-10-26.md:179-180`) потерял остроту, но не закрыт.
- God-класса эпик не вырастил: вклад в `functions/index.js` — +68 строк тонкой обвязки (`:72-73`, endpoint `:4869`, вызов `:4872`); `purchase-verification.js` (940 строк, 39 функций) — общий модуль эпиков 1–3, эпик добавил +56/−4.
- Правила: закрытые коллекции `ad_reward_confirmations`, `ad_reward_callbacks` (`firestore.rules:121`, `:129` — `allow read, write: if false`), закреплены тестом по исходнику, не прогоном эмулятора.
- Новый модуль `shared:feature:ads:domain` — 4 исходника commonMain и 2 теста, без межмодульных импортов и **без потребителей на HEAD**: единственное внешнее упоминание — `settings.gradle.kts`.

### 3. Линзы bmad-review — inline, один проход (сужение записано)

Три линзы выполнены оркестратором за один проход. Объём: `functions/purchase-settlement.js:381-402` (`storedBoxCount`), строки ad-выдачи `functions/ad-reward-progress.js:132-141`. `ad-reward-verification.js`, `box-service.js`, `gift-boxes.js`, Kotlin-половина в этом прогоне не читались; по Stage A — скан `AdsHomePinsTest.kt` и `legacy/app`. Контракт «не меньше 10 находок» adversarial-линзы не достигнут — сужение, не «чисто».

| ID | Линза | Где | Условие | Последствие | Правка |
|---|---|---|---|---|---|
| V1 | verification-gap | `functions/purchase-settlement.js:391` | отказ «stored boxCount is corrupt; repair required» называет ремонт, но пути ремонта нет: операторской поверхности для испорченного счётчика в репозитории не найдено (m1-ретро: «операторской поверхности … нет», `deferred-work.md:558`) | игрок с испорченным `boxCount` не может купить коробку до ручного вмешательства в базу; кто и как чинит — не записано | решить: путь ремонта (операторский свип или саморемонт при следующей выдаче) — вопрос владельца |
| V2 | verification-gap | `shared/feature/ads/domain/…/AdsHomePinsTest.kt:40`, `:45-47`; `legacy/app/build.gradle.kts:74`; `legacy/app/src/main/AndroidManifest.xml:48` | критерий 3.4 «SDK в дереве только именем ключа» проверен сканом корней `shared`, `android`, `apps`; вне их `legacy/app` объявляет `play-services-ads:23.3.0` и `APPLICATION_ID` (в дереве с `7c52c200`, 19.04; в `settings.gradle.kts` слова `legacy` нет) | утверждение «SDK в дереве нет» верно только для собранных модулей — критерий нужно сверить с текстом или расширить скан | расширить скан на `legacy/` или записать исключение в спеке |

Проверено и чисто (на указанном объёме): отказ — кодированный и громкий (`:390-393`), ноль — честное отсутствие (`:389`); ad-выдача и потолок — в одной транзакции с подтверждением (`ad-reward-progress.js:132-134`), часы магазинного слота двигаются той же записью (`:139-141`). Не проверялось: всё вне указанных строк.

### 4. Качество предыдущего ретро (2026-10-26)

- **Headless с допущениями** (`:186-201`); AC каждой истории названы тестами **и прогнаны самим ретро** на HEAD (`:164-169`) — behavior check исполнен, а не принят по записи.
- **Находки точны:** восемь позиций сверены — держатся 7 (часы инварианта, A4, A5, B2, B3, числа A3), опровергнута 1 (A2: «ни один тест не называет сам инвариант» — уже на `7de873f2` `box-service.test.js:177` и `ad-reward-progress.test.js:217-218` сравнивали часы после обоих писателей).
- **Трекер описан замороженным** — устарело в тот же день: `584bfbe3` принёс шесть пунктов и ключ `done`.
- **Заголовок не совпадает с именем эпика в спеке** («Реклама и коробки» против «Коробка за рекламу, которую нельзя подделать», `epics-monetisation.md:302`); объём занижен («~1 330» против +1 728/−13 по коду и тестам).
- **Fix-pack не отражён:** `05ae0873` закрыл m3-2 через два дня, трекер и документ об этом не знают — item `epic-m3-retro-item-2` стоит `open` 52 дня.
- **Критерий 3.4 «гейты зелёные на закрытии, этим ретро не перегонялись»** (`:169`) — сужение записано прямо.

### 5. Process lessons

- **Эпик закрыт при закрытом аккаунте сети:** половина критериев доказана тестами на фикстурах, живого пути нет с 01.09; владельческий item (m3-3) — единственный носитель этой зависимости.
- **Правка без закрытия пункта:** m-pack закрыл код, не тронув трекер.

## Behavior verification

- **Исполнено в этом прогоне:** functions-гейт на HEAD `2ccfedc6`, no-env форма — **143 of 143 suites passed, exit 0** (фактически 142: `submit-mutation-terms.test.js` пропустила себя и учтена как PASS, `functions-gate-noenv.log:5218`, `:6091`; ещё один кейс пропущен, `:1349`). Сюиты эпика: `ad-reward-progress`, `box-service`, `purchase-settlement` — PASS.
- **Не исполнено (сужение записано):** JVM/Android-гейты (ads:domain, врата `AdsGate`); живой SDK и SSV — не упражнены (аккаунт сети закрыт). Приняты как записанные: прогоны прошлого ретро (`epic-m3-retro-2026-10-26.md:116-137`), не перепроверялись.

## Previous-retro follow-through

Селектор — `id` item в `sprint-status-monetisation.yaml` (`epic-m3-retro-item-N-…`), созданы 2026-10-26.

| # | Item (сокр.) | Landed? | Evidence (HEAD) | Argued status |
|---|---|---|---|---|
| 1 | инвариант одного магазинного слота | **yes** | обе ноги запины тестами ещё на `7de873f2` (`ad-reward-progress.test.js:217-218`, `box-service.test.js:177`); закрыт без нового кода, перевод в `done` — `f90396db` | **done** — подтверждено |
| 2 | единый стиль отказа `boxCount` | **yes** | `purchase-settlement.js:388-396`; `05ae0873` (2026-10-28) | **done** — в трекере `open` |
| 3 | владельческие действия AdMob/Play | нет следов | аккаунт закрыт с 01.09; коммиты с 10-26 по словам AdMob/SSV — пусто | open — owner |
| 4 | сверить замороженные тексты спек | **yes** | `spec-m3-1-network-confirms-the-reward.md:278`, `spec-m3-2-five-views-one-box.md:224` (Spec Change Log, `f90396db`, 28.10) | **done** — в трекере `open` |
| 5 | квитанция рекламной коробки | нет следов | решение не найдено | open — owner |
| 6 | красный `mvp-isolation` mvp-линии | **yes** | `c1f07487` (27.10); PASS (`functions-gate-noenv.log:6042`); оговорка: LAN-IP остался в NSC (`apps/android-next/src/mvp/res/xml/mvp_network_security_config.xml:14`, `…/mvpb/res/xml/…:17`) — пин расширен, адрес не убран | **done** — подтверждено |

Итог: 6 items — **4 landed** (1, 6 — подтверждены; 2 (`05ae0873`) и 4 (`f90396db`) — в трекере `open`), **2 open — owner** (3, 5).

## Action items

Новые items (предложены, не применены; в трекер не писаны).

| # | Item | Source | Owner | Kind |
|---|---|---|---|---|
| 1 | Records: закрыть `epic-m3-retro-item-2` (`05ae0873`) и `epic-m3-retro-item-4` (`f90396db`) — только после подтверждения владельца | §4 | tracker | records |
| 2 | Решение: путь ремонта испорченного `boxCount` — отказ называет ремонт, которого нет (V1) | V1 | owner | decision |
| 3 | `boxPacks` пуст на HEAD (`functions/config/economy-constants.json:41`): покупная коробка 3.3 без SKU не работает — подтвердить как норму или завести SKU (хвост владельца) | §1 | owner | decision |
| 4 | Скан «SDK в дереве только именем ключа» (`AdsHomePinsTest.kt:40`) не покрывает `legacy/app` — расширить скан или записать исключение в спеке (V2) | V2 | test-dev | verification |
| 5 | Проектный override `_bmad/custom/bmad-build-auto.toml` (`route = "full"`, `review = "thorough"` для всех unattended-сборок) — записать как постоянную норму или снять | §1 | owner | decision |

## Acceptance verdict

**accepted-with-open-items** — критерии **declared**; 4/4 стори `done`, `pending_stories: []`. Основание — прошлым ретро критерии прогнаны тестами; в этом прогоне серверные сюиты эпика зелёные (сужение: JVM и живой SDK не exercised). Открыты: владельческие действия (закрытый аккаунт сети), решение по квитанции. Решение человека может перекрыть этот вердикт.

## Open questions

1. **Квитанция рекламной коробки** (item 5) — нужно ли игроку видимое «за что»?
2. **Судьба пина `EXPORT_SET`** — `index.js` уменьшился; закрывать вопрос или держать?
3. **Путь ремонта испорченного `boxCount`** — кто чинит?
4. **Был ли endpoint рекламы реально выкачен 12.10** — в репозитории только агрегатный субъект `77042284`, отдельной записи нет.
5. **`legacy/app` со SDK рекламы** вне скана и вне сборки — исключение навсегда или удалить?
