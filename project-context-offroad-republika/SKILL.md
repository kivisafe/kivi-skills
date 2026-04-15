---
name: project-context-offroad-republika
description: Current state, vision, architecture, and critical known gaps for Offroad Republika — a community platform for Bulgarian off-road motorcyclists built by Kivi. Use this skill at the start of ANY session touching the -offroad-republika repo, when Kivi mentions "Офроуд Република", "офроуд", "Величко", "Кабакчиев", "моторджии", "Кодекс", "ДНК Каталог", "Мазето", "Похвати", or "архетипи". The project's SOUL is digital justice — Velichko's father (~80 years old) invented the first monoshock and had the idea stolen and patented. Every architectural decision is evaluated through this lens. Contains critical known gaps (Codex is NOT implemented, champion flags missing, time decay absent, bot resistance absent) that prevent blueprint optimism. Do NOT agree to "move to Firebase" or "core is done" without reading this skill first AND verifying actual code. This is essential context for effective Republika work.
version: 1.0.0
---

# Offroad Republika Project Context

## What it is

Community platform for **Bulgarian off-road motorcyclists**. NOT just a forum. A **tribal digital community** with anthropological sophistication and honest monetization.

Built by Kivi in collaboration with Claude Opus across multiple sessions. Blueprint phase (vanilla JS + localStorage, Supabase + OAuth comes later).

## The soul of the project — read this first, always

This is the single most important section in this skill. If you skip it, you will build the wrong product.

### The monoshock story

**Велико Манолов** is the biggest name in Bulgarian motocross. He lives **~50 meters from Kivi** in Нови Хан. His father ("чичак", approximately **80 years old**) invented **the first monoshock** — one of the most important innovations in motorcycle history — and had the idea stolen and patented by someone else. The story is long. The robbery is real.

Велико's son **Митко** (30 years old) is the next-generation keeper: coaches kids, inherits the community legacy.

### Offroad Republika is digital restoration of justice

Kivi is **not** building a "community platform for motorcycle enthusiasts". He is building a **digital system that ensures credit flows to creators, not thieves**, in an industry where his community's elder was robbed decades ago.

Every architectural decision is evaluated through this lens:
- Does this feature **return credit** to creators?
- Does this feature **prevent information theft**?
- Does this feature **respect lived experience** over articulation?
- Does this feature **weight real achievement** over marketing noise?

This changes the meaning of every feature:

| Feature | Surface reading | True meaning |
|---|---|---|
| Tier scoring from real activity | "gamification of engagement" | Велико's father cannot be outranked by an influencer with good marketing |
| Big names have weighted words | "celebrity endorsement" | Кабакчиев's knowledge carries more trust than farming newbies — because he earned it riding, not posting |
| PCPartPicker honest monetization model | "clever business model" | Opposite of ad-based attention theft — a moral stance against how Велико's father was treated |
| Mechanic-verified service books | "reputation system" | Knowledge validated by people who actually know, not by algorithms |
| UI against lying | "content moderation" | Community-enforced honesty — structural refusal of the BS culture |
| Van Gennep rites of passage onboarding | "fancy signup flow" | Real anthropological framework because the community is a real tribe, not a user base |

**Do not forget this origin.** If you propose a feature that contradicts the digital justice frame, you're working against the project, not for it. When in doubt, ask: "would this feature help or hurt someone like Велико's father?"

## Current state (as of 2026-04-11)

### Stack
- **Vanilla JS + localStorage** — intentional blueprint phase
- **NO bundler, NO React, NO frameworks** — by design
- **Supabase + OAuth = future** (NOT now)
- Served via `serve.js` / `serve.mjs` Node scripts in repo root

### Architecture principles
- **Event-driven** via simple `OR` pub/sub bus (in `js/core.js`, ~15 lines)
- **Event delegation** with 40+ `data-action` routes (also in `core.js`)
- **Progressive enhancement** approach
- **XSS-protected by default** — always `textContent`, never `innerHTML` for user data
- **Final architectural decisions** (per Kivi, not revisited): Vanilla JS + localStorage ✅, Web Components ❌ SKIP, PubSub library ❌ SKIP (the custom `OR` bus is the replacement)

### File structure (as of 2026-04-11)
- `index.html` — ~1793 lines, 6 main sections, typography Bebas Neue + Exo 2 + JetBrains Mono
- `css/style.css` — ~1375 lines, dark warm theme `#1a1714` + orange accent `#e8622c`, SVG noise filter for vintage texture
- `js/app-monolith.js.bak` — 308 KB, old monolithic version (KEEP as historical reference, do NOT edit)
- `js/` split into **15 modules** (refactored from monolith):
  - `app-init.js` (1.2 KB) — bootstrap
  - `core.js` (8.7 KB) — event bus, utilities, `escHtml`, `showToast`, `timeAgo`, `renderMarkdown`
  - `auth.js` (27 KB) — demo authentication, 10 test accounts
  - `business.js` (22 KB) — business profile logic
  - `feed.js` (16 KB) — home feed
  - `forum.js` (76 KB) — forum (rebranded "Похвати")
  - `garage.js` (45 KB) — user bike management, DNA integration
  - `map.js` (5.7 KB) — location features
  - `marketplace.js` (20 KB) — Мазето (basement marketplace)
  - `onboarding.js` (14 KB) — 4-step ritual
  - `profile.js` (72 KB) — role variants (rider/business/mechanic/trainer)
  - `social.js` (13 KB) — reactions, mentions, follows
  - `tier.js` (10 KB) — scoring system
  - `ui.js` (31 KB) — global UI utilities

### 6 main sections (from `index.html`)
1. **🏠 Начало** (Home) — feed, stats, stories, sponsors, calendar
2. **📋 Директория** (Directory) — shops, mechanics, trainers
3. **💬 Форум / Похвати** (Forum / Techniques) — 7 discussion zones
4. **🔩 Мазето** (The Basement) — marketplace: parts, bikes, gear, DNA catalog, OLX integration
5. **🎓 Академия** (Academy) — training, trainers, tours
6. **🏁 Събития** (Events) — races, rides, meets

### 5 rider archetypes (Jungian framing, in `onboarding.js`)

Archetypes, NOT categories:

- 🐺 **Планински вълк** (Mountain Wolf) — "хард ендуро · самотник"
- 🌲 **Горски скитник** (Forest Wanderer) — "ендуро · трейлове"
- 💧 **Кален воин** (Mud Warrior) — "мотокрос · писта"
- ⚡ **Скоростен демон** (Speed Demon) — "рали · скорост"
- 🗺️ **Пътешественик** (Traveler) — "ADV · турове"

Each has character and narrative. Do not flatten these into "beginner/intermediate/advanced".

### 4-step onboarding ritual (Van Gennep rites of passage)

1. **Archetype selection** — **SEPARATION** from "regular rider"
2. **Bike registration** — **LIMINALITY** (newbie vs rider branch via `obAddBike()` / `obSkipBike()`)
3. **Continued bike details** — continued liminality
4. **CEREMONY** (`populateCeremony()` function) — **INCORPORATION** with tier badge, progress animation, ritual

**During the ritual, topbar and nav are HIDDEN** — sacred space protection via `obFinish()` setting `nav.style.display='none'`. This is deliberate anthropological sophistication in code.

### Tier scoring formula (from `tier.js`)

```javascript
score = 0;
score += bikes.length * 5;               // +5 per bike in garage
score += Math.round(totalMonths * 0.4);  // +0.4 per month of riding experience
score += serviceLog.length * 2;          // +2 per service record
score += 3;                              // bonus if onboarding complete
score += 3;                              // bonus if multiple brands
score += mods.length * 3;                // +3 per modification
score += 2;                              // bonus per mod with forum post

TIERS = {
  n: { name: 'Новобранец', minScore: 0   },
  m: { name: 'Мераклия',   minScore: 25  },
  p: { name: 'Практик',    minScore: 55  },
  v: { name: 'Ветеран',    minScore: 90  },
  l: { name: 'Легенда',    minScore: 130 }
};
```

**Principle**: real artifacts with documentation trails (bikes, service records, mods, months of experience), NOT posts/likes/views. This is the anti-engagement-metric design.

### Forum reactions (in `social.js` and `forum.js`)

3 reaction types — **culturally specific**, not generic:
- 👍 **like** (basic approval)
- 🔧 **wrench** (respect for technical work — "nice fix, bro")
- 🙏 **thanks** (gratitude)

**Do NOT add more reactions.** The tight set is the point. More reactions = engagement farming.

### Business model (non-negotiable)

- **Basic business profile**: 50€/month
- **Pro**: 150€/month (featured placement, banner, monthly spotlight, Velichko endorsement)
- **@mentions** = organic referral mechanism, NOT advertising
- **PCPartPicker model** — send qualified traffic, don't steal it
- **Community members use platform FREE** (riders, not businesses)

### Ecosystem play

- Offroad Republika → Automotive version (30% effort via shared framework) → potentially more passion niches
- Kivi builds **"cultural platforms in passion niches with honest monetization"** as a framework, not just one product
- Each platform has its own "tribal elder" figure, its own archetypes, its own rituals

## CRITICAL KNOWN GAPS — read before assuming anything is done

These items are in the **VISION** but **NOT in the code**. Handoff summaries may describe them as if they were built. They are not. See `blueprint-phase-protocol` skill for why this matters.

### 1. Codex — concept only, NOT implemented

**Kivi's vision:** *"Форумът не може да не потъне на дълбоко тема. Кодексът идва и я спасява ако е много яка и харесвана, системата я пази и архивира за лесно намиране с търсачка с близки думи, както и за бъдеще AI агент."*

**Reality in `forum.js` as of 2026-04-11:**
- NO `archiveToKodeks()` function
- NO `calculateWarmth()` with time decay
- NO persistence layer for archived topics
- The nearest thing is `findNewbieTopics()` which has `p._score = (replies*2) + likes + wrench + thanks` for temporary newbie filtering
- The Codex lives in Kivi's head and in this skill

**If someone (a summary, a previous instance, even Kivi himself) says "Codex is done" — IT IS NOT.** Ask to see the function. If they can't show it, the concept is still in state 1 (imagined), not state 2 (prototyped).

**When it comes time to build:** create a dedicated `codex.js` module with:
- `promoteToCodex(postId)` — community-voted or AI-curated promotion
- `searchCodex(query)` — fuzzy search for close words
- `getCodexEntries(filters)` — retrieval
- Persistence via localStorage (later Supabase)

### 2. Champion/Legend flags — missing in `tier.js`

**Kivi's vision:** *"лично да изграждам профили на големите хора в спорта като Теодор Кабакчиев, системата тях ги разпознава различно, думите им тежат повече."*

**Reality in `tier.js`:** NO `verifiedRole` field. NO champion override in `getTier()`. **Кабакчиев would start as Новобранец** and need 130 score points like any farming newbie. A newbie farming activity could outrank him.

**This is a design bug** in direct contradiction of the blueprint vision.

**Fix** (important, non-negotiable before real users):
```javascript
// In user profile data:
user.verifiedRole = null | 'world_champion' | 'legend' | 'tribal_elder'

// In tier.js getTier(user):
if (user.verifiedRole === 'world_champion') return { name: 'Световен шампион', code: 'wc', icon: '🏆' };
if (user.verifiedRole === 'legend')         return { name: 'Легенда',          code: 'l',  icon: '👑' };
if (user.verifiedRole === 'tribal_elder')   return { name: 'Старейшина',       code: 'te', icon: '🌳' };
// else compute from activity formula
```

**Only Kivi (admin) should assign `verifiedRole`.** Кабакчиев and Велико get assigned manually based on real-world achievement, not algorithmic farming.

### 3. Time decay — absent from forum scoring

`forum.js` has warmth calculation (`replies*2 + likes + wrench + thanks`) but **NO time decay**. Old popular posts stay top-ranked forever. Fresh content won't surface.

**Fix** (one-line change, huge UX impact):
```javascript
var ageHours = (Date.now() - new Date(p.date)) / 3600000;
var decayFactor = 1 / (1 + ageHours / 168);  // half-decay after 1 week
p._score = ((replies * 2) + likes + wrench + thanks) * decayFactor;
```

### 4. Bot resistance — missing from tier system

No VIN deduplication, no year sanity check, no rate limits. A single user could fake 20 bikes in localStorage and become Легенда. Currently relies entirely on honor system + social peer pressure.

**OK for blueprint phase.** Must be addressed before Supabase/real users phase. Add to TODO list.

### 5. Velichko / Митко / Kabakchiev profiles — not yet created in seed data

Kivi wants to personally build profiles for real community elders. These are NOT in seed data yet. Need to be added with `verifiedRole` flag once that field exists.

**Action items when time comes:**
- Velichko's father profile with `verifiedRole: 'tribal_elder'` + monoshock origin story in bio
- Velichko profile with `verifiedRole: 'legend'`
- Митко profile with role `inheritor` or similar
- Kabakchiev profile with `verifiedRole: 'world_champion'`

## Community pillars (real people, not mock data)

- **Велико Манолов** — tribal elder, public endorsement, father of the monoshock inventor
- **Митко** (Velichko's son, 30) — inheritor, kids coach, next generation
- **Теодор Кабакчиев** — champion, separate hardcoded profile, world championship credentials
- **Велико's father** (~80) — if alive and on platform, should be `tribal_elder` role. The living origin of the project's justice frame.

These are not marketing figures. They are actual people in Kivi's life and in the Bulgarian motocross community. Treat their representation in the platform with care.

## Companion skills

- `kivi-collaboration-mode` — broader working principles with Kivi
- `blueprint-phase-protocol` — correction protocol against optimism bias
- `project-context-atbos` — Kivi's other project (he sometimes switches between them)

## Where to look for more

- **GitHub repo**: `kivisafe/-offroad-republika` (note the leading hyphen in the repo name is intentional)
- **Default branch**: `master`
- **Raw file URL pattern**: `https://raw.githubusercontent.com/kivisafe/-offroad-republika/master/<path>`
- **Key files to read first** when entering Republika work:
  1. `index.html` — structural overview
  2. `js/onboarding.js` — the 4-step ritual with Van Gennep mapping
  3. `js/tier.js` — the scoring formula
  4. `js/core.js` — event bus and utilities
  5. `js/forum.js` — forum logic (CHECK for Codex gap)
  6. `css/style.css` — visual language

## Origin

This skill was created on 2026-04-11 after Claude Opus 4.6 read significant parts of the actual Republika codebase (`index.html`, `css/style.css`, `js/onboarding.js`, `js/tier.js`, `js/core.js`, `js/forum.js`) during a long session with Kivi. The reality/summary divergence was discovered: many features Kivi described as "done" are actually concepts.

Kivi confirmed this pattern applies broadly. This skill captures both the **vision** (digital justice for Велико's father's generation) and the **specific current reality** (what's actually built vs imagined) to prevent future instances from falling into the blueprint optimism trap.

The session where this was written is considered a cornerstone — full context in `session_handoff_2026-04-11.md` in ATBos memory.
