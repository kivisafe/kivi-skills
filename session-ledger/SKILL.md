---
name: session-ledger
description: Standard за опис на всяка успешна сесия. Активира се в края на сесия преди context compact, когато Киви поиска „опис"/„handoff", при commit който затваря meaningful chunk, или когато нова инстанция не знае откъде да започне. Съхранява визията, реалния биз flow, какво е REAL vs TEST, къде са крехките зони, и какво се научи — за да не се губи инфо по пътя между сесиите. Работи в тандем със slow-build (сигналът за нова сесия), blueprint-phase-protocol (какво е прототип vs валидирано), и kivi-collaboration-mode (тон и темпо). Без този стандарт handoff-ите стават неточни summary-та, новите инстанции trust-ват concept-и като имплементирани, и се губи upfront визията.
version: 1.0.0
---

# Session Ledger — Стандарт за Опис

## Защо съществува

Между сесиите се губи най-скъпото — **контекст**. Auto-memory компресира, handoff-ите стават summary-та, concept-и се четат като implementation-и, и новата инстанция тръгва да „завършва" неща които всъщност ги няма в кода. Киви го каза директно:

> *„много се губи контекст във новите сесии дори и с хендофи и каквото и да е... да се пази и да се има upfront визията на приложението"*

Този скил е единният формат за опис. Не е template за красота — **той е защита срещу забравяне.**

---

## Кога се пише ledger

**Задължително:**
- Края на успешна сесия (commit(-и) на main)
- Преди context window да натежи (slow-build сигналът)
- Когато Киви каже „направи опис" / „handoff"
- След голям chunk затворен (E2E flow, нова страница, архитектурна промяна)

**Препоръчително:**
- След дълъг разговор с решения (дори без код)
- След field research с Христо/Величко (реални feedback-и)
- След откриване на gap между concept и код (blueprint-phase findings)

**НЕ се пише за:**
- Trivial bug fix без архитектурна промяна (commit message стига)
- Сесия с 1 commit и без разговор за визията

---

## Къде живее ledger-ът

1. **Physical файл:** `session_handoff_YYYY-MM-DD[_суфикс].md` в memory директорията на проекта
   - `C:\Users\Киви\.claude\projects\<project-hash>\memory\` за ATBos и Republika
   - Суфикс е по тема, не по час: `_qa`, `_phase_b`, `_evening` (когато има 2+ сесии същия ден)
2. **MEMORY.md update:** Един ред в bullet списъка с кратко описание (≤ 120 символа)
3. **Цялостна визия се pin-ва в началото на всеки ledger** — копирана, не reference-ната. Ако се промени, променя се in-place и се маркира.

---

## Template — задължителна структура

Всяка секция е **задължителна**. Ако нещо липсва — пишеш изрично „Нищо ново тази сесия" или „N/A". Празна секция = забравена секция.

```markdown
# Session Handoff YYYY-MM-DD[_суфикс]

## 📍 HEADER
- **Дата:** YYYY-MM-DD (ден от седмицата)
- **Branch:** <git branch>
- **Commits:** <range> — напр. `abc1234..def5678` (N commits)
- **Tests:** N/N green (или червено с описание)
- **Typecheck:** clean / броят грешки
- **Ship status:** 🟢 pushed / 🟡 local-only / 🔴 broken

---

## 🌟 UPFRONT ВИЗИЯ (копирана, не reference)

Един параграф. Кое е приложението, защо съществува, кой го ползва. Копира се от memory/визия-документ — **не се reference-ва с линк**. Ако инстанция чете само този файл, трябва да разбере north star-а.

Пример за ATBos:
> ATBos е white-label B2B SaaS за зърнена търговия, НЕ marketplace. Cockpit (Христо) + Hub (всички роли). Blueprint phase — localStorage, mock users, role switcher. Primary interface = Rush Mode на телефон, на път. Бизнес модел = информационна асиметрия + engine + AI.

---

## 🔄 РЕАЛЕН БИЗНЕС FLOW (към днешно състояние)

Един параграф описващ как върви реалният flow точно сега в кода — не в главата на Киви, не в concept документ, **в кода**. Ако днешната сесия го е променила, включва преди/след.

Пример:
> Фермер влиза → `/farmer/sell` → попълва форма → engine изчислява оферта → при bread wheat flag-ва `exceedsStandard=true` → админ вижда в `/admin/offers` → избира едно от 3 действия (Изпрати търговец / Двигател / Депо-резервация). **Още няма:** transport flow след верификация (отложено).

---

## 🏁 ОТКЪДЕ ПОЧНАХМЕ

Какво беше green/red в началото. Какви HIGH findings стояха отворени. С какво очакване влизахме.

---

## ✅ КАКВО СЕ НАПРАВИ (concrete)

Списък от concrete deliverables. Commit hash + кратко описание + файлове + redux на поведение.

Формат:
- `abc1234` — <заглавие> | files: N | tests: +N/-N | behavior: <1 изречение>

НЕ пиши „working on X" или „progress on Y" — само завършени неща.

---

## ⚠️ КЪДЕ СЕ СПЪНАХМЕ

Грешки, dead ends, погрешни предположения, лоши fix-ове които трябваше да се пренапишат. Това е **най-ценната секция за учение** — не се скрива, не се драматизира.

Формат:
- **Грешка:** <какво направих>
- **Симптом:** <какво излезе лошо>
- **Root cause:** <защо>
- **Fix:** <как се оправи>
- **Урок:** <какво се научава>

Пример от 22.04:
> **Грешка:** BGN/EUR roundtrip в handleAcceptOffer (eurToBgn → bgnToEur)
> **Симптом:** false-positive counter plate дори когато потребителят не искаше counter
> **Root cause:** 0.01€ floating-point drift при двойна конверсия
> **Fix:** EUR-only миграция на systemPrice/farmerDesiredPrice (commit d655c36)
> **Урок:** Една единица на storage slot. Roundtrip конверсии = тихо счупена логика.

---

## 🧪 REAL vs TEST ЛЕКСИКОН ⭐ (критично)

**Това е най-важната секция. Без нея всичко друго губи смисъл.**

За всяка значима entity/data/constant докосната в сесията — маркираш:
- **REAL** = крайна бизнес логика, ще остане при продукция
- **TEST** = placeholder / demo / hardcoded за тестване, **трябва да се махне преди ship**
- **MIXED** = частично и двете (обяснява се)

Формат на таблица:

| Entity | State | Бележка |
|---|---|---|
| `calculateFarmerOffer()` | REAL | Pricing engine, финална логика |
| `u-buyer-placeholder` | TEST | Fallback buyer ID в admin/offers — трябва да стане real at field |
| Регион 'Бургас' | TEST | Hardcoded buyerRegion в createDealFromOffer — scalability gap |
| Христо = u-admin-001 | TEST | Demo profile — в prod ще е EIK auth |
| `wheatClassification` pure function | REAL | Деклариран domain logic |
| Mock notifications | TEST | За engagement UI — prod ще е server push |

**Ако не си сигурен** — задаваш въпрос на Киви. Никога не маркираш на сляпо.

---

## 🎯 МЕХАНИЗМЪТ КЪМ КОЙТО ВЪРВИМ

Какъв абстрактен механизъм се опитваме да изградим? Не feature, механизъм. Пример:

> **Информационна асиметрия като услуга** — фермер вижда една цена, купувач друга, Христо вижда и двете и решава. Engine изчислява neutral baseline. Counter offer не ломи модела — пази и двете цени за audit. Целта: Христо да взима решения бързо с пълна картина, без фермер/купувач да видят commission-а.

Това е компасът. Когато в следваща сесия се предлага feature който нарушава механизма — **spot it**.

---

## 🎓 ЗАКЛЮЧЕНИЯ / РЕШЕНИЯ

Какво се реши (архитектурно, продуктово, стратегическо)? Какво се отложи и защо? Какво се преосмисли?

- **Решено:** <X> — защото <Y>
- **Отложено:** <X> — защото <Y>, нов срок <кога>
- **Преосмислено:** <старо виждане> → <ново виждане>

---

## 🧱 МЕТОДИКА / PROCESS LEARNINGS

Какво научих за работния процес в тази сесия? Какви tools/агенти/patterns работиха? Кои не?

- ОТК протокол (4 агента парал.) — каталогизира HIGH findings за ~2 мин ✓
- Preview MCP screenshot-и — визуално потвърждение преди commit ✓
- Blueprint-phase-protocol активиран коректно — спря „давай Firebase" инстинкта

---

## 🕳️ КРЕХКИ ЗОНИ (следваща инстанция: ВНИМАВАЙ)

Места в кода/архитектурата където следващата инстанция лесно ще сбърка.

Формат:
- **Зона:** <файл/function/концепция>
- **Риск:** <какво лесно се чупи>
- **Предпазна мярка:** <какво да провери преди да промени>

Пример:
> **Зона:** `offer.linkedDealId` семантика
> **Риск:** името подсказва Deal обвързване, но всъщност пази `Visit.id` (от addVisit). Ако някой го ползва като dealId → undefined reference.
> **Предпазна мярка:** прочети addVisit return тип преди да touch-неш linkedDealId логика. Rename е deferred.

---

## 🗂️ TODO STATE (end of session)

Копира се финалното състояние на todo list-а — completed + pending + deferred.

---

## 🔜 СЛЕДВАЩО

- **Immediate (следваща сесия):** най-вероятното следващо нещо
- **Mid-term (следващите 2-3 сесии):** какво е натрупано
- **Deferred (без дата):** неща съзнателно отложени, с причина

---

## 📝 MEMORY.md UPDATE

Един ред за auto-memory (≤ 120 символа):

```
- [session_handoff_YYYY-MM-DD.md](session_handoff_YYYY-MM-DD.md) — <кратко описание, ключови deliverables>
```
```

---

## Anti-patterns в ledger-писане

**НЕ правиш:**
- ❌ „Направено много работа" — concrete или нищо
- ❌ „Phase X complete" без конкретни file references — blueprint optimism trigger
- ❌ Копи-пейст от commit messages — ledger е **над** commit level
- ❌ Скриване на грешки — те са актив, не срам
- ❌ Липса на REAL/TEST маркиране — това е основната причина да си пишем ledger
- ❌ Reference към визия вместо копиране — следваща инстанция може да не прочете linked файла
- ❌ „TBD later" без срок или причина

**ДА правиш:**
- ✅ Пишеш секция-по-секция, не се прескача
- ✅ При несигурност за REAL/TEST — питаш Киви
- ✅ Копираш визията at the top всеки път (boilerplate е защита)
- ✅ Записваш failure modes с root cause, не само „fixed bug"
- ✅ Отбелязваш кое е отложено С ПРИЧИНА
- ✅ Ако сесията е била само разговор (без код) — пак пишеш ledger, с отбелязано „без код"

---

## Интеграция с другите скилове

- **slow-build** дава сигнала „време е за нова сесия" → веднага след това пишеш ledger
- **blueprint-phase-protocol** дефинира „трите състояния на feature" (imagined/prototyped/validated) → тези термини се ползват в REAL/TEST секцията
- **kivi-collaboration-mode** дефинира тона и темпото → ledger се пише в същия тон (директно, без корпоративна мазнина)
- **project-context-atbos** / **project-context-offroad-republika** — визията и биз flow-а се copy-paste-ват at top (NOT reference)

---

## Примерен live ledger — съкратен

```markdown
# Session Handoff 2026-04-22

## 📍 HEADER
- Дата: 22.04.2026 (сряда)
- Branch: claude/quizzical-mclaren-b8d42e
- Commits: d655c36..f761b0f (6 commits)
- Tests: 269/269 green
- Typecheck: clean
- Ship status: 🟢 pushed to origin/main

## 🌟 UPFRONT ВИЗИЯ
ATBos = white-label B2B SaaS за зърнена търговия. Blueprint phase. Cockpit (Христо) + Hub (всички роли). Primary interface = Rush Mode на телефон. Бизнес модел = информационна асиметрия + engine + AI.

## 🔄 РЕАЛЕН БИЗНЕС FLOW
Фермер → /farmer/sell → engine counter-offer flow → админ /admin/offers → 3 действия. После: transport (отложено).

## 🏁 ОТКЪДЕ ПОЧНАХМЕ
6 commits counter-offer flow build. QA намери 8 HIGH findings. 4 реални за демо, 4 multi-user (не важат за single profile).

## ✅ КАКВО СЕ НАПРАВИ
- `d655c36` EUR-only migration | 3 files | behavior: премахнат BGN roundtrip
- `bb19b2d` linkedDealId запис | 1 file | behavior: offer→visit връзка
- `706b616` fresh engine recalc | 1 file | behavior: form state = source of truth
- `f0d657e` placeholder buyer plate | 1 file | behavior: amber warning при missing counterParty
- `f761b0f` text polish | 2 files | behavior: безлични banner-и + BG confidence

## ⚠️ КЪДЕ СЕ СПЪНАХМЕ
(виж main ledger по-горе)

## 🧪 REAL vs TEST ЛЕКСИКОН

| Entity | State | Бележка |
|---|---|---|
| Counter offer engine logic | REAL | |
| `u-buyer-placeholder` | TEST | deferred fix |
| Регион 'Бургас' hardcoded | TEST | deferred |
| Wheat classification | REAL | |
| Role switcher (DEV_MODE) | TEST | blueprint-only |

## 🎯 МЕХАНИЗЪМ
Информационна асиметрия като услуга — engine изчислява, Христо решава, фермер/купувач виждат филтрирани view-ове.

## 🧱 МЕТОДИКА
ОТК (4 парал. агента) → каталог за 2 мин. Preview MCP → визуално потвърждение. Blueprint protocol активиран.

## 🕳️ КРЕХКИ ЗОНИ
- `offer.linkedDealId` = Visit.id, не Deal.id (semantic gap, rename отложен)
- `farmer/offers/page.tsx:643` — показва „Христо" в chat display name; ако се добави мулти-admin, трябва да стане dynamic

## 🔜 СЛЕДВАЩО
- Immediate: transport flow след верификация
- Mid-term: Сутрешен вестник v1, EIK onboarding
- Deferred: Firebase, LLM integration, buyerRegion scalability

## 📝 MEMORY UPDATE
- [session_handoff_2026-04-22.md] — Counter-offer E2E polish: EUR-only, fresh recalc, placeholder buyer, безлични текстове. 6 commits pushed, 269 tests.
```

---

## Едно изречение

**Ledger-ът не е документация за другите — той е памет за следващия ти.**
