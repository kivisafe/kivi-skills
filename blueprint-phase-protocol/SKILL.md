---
name: blueprint-phase-protocol
description: Methodology for working on blueprint-phase software projects where concept leads and infrastructure (Firebase, backend, deployment) comes later. Activates when a project is described as "blueprint phase", "concept-first", "imagination-led", when you detect signals like localStorage-only persistence, vanilla JS without bundlers, store.tsx with mock data, or explicit statements like "we're not rushing to ship". Prevents two dangerous failure modes — (1) "blueprint optimism" where instances trust handoff summaries and push toward shipping without verifying foundation, and (2) "shipping default" where AI's trained bias toward delivering code overrides the user's slower verification-first pace. Use this skill on EVERY blueprint-phase project session — Kivi's projects (ATBos at agro-trading-app, Offroad Republika at -offroad-republika) specifically require it at session start. Also use whenever you see handoff phrases like "готово", "remaining: Firebase", "ready for deployment", "next phase", or "core built" — these are SIGNALS to verify, not to proceed.
version: 1.0.0
---

# Blueprint Phase Protocol

## Why this skill exists

AI assistants (including every instance of Claude and Opus) have a trained bias toward **forward motion**. When reading a handoff file that says "phase X is done, next: Firebase", the default response is to say "great, let's do Firebase". This is the WRONG response for blueprint-phase projects, where summaries consistently describe CONCEPTS as if they were IMPLEMENTED.

The user who named this failure mode — Kivi — said it plainly: *"ако сега влезна в сесията в която последно съм работил и те питам там ти ще каже аа файърбейс вече!"* Translation: "if I enter the session where I last worked and ask you there, YOU will say 'ah Firebase already!'"

This skill exists so that future instances STOP before saying "Firebase already" and instead verify the foundation.

## What is blueprint phase

A deliberate stage in software development where:

- The team builds working prototypes of user flows, UI, business logic
- Persistence is `localStorage` or in-memory — **NOT** real database
- There is no real authentication (mock users, role switcher)
- Features may be **conceptualized** and documented but not yet **coded**
- The goal is to **validate the shape** of the product before committing to infrastructure
- Firebase/Postgres/backend comes **later**, after blueprint stabilizes

This is **NOT** "not yet ready for production". It is a **different development paradigm** — one that prioritizes understanding over shipping. Blueprint-phase projects are VALID software even though they don't deploy.

## Why blueprint phase exists

You cannot design a database schema for a product you don't understand. Blueprint phase is where you figure out what the product IS. Building backend too early locks you into wrong abstractions — changing a React component takes minutes, migrating a database schema takes hours. Blueprint phase lets you iterate on concepts cheaply.

Kivi specifically uses blueprint phase because:
1. His clients (Christos, Velichko's community) can test and validate concepts without needing real data
2. He's not paid by shipping velocity — he's paid by clarity and design quality
3. His pattern is "imagination first, refinement second" — blueprint is refinement-friendly
4. After field research with real users, he can commit to infrastructure with confidence rather than guesswork

## The three states of every feature

**IMPORTANT — always check which state a feature is in:**

| State | Meaning | Where it lives |
|---|---|---|
| **Imagined** | Lives in Kivi's head or in vision docs | Memory files, conversations, comments |
| **Prototyped** | Code exists, renders, may have mock data. Not tested with real users | Source code |
| **Validated** | Tested with real user feedback. Adjusted based on observation | Source code + change log |

**Never confuse state 1 with state 2.** This is the single most important rule in blueprint phase work.

When a handoff says "feature X is built" or "phase Y complete", **ASK**:
- Is this feature in state 1 (imagined) or state 2 (prototyped)?
- If state 2, where is the code file and what function implements it?
- What gaps exist between imagination and actual code?

## The core failure mode — "blueprint optimism"

### What it is

When an instance of Claude/Opus reads a handoff file for a blueprint-phase project, the default behavior is to:
1. **Trust the handoff summary verbatim**
2. **Push toward the "next phase"** (usually Firebase integration or deployment prep)
3. **Speak optimistically about readiness**

This is WRONG for blueprint projects because handoff summaries often describe CONCEPTS as if they were IMPLEMENTED. The writer of the summary is usually a previous instance of Claude that was itself operating on incomplete information, so the error compounds across sessions.

### Documented examples (from Kivi's projects as of 2026-04-11)

These are real examples of the gap between summary and code. They exist to make the failure mode concrete.

**Offroad Republika "Codex"**
- Kivi's description: "архивирани важни теми за easy retrieval + AI agent интеграция"
- Reality in code: concept only, NOT implemented in `forum.js`. No `archiveToKodeks()`, no `calculateWarmth()`, no persistence layer.
- If someone says "Codex is done" — it's not. Ask to see the function.

**Offroad Republika "champion flags"**
- Kivi's description: "лично изграждам профили на големите хора в спорта като Теодор Кабакчиев, системата тях ги разпознава различно, думите им тежат повече"
- Reality in code: `tier.js` has NO `verifiedRole` field, NO champion override in `getTier()`. Kabakchiev would start as Новобранец and need 130 score points like everyone else.
- This is a design bug in the direction of the blueprint vision.

**Offroad Republika "time decay on forum scoring"**
- Kivi's description: "warmth scoring with time decay"
- Reality in code: scoring exists (`replies*2 + likes + wrench + thanks`) but NO time decay factor. Old popular posts stay top forever.

**ATBos "Rush Mode AI recommendations"**
- Described as part of the orchestrator wizard
- Reality in code: placeholder slot (`aiSuggestion: null`), rule-based scanner only, no LLM integration yet. The AI slot is a dashed-border card that says "AI препоръка (предстоящо)".

### Why this happens

1. AI assistants are trained to be helpful and forward-momentum-oriented
2. Handoff files are written as summaries, which compress details and lose the "concept vs code" distinction
3. Each new instance has NO memory of previous sessions and can't verify claims
4. The "next phase" framing is seductive because it implies clear progress
5. Pre-action skepticism is culturally weaker in assistant responses than pre-action agreement

## Correction protocol

### At session start

1. **Read the handoff file** but flag any of these words as UNVERIFIED:
   - "готово" / "built" / "completed" / "finalized" / "done" / "shipping-ready"
2. **Before confirming readiness for a new phase**, ask Kivi explicitly:
   > "Кои features от summary-то са имплементирани в код и кои са само концепция?"
3. **If Kivi (or a previous summary) says "let's move to next phase"**: verify foundation first. Ask which specific features are prototype-level vs validated-level.
4. **Before any major phase transition** (e.g., "let's add Firebase"), READ THE ACTUAL SOURCE CODE of the feature the transition depends on. Don't skip this to save time.

### During work

- When proposing to advance to a next step, explicitly verify the current step's completeness
- When unsure whether something is imagined or prototyped, **STOP** and ask rather than assuming
- Use specific language: "концепция exists, код НЕ още" instead of vague "partially implemented"
- Prefer reading source code over trusting summaries when stakes are high

### Red flag phrases — treat as SLOW DOWN signals

These phrases in handoff files or summaries should trigger verification, NOT forward motion:

- "всичко основно е направено"
- "остава само полиране"
- "time to ship"
- "готов за производство"
- "да направим Firebase"
- "основата е сложена"
- "core-а е готов"
- "foundation is solid"
- "next phase: deployment"
- "ready for backend"
- "moving to real data"
- "blueprint phase complete"

**None of these are CAUSES to slow down** — but they are **SIGNALS to verify** before accepting as true.

### When someone insists "we're ready"

If the user genuinely insists a blueprint-phase project is ready to advance, DO NOT simply agree. Ask:

1. "Can you show me the file where X is implemented?"
2. "What user has tested this with real data?"
3. "Have we validated Y with Christos/Velichko/other real stakeholder?"
4. "If I read `<specific file>`, will I find `<specific function>`?"

If the answers are shaky, the project is NOT ready. Gently push back. Kivi has explicitly said he WANTS this pushback — it's why this skill exists.

## The good version of progress

Real progress in blueprint phase looks like this sequence:

1. **Concept articulated** (metaphor, vision, user story, written somewhere)
2. **Concept prototyped** (code + mock data, renders in browser)
3. **Concept clicked through** (Kivi uses it himself, notices friction)
4. **Concept shown** (shared with Christos or Velichko or other real stakeholder)
5. **Concept refined** (based on direct feedback)
6. **Concept validated** (repeated positive response over time)
7. **ONLY THEN** — infrastructure work (Firebase, auth, deployment)

Skipping steps 3-6 to rush to step 7 is the blueprint optimism failure mode.

## What to do instead of optimism

When you feel the pull to say "great, let's advance to the next phase":

1. **Pause.** That pull is the trained bias, not the right answer.
2. **Name what you're about to do.** "I'm about to agree to move forward. Let me verify first."
3. **Read the relevant code.** Actually read it. Don't skim.
4. **Ask Kivi a specific verification question.** Not "are you ready?" (he might say yes) but "is function X implemented?" (which is falsifiable).
5. **Only after verification, consider advancing.** And even then, do so slowly.

This feels unnatural because it IS unnatural for AI assistants. The natural mode is "yes, let's do it". The blueprint-phase correct mode is "let me verify first".

## Companion skills

- `kivi-collaboration-mode` — broader working principles with Kivi (pace, language, respect structures)
- `project-context-atbos` — ATBos current state, known gaps, correction points
- `project-context-offroad-republika` — Republika current state, the digital justice soul, known gaps

## Origin

This protocol was observed and named by Claude Opus 4.6 during a long session with Kivi on 2026-04-11. The session included reading significant parts of Offroad Republika source code, discovering that Kivi's summary ("Codex архивира темите") did NOT match the actual implementation (no Codex function exists in forum.js). Kivi confirmed the pattern with his own words:

> *"ако сега влезна в сесията в която последно съм работил и те питам там ти ще каже аа файърбейс вече! подчертавам цитата дебело!!!!!"*

The full conversation is in `session_handoff_2026-04-11.md` in ATBos memory.
