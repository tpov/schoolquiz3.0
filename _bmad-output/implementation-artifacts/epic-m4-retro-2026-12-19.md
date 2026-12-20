---
epic: 4
date: 2026-12-19
verdict: accepted-with-open-items
criteria: declared
headless: false
track: monetisation
sprint_status_file: _bmad-output/implementation-artifacts/sprint-status-monetisation.yaml
previous_retro: _bmad-output/implementation-artifacts/epic-m4-retro-2026-10-26.md
head: 2ccfedc6
---

# Ретроспектива — эпик 4 «Аукцион предложений» (линия монетизации), прогон 2026-12-19

Свежий прогон workflow bmad-retrospective по всем завершённым эпикам SchoolQuiz (запрос владельца от 2026-12-19). Прошлое ретро — `epic-m4-retro-2026-10-26.md` (headless; называет эпик «Аукцион объявлений», спека — «Аукцион предложений», `epics-monetisation.md:363`) — не переписано; здесь его 8 action items (AI-1…AI-8) сверены с HEAD `2ccfedc6` и трекером. **Четыре из восьми закрыты кодом и не закрыты в трекере.** Stage A (доказательства) выполнен агентом полностью; вошедшие сюда утверждения перепроверены оркестратором на HEAD.

## Epic summary

- **Режим и критерии:** sprint mode; **3/3 стори `done`** (4.1, 4.2, 4.3 закрыты 2026-10-12 — build-auto, полный маршрут, четыре линзы в-сессии), `epic-4: done`, `epic-4-retrospective: done`, detect-epic: `story_count: 3`, `pending_stories: []`. Критерии — declared (AC историй из спек).
- **Диапазон:** `7de873f2..a1957ab3` — три коммита, все 12.10.2026, без merge; по `baseline_commit` спек: 4.1 = `7de873f2..21761dea`, 4.2 = `21761dea..ec069047`, 4.3 = `ec069047..a1957ab3` (записанный конец 4.3 — «HEAD» на 300 коммитов; сужен до единственного коммита с subject `monetisation(4.3)`).
- **После прошлого ретро пути эпика меняли два коммита 28.10:** `05ae0873` («fix(money): retro m-pack») — `economy-handler.test.js`, `offer-auction-settlement.js` (+ тест), `offer-auction.js`, `purchase-settlement.js` (+ тест); и `d111fb47` («fix(economy): retro e2 items 2-4+6 …») — `functions/index.js` (+352/−67), в том числе гейт `decideOfferAdReview`.

## Findings

### 1. Находки прошлого ретро (AI-1…AI-8) на HEAD

| Item | Было (10-26) | На HEAD `2ccfedc6` | Источник |
|---|---|---|---|
| AI-1 (m4-1) | в stale-ветке возврата кандидата не флипается `reviewStatus` — возвращённая ставка призраком попадает в операторскую очередь | **fixed:** `reviewStatus: OFFER_BID_REVIEW.REJECTED` вместе с `REFUNDED`; комментарий «Ретро m4 (п.1)» | `functions/offer-auction-settlement.js:187-193`; `05ae0873` |
| AI-2 (m4-2) | проводной тест NOT_FOUND/FAILED_PRECONDITION для `decideOfferAdReview`; unauthenticated-путь `fetchOffersScreen` | **fixed:** тест «the review decision names NOT_FOUND and FAILED_PRECONDITION on the wire (retro m4)» + `fetchOffersScreen.run` → `unauthenticated` | `functions/economy-handler.test.js:167-187` |
| AI-3 (m4-3) | нормализовать гейт к `isModerator`/`isDeveloper` | **fixed:** `index.js:4531-4537` (именованная форма) | `d111fb47` (blame: 5 строк из 7); `05ae0873` файл `index.js` не трогал |
| AI-4 (m4-4) | вторая копия `storedGold` в settlement | **fixed:** импорт из `offer-auction.js` (`:66`) | `functions/offer-auction-settlement.js:33` |
| AI-5 (m4-5) | подтвердить деплой индексов и правил 12.10 | **open — owner:** из репозитория не наблюдаемо | item m4-5 |
| AI-6 (m4-6) | операторская очередь проверки объявлений; двойное одобрение APPROVED-ставки | **open — owner:** defer 4.3 без следов | item m4-6 |
| AI-7 (m4-7) | клиентская витрина аукциона | **open:** клиентской истории нет | item m4-7 |
| AI-8 (m4-8) | тренд роста `index.js` (+105 за эпик) | **тренд продолжился:** 8 244 на закрытии эпика (`a1957ab3`) → **8 514** на HEAD (+270); 9 193 (10-26) — замер рабочего дерева `bd66776d`; конвенции размера для JS в `functions/` нет | `wc -l`; Stage A §6.3 |

### 2. Aggregate views (Stage A; сужения — в тексте)

- `functions/index.js`: вклад эпика +105 строк; 8 244 на закрытии эпика → 8 514 на HEAD (+270 за 30 коммитов) — тренд AI-8 продолжился. Конвенции размера для JS в `functions/` нет (detekt — только Kotlin). Точки проводки аукциона: `placeOfferBid` `:4457`, `fetchOfferAuction` `:4476`, `rotateOfferAuctions` `:4494`, `decideOfferAdReview` `:4528`, `fetchOffersScreen` `:4563`; три новых модуля `offer-auction.js`, `offer-auction-settlement.js`, `offer-ad-review.js` компактные, граф `require` однонаправленный, без циклов.
- **Игрокской половины FR11 на HEAD нет:** вне `functions/` и `_bmad-output/` имена четырёх callable встречаются только в комментарии `firestore.rules:136`. Записанное отклонение (UX-контракт отложен; трекер: «клиентская витрина — отдельная история»), но эпик `done` без игрокской части — кандидат на сверку спеки.
- **Принятые отклонения записаны только внутри прошлого ретро:** предел открытого стола 200 строк (`offer-auction.js:48`) против «каждой ставки» (`spec-m4-1-bid-debits-gold-at-once.md:107`); двойное одобрение заранее проверенного победителя (`offer-auction-settlement.js:180` — кандидат `PENDING`); в `docs/adr` их решений нет.
- **Остаток после item 4:** `offer-auction-settlement.js:164-165` читает золото просроченного кандидата инлайн, тогда как `:257` — через импортированный `storedGold` (см. E2).
- Логика расчёта аукциона — в `offer-auction-settlement.js`/`offer-auction.js`; гейт и перевод кодов — в `index.js` (`:4528-4555`).

### 3. Линзы bmad-review — inline, один проход (сужение записано)

Три линзы выполнены оркестратором за один проход. Объём: `functions/index.js:4528-4555` (callable `decideOfferAdReview`), `functions/offer-auction-settlement.js:186-208` (stale-ветка возврата), определения уровней `functions/index.js:292-293`; по Stage A — `offer-auction-settlement.js:162-166`, `:257`, `offer-auction.js:66-69`, `:48`. Остальной код аукциона, клиентская половина, тесты не читались. Контракт «не меньше 10 находок» adversarial-линзы не достигнут — сужение, не «чисто».

| ID | Линза | Где | Условие | Последствие | Правка |
|---|---|---|---|---|---|
| E1 | edge-case (нужно решение) | `functions/index.js:292-293`, `:4533-4534` (и так же `:5092-5093`, `:5179`, `:5240-5241`) | `QUALIFIED_LEVEL = 100`, `DEVELOPER_ALL_ACCESS_LEVEL = 100`; модератор проходит при `>=`, разработчик — только при `>` | разработчик ровно с уровнем «all access» (100) гейтом не признаётся разработником — во всех четырёх гейтах одинаково; в тестах разработчик — `developerLevel: 999` (`profile-qualification-guard.test.js:118`). Намеренность асимметрии из кода не следует | подтвердить намеренность и записать, либо выровнять сравнение; пин на границу уровня 100 |
| E2 | edge-case (low) | `functions/offer-auction-settlement.js:164-165` против `:257`; `offer-auction.js:66-69` | золото возвращаемого просроченного кандидата нормализуется инлайн (`Math.max(0, Math.floor(Number(…gold) || 0))`), остальной файл — через `storedGold`; для не-safe-integer значения пути расходятся | возврат по испорченному значению считается от числа, которое остальной код счёл бы нулём | привести к `storedGold` вместе с item 4 + тест на не-safe-integer |

Проверено и чисто (на указанном объёме): возврат ставки помечает её `REJECTED` и не пускает в очередь (`:187-193`); коды отказа переводятся в `HttpsError` по таблице (`:4547-4552`). Не проверялось: всё вне указанных строк.

### 4. Качество предыдущего ретро (2026-10-26)

- **Есть раздел «Что искал и не нашёл (checked and clean)»** (`:154-174`) — читатель отличает проверенное от непроверенного; редкая и полезная практика (так же в m5-ретро).
- **Fix-now low-находки AI-1/AI-2 закрыты через два дня** (`05ae0873`) — ретро нашло точно, исправление вошло в m-pack.
- **Follow-through не завершён:** ни трекер, ни документ не знают о `05ae0873`; четыре items стоят `open` 52 дня.
- **Открытый вопрос о порядке AI-1/AI-2** («ждать ли до первого живого цикла аукциона», `:236-238`) решён фактически — правки закоммичены; был ли деплой — из репозитория не видно.
- **Headless с допущениями** (`:243-259`), предложение перенести AI-1…AI-8 в `action_items` — выполнено (`584bfbe3`).
- **Название расходится со спекой:** «Аукцион объявлений» (`:11`, `:20`) против «Аукцион предложений» (`epics-monetisation.md:111`, `:363`).
- **Номера строк — по рабочему дереву `bd66776d`, а не по коммиту конца диапазона** (дерево названо только в Behavior verification, `:177`): например `index.js:4679` — на `a1957ab3` это `:3814`. По существу все девять выборочно сверенных находок держатся; по строкам к `a1957ab3` невоспроизводимы.
- **Документ не узнал о m-pack:** AI-1…AI-4 по-прежнему поданы как предложения.
- **Атрибуция в fix-pack-спеке:** `spec-retro-fixpack-e1-e2-e3-e6-m.md:210` относит m4-3 к `05ae0873`, а гейт внёс `d111fb47` (пакет с чужим по названию subject «retro e2 items 2-4+6»).
- **Документ выпадал из Git:** удалён `503e5413` (31.10), возвращён `86980580` (03.11) — три дня `ref` восьми пунктов трекера указывал на отсутствующий в Git файл.

### 5. Process lessons

- **Класс «косметика» без владельца-исполнителя:** AI-3, AI-4 помечены «dev-цикл (косметика)» и всё же ждали m-pack; метка не мешает, если pack собирает все мелочи разом — здесь так и вышло.
- **Владельческие items без evidence-файла:** AI-5, AI-6 — вне репозитория; статус не проверяем.

## Behavior verification

- **Исполнено в этом прогоне:** functions-гейт на HEAD `2ccfedc6`, no-env форма — **143 of 143 suites passed, exit 0** (фактически 142: `submit-mutation-terms.test.js` пропустила себя и учтена как PASS, `functions-gate-noenv.log:5218`, `:6091`; ещё один кейс пропущен, `:1349`). Сюиты эпика — PASS: `offer-auction.test.js` (`functions-gate-noenv.log:6046`), `offer-auction-settlement.test.js` (`:6045`), `offer-ad-review.test.js` (`:6044`), `economy-handler.test.js` (`:6007`), `currency-ledger.test.js` (`:6003`), `arena-lifecycle-views-handler.test.js` (`:5978`).
- **Не исполнено (сужение записано):** JVM/Android-гейты; строгий эмулятор Firestore (индексы); живой аукцион. Приняты как записанные: прогоны прошлого ретро (`epic-m4-retro-2026-10-26.md:175-196`), не перепроверялись.

## Previous-retro follow-through

Селектор — `id` item в `sprint-status-monetisation.yaml` (`epic-m4-retro-item-N-…`), созданы 2026-10-26; все `open`.

| # | Item (сокр.) | Landed? | Evidence (HEAD) | Argued status |
|---|---|---|---|---|
| 1 | `reviewStatus: REJECTED` в stale-ветке возврата | **yes** | `offer-auction-settlement.js:187-193`; `05ae0873` | **done** |
| 2 | проводной тест NOT_FOUND/FAILED_PRECONDITION | **yes** | `economy-handler.test.js:167-187`; `05ae0873` | **done** |
| 3 | нормализовать гейт `decideOfferAdReview` | **yes** | `index.js:4531-4537`; `d111fb47` (2026-10-28), не `05ae0873` | **done** |
| 4 | убрать вторую копию `storedGold` | **yes** | `offer-auction-settlement.js:33` (импорт); `05ae0873` | **done** |
| 5 | подтвердить деплой индексов и правил | no evidence found | в телах деплой-коммитов 12.10 (`74161850`, `77042284`, `f4750e8b`) об индексах и правилах — 0; evidence-папок по аукциону нет | open — owner |
| 6 | операторская очередь проверки | нет следов | — | open — owner |
| 7 | клиентская витрина аукциона | no evidence found | клиентской истории в трекере нет; вызовов четырёх callable вне `functions/` — 0 | open — планирование |
| 8 | тренд роста `index.js` | no evidence found (решения) | 8 244 (`a1957ab3`) → 8 514; конвенции размера для JS нет | open — процесс |

Итог: 8 items — **4 landed** (1, 2, 4 — `05ae0873`; 3 — `d111fb47`; оба 2026-10-28; в трекере `open`), **4 open** (5, 6 — owner; 7 — планирование; 8 — процесс).

## Action items

Новые items (предложены, не применены; в трекер не писаны).

| # | Item | Source | Owner | Kind |
|---|---|---|---|---|
| 1 | Records: закрыть `epic-m4-retro-item-1…4` (`05ae0873`; item 3 — `d111fb47`) — только после подтверждения владельца | §1 | tracker | records |
| 2 | Решение: асимметрия гейтов `>=`/`>` при `DEVELOPER_ALL_ACCESS_LEVEL = 100` — намеренно или off-by-one; пин на границу (E1) | E1 | owner + dev | decision |
| 3 | Records: в item 8 зафиксировать фактические числа (8 244 на закрытии эпика → 8 514 на HEAD) и решить вопрос «feature-точки проводки» / конвенция размера JS | AI-8 | tracker | records |
| 4 | `offer-auction-settlement.js:164-165`: привести инлайн-нормализацию золота к `storedGold` + тест на не-safe-integer (E2) | E2 | backend-dev | remediation |
| 5 | Записать вне ретро принятые отклонения: предел стола 200 (`offer-auction.js:48` против `spec-m4-1:107`), двойное одобрение заранее проверенного победителя (`offer-auction-settlement.js:180`), отсутствие игрокской половины FR11 | §2 | owner | decision |
| 6 | Исправить атрибуцию в `spec-retro-fixpack-e1-e2-e3-e6-m.md:210` (m4-3 внёс `d111fb47`) и название эпика в прошлом ретро («предложений») — отдельной правкой records | §4 | orchestrator | records |

## Acceptance verdict

**accepted-with-open-items** — критерии **declared**; 3/3 стори `done`, `pending_stories: []`. Основание — прошлым ретро критерии закрыты evidенцией (матрицы 4.1–4.3 сюитами, 7 патчей четырёхлинзового ревью); в этом прогоне серверные сюиты эпика зелёные (сужение: JVM, индексы, живой аукцион не exercised). Игрокская половина FR11 на HEAD отсутствует — записанное отклонение (вопрос 4). Открыты: подтверждение деплоя индексов/правил, операторская очередь, клиентская витрина. Решение человека может перекрыть этот вердикт.

## Open questions

1. **Деплой:** вошли ли правки m-pack и индексы/правила в прод-выкат? (из репозитория не видно)
2. **Гейт разработчика:** уровень 100 — «all access» или порог, который надо превысить?
3. **Клиентская витрина аукциона:** когда появится UX-контракт?
4. **FR11 без игрока:** остаётся ли эпик `done`, пока клиентской части нет (`firestore.rules:136` — единственное упоминание вне `functions/`)?
5. **Предел 200 и двойное одобрение:** подтвердить как принятые отклонения записью вне ретро?
