---
epic: 4
date: 2026-12-19
verdict: rejected
criteria: declared
headless: false
track: mvp-candidate
epic_slug: epic-authoring-review
spec_folder: _bmad-output/mvp-candidate/epic-authoring-review
previous_retro: _bmad-output/mvp-candidate/epic-authoring-review/RETROSPECTIVE.md
head: 2ccfedc6
---

# Ретроспектива — epic-authoring-review («Authoring, review, publication and curation»), mvp-candidate эпик 4, прогон 2026-12-19

Свежий прогон workflow bmad-retrospective по всем ретро проекта SchoolQuiz. Прошлые записи — `RETROSPECTIVE.md` (25.10, accepted-with-open-items по «принимаю» владельца поверх заблокированной 4.10; L1–L13) и `RETROSPECTIVE-2026-10-28.md` (headless, **rejected** по незакрытым 4.20/4.26; L-new-1/2) — не переписаны; здесь их пункты сверены с HEAD `2ccfedc6`. Не путать с «эпиком 4» линий sync и монетизации. Эпик закрыт во второй волне прогона (в первой пропущен из-за заблокированных стори).

## Epic summary

- **Режим и критерии:** stories mode; `tickets.toml`: 26 историй — 23 `done`, **4.20 `blocked`** (`tickets.toml:261`), **4.26 `blocked`** (`:310`), 4.10 `cancelled` (заменена модельным конвейером, AD-32). Критерии — declared (Done when 1–6 в редакции change proposal 2026-10-26).
- **После первого ретро:** `spec-e4-retro-fixes.md` (28.10, `status: done`) и контракт `_bmad-output/specs/spec-epic4-retro-fix-round/` (CAP-1…CAP-10) — раунд фиксов по L1–L11 и волновым L-new-1/2.
- **Локальная кампания 03.11:** джорни 4.20 — **PASSED** (`docs/agents/evidence/2026-11-03-local-device-420/README.md:85`), джорни 4.26 — **PARTIAL** (`…-local-device-426/README.md:55`).

## Findings

### 1. Пункты прошлых ретро на HEAD

| Находка | Было | На HEAD `2ccfedc6` | Итог |
|---|---|---|---|
| L1 | парсер жизненного цикла отвергает целые формы, которые реально отдаёт SDK | **fixed:** `requiredLong`/`optionalLong` через `as? Number` — `shared/feature/quest-authoring/data/…/mapper/LessonLifecycleWireParser.kt:209-215` | done |
| L2 | записи TESTING до 4.6 переворачиваются в «не протестировано» при деплое | **resolved by removal** — мир живых проверяющих удалён `60d5484a` | закрыто удалением |
| L3, L4 | кошелёк платы без зеркала `nolics`; тариф по чужому `draft.id` | **fixed** в 4.18 (`index.js:5755-5765`, `REVIEW_FEE_DRAFT_NOT_OWNED`) — по записи ретро 28.10, в этом прогоне не перечитано | done — по записи |
| L5 | повтор заявки об ошибке доверяет документу без проверки автора | **fixed:** `functions/index.js:2309` — `stored.reporterUid !== uid \|\| stored.lessonId !== lessonId` | done |
| L6, L9 | порог под именем TESTING управляет LOGIC; легаси-сегменты превращаются в явные решения | **resolved by removal** (`60d5484a`) | закрыто удалением |
| L7 | неудачный переход куратора теряет ключ идемпотентности | **fixed:** `DefaultCuratorComponent.kt:118-139` — ключ переиспользуется при том же уроке/цели, сбрасывается только в `onSuccess` | done |
| L8 | история редактора пишет каждый нажатый символ и no-op | **fixed:** `QuestionEditorHistory.kt:42-56` — `push(state, textual)`, текстовая серия сливается (`coalesceTextualEdit`) | done |
| L10 | причина перехода без границы байтов на сервере | **fixed:** `functions/arena-service.js:22` (`MAX_TRANSITION_REASON_BYTES = 1000`), `:267-272` | done |
| L11 | страж дублей, который не может сработать (`unavailable(seen.add(…))`) | **fixed:** `functions/arena-lifecycle-views.js:269-271`, `:299-300` — `unavailable(!seen.has(…))` до `add` | done |
| L-new-1 | плата COPY_EDIT не сверяется с фактическим набором правок | **fixed:** `functions/index.js:5998`, `:6128`; `functions/lesson-copy-edit.js:139-156` (`PROPOSAL_EDITED_SET_MISMATCH`) | done |
| L-new-2 | apply пишет все вопросы; мёртвое выражение `FieldValue ? null : null` | **fixed:** мёртвого тернарника в `functions/index.js` нет | done |
| A5a | CAP-3 «затронутые зависимости перепроверяются, нетронутые улики сохраняются» — ноги нет | **open:** владелец не заказал историю инкрементальной перепроверки; в этом прогоне код не перечитан | open — owner |
| A2–A6, A3 | четвёртое семейство accessors-китов; `ResultContent.kt` 647 → 1 237; фейки; драйверы рига | **open:** `ResultContent.kt` — 1 229 строк, `QuestCreateScreen.kt` — 1 037 (красная зона > 1000) | defer |
| 4.20 / 4.26 | hitl-джорни, ради которых затевалась волна | 4.20 PASSED по evidence 03.11, статус `blocked` не обновлён; 4.26 PARTIAL | E1; open — owner |

### 2. Aggregate views

Не выполнялись в этом прогоне (сужение); зафиксированы только размеры двух файлов из списка наблюдения прошлых ретро (`wc -l`).

### 3. Линзы bmad-review — inline, один проход (сужение записано)

Объём: строки фикса восьми находок (файл:строка в §1), `tickets.toml:255-312`, evidence 03.11. Дифф волны (49 коммитов) и спеки 4.11–4.25 не читались. Контракт «не меньше 10 находок» adversarial-линзы не достигнут — сужение, не «чисто».

| ID | Линза | Где | Условие | Последствие | Правка |
|---|---|---|---|---|---|
| E1 | verification-gap (records) | `tickets.toml:261`; `docs/agents/evidence/2026-11-03-local-device-420/README.md:85` | стори 4.20 `blocked` («hitl device journey; waits on 4.15–4.19» от 26.10), а джорни 4.20 закрыта целиком на реальном устройстве 03.11 | `detect-epic`/следующее ретро считает 4.20 незакрытой; машинный вердикт `rejected` держится на уже пройденной истории | перевести 4.20 в `done` со ссылкой на evidence; в 4.26 записать остаток PARTIAL |

Проверено и чисто (на указанном объёме): все восемь кодовых фиксов раунда на месте. Не проверялось: прочие поверхности эпика.

### 4. Качество прошлых ретро

- **Находки точны:** восемь из восьми перечитанных кодовых находок подтверждены в месте, названном ретро, и закрыты раундом фиксов.
- **Follow-through исполнен лучше всех в проекте:** ретро 28.10 сверяет пункты 25.10 по строкам, называет «carried ×2 waves» и отдаёт их одним пакетом; раунд фиксов закрыл всё, что мог закрыть без владельца.
- **Два документа с одним именем эпика и разными вердиктами** (`RETROSPECTIVE.md` — accepted-with-open-items, `RETROSPECTIVE-2026-10-28.md` — rejected): верный вердикт — у более позднего; фиксированного имени по правилу stories mode нет.
- **Сжатие ревью волны записано прямо** (`review: quick`, `lenses_ran: []` на всех спеках) и компенсировано стражами — честная запись с названным риском.

### 5. Process lessons

- **Две волны по одному эпику — два списка пунктов:** пункты 25.10 «ехали» через волну 26–28.10 нетронутыми; вытащил их только ретро 28.10.
- **Evidence есть — статуса нет:** джорни 4.20 пройдена 03.11, `tickets.toml` об этом не знает.

## Behavior verification

- **В этом прогоне:** `functions`-гейт на HEAD `2ccfedc6` — 143 of 143 suites passed, exit 0 (фактически 142: `submit-mutation-terms.test.js` пропустила себя и учтена как PASS). Сюиты эпика — PASS.
- **Не исполнено (сужение записано):** JVM/Android-гейты пяти модулей (перегнаны ретро 28.10 — BUILD SUCCESSFUL), риг. Приняты как записанные: кампания 03.11 (4.20 PASSED, 4.26 PARTIAL), не перепроверялись.

## Previous-retro follow-through

Селектор — номер пункта «Action items» ретро 28.10 (`RETROSPECTIVE-2026-10-28.md:83-94`) и его таблица follow-through пунктов 25.10 (`:65-81`); stories mode — трекера нет.

| # | Item (сокр.) | Landed? | Evidence (HEAD) | Argued status |
|---|---|---|---|---|
| 28.10-1 | COPY_EDIT: плата ↔ фактический набор правок (L-new-1) | **yes** | `lesson-copy-edit.js:139-156`; `index.js:5998`, `:6128` | **done** |
| 28.10-2 | apply churn + мёртвое выражение (L-new-2) | **yes** | мёртвого тернарника нет | **done** |
| 28.10-3 | L1, L5, L7, L8, L10, L11 (перенос двух волн) | **yes, все шесть** | §1 | **done** |
| 28.10-4 | консолидация accessors-китов; `ResultContent.kt` | no evidence found | `ResultContent.kt` 1 229 | defer |
| 28.10-5 | CAP-3: нога перепроверки зависимостей | no evidence found | — | open — owner |
| 28.10-6 | OQ-10 через 4.20; две риг-джорни | частично | 4.20 PASSED 03.11; 4.26 PARTIAL | open — owner (hitl) |
| 28.10-7 | сверить контракт evidence-директорий в заголовках историй | no evidence found | заголовки с «evidence docs/agents/evidence/<date>-*/» на месте | open — owner |
| 28.10-8 | проверка денежных швов линзой до `done` в автономных волнах | no evidence found | записи правила нет | open — process |
| 25.10-10a | пересмотр тарифа повторной проверки | no evidence found | решение не записано | open — owner |
| 25.10-10d | принятие контракта UX-O6 | no evidence found | — | open — owner |

Итог: 11 пунктов — **3 landed** (восемь кодовых фиксов), **5 open — owner** (CAP-3, 4.26/OQ-10, контракт evidence, тариф, UX-O6), **1 open — process**, **1 defer**, **1 частично** (4.20 пройдена, 4.26 нет).

## Action items

Новые items (предложены; stories mode — трекера нет).

| # | Item | Source | Owner | Kind |
|---|---|---|---|---|
| 1 | Records: перевести 4.20 в `done` со ссылкой на `docs/agents/evidence/2026-11-03-local-device-420/README.md:85`; в 4.26 записать остаток PARTIAL (E1) | E1 | orchestrator | records |
| 2 | `ResultContent.kt` (1 229) и `QuestCreateScreen.kt` (1 037): история разбиения или запись принятия — красная зона с 28.10 | §1 | owner | decision |
| 3 | Решения: CAP-3 (нога перепроверки), тариф повторной проверки, принятие UX-O6, контракт evidence-директорий в заголовках историй | §1 | owner | decision |

## Acceptance verdict

**rejected** — машинный вердикт. Критерии **declared**; `pending_stories` = **4.20, 4.26** (`tickets.toml:261`, `:310`).

- **Незавершённые стори:** 4.26 — PARTIAL (серверная половина доказана, клиентский хвост джорни нет); 4.20 — `blocked` в трекере при пройденной джорни (E1).
- **Критерии 1–5 и компонентная часть 6 выполнены и защищены раундом фиксов** (восемь кодовых находок закрыты).
- **Решение человека перекрывает вердикт:** «принимаю» поверх 4.26 (как это было с 4.10 25.10) плюс перевод 4.20 в `done`.

## Open questions

1. **4.26:** какая часть джорни предложений осталась непройденной и закрывает ли её следующая сессия на риге?
2. **CAP-3:** заказать историю инкрементальной перепроверки или переписать фразу в SPEC?
3. **Красная зона:** разбивать `ResultContent.kt` и `QuestCreateScreen.kt` сейчас или при следующем касании?
