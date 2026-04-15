---
name: project-context-atbos
description: Current state, architecture, principles, and known gotchas for ATBos — a mobile-first cockpit + hub platform built for Bulgarian grain broker Christos Doychev. Use this skill at the start of ANY session working on the agro-trading-app directory, when reading ATBos handoff files, or when the user mentions "ATBos", "зърнотърговия", "Христо", "Rush Mode", "калкулатор", "Pipeline", "депо", "orchestrator visão". Contains core project principles ("надграждаме не заменяме", dignity frame, information asymmetry as ethical business model), current implementation state as of 2026-04-11 (243 tests green, Rush Mode orchestrator refactor complete, corn ХЛ fix merged), architectural decisions, and critical gotchas that prevent blueprint optimism — e.g., "Сутрешен вестник" is NOT implemented, farmer/buyer/transport dashboards are stubs, AI slot is a placeholder, no Firebase yet. Essential context for effective ATBos work — READ before proposing next phase or agreeing to "let's move to Firebase".
version: 1.0.0
---

# ATBos Project Context

## What it is

ATBos is a **mobile-first cockpit + hub platform for grain trading in Bulgaria**.

- **Cockpit** = command center for broker (Christos)
- **Hub** = participants on all sides (farmer, transport, mill, buyer)

Built for **Christos Doychev**, a real grain broker who originally commissioned Integra ERP for himself, then saw it productized in ways that stopped serving his real needs. Christos wants ATBos to replace Integra. Kivi is building it with Claude.

**Phase: blueprint.** localStorage persistence, no real auth, mock users, dev-mode role switching. Firebase and real auth come later. See `blueprint-phase-protocol` skill for how to think about this.

## Core principles — non-negotiable

### 1. "Надграждаме, не заменяме" (we augment, not replace)

- Phone calls, handshakes, personal relationships STAY central to Christos's work
- AI and tools are built **around** these relationships, never in place of them
- Christos's magic is his network and judgment. We amplify, never replace.
- **Rule for AI actions**: AI suggests → Christos decides → system executes. **NEVER auto-execute.** No automatic sending of offers, no automatic dispatching, no automatic negotiating. Christos is always in the loop.

### 2. Dignity frame, not efficiency frame

- ATBos does NOT "disrupt" grain trading. It **dignifies** it.
- **Information asymmetry is preserved**: `buyPrice` is hidden from buyer, `sellPrice` is hidden from farmer, only the broker knows both. This is how the broker earns his margin — it compensates him for the risk, expertise, and relationships he brings. **Transparency would destroy his role** and the project refuses to do that.
- Every design decision respects existing workflows. This is closer to Obsidian's philosophy than to Uber's.

### 3. Mock data has NAMES

- **NEVER** "Farmer #1" / "Buyer A" / "Transport B"
- **ALWAYS** "Иван Петров" / "Мелница Зърнен дом" / "Трансфлот ООД"
- This reflects that Kivi thinks in terms of **humans**, not abstractions. It is non-negotiable. Any new mock data should follow this rule.

## Current state (as of 2026-04-11 end of session)

### Testing & deployment
- **243/243 tests green** (18 test files)
- Build: successful
- Vercel: auto-deploy on push to `main`
- Repo: `kivisafe/agro-trading-demo`
- Branch: `main`
- Most recent commits:
  - `5c61343` — fix: convert Rush Mode transport mock events from BGN to EUR
  - `6981da3` — feat: Rush Mode as orchestrator — RushEvent model + 3 mock clients + scanner + dynamic toolkits
  - `85e9c8d` — feat: corn hectoliter weight (ХЛ) in quality config

### Architecture
- **Next.js 15** + **TypeScript** + **Tailwind CSS**
- **Vitest** for unit tests
- **localStorage persistence** via selective keys in `PERSISTED_KEYS` constant in `store.tsx`
- **Context API + useReducer** for state (`src/lib/store.tsx`, ~2050 lines)
- **Google Maps API** for map views (depots, regions, dispatches)
- **Toast system** via `src/components/ui/Toast.tsx` (`useToast()` hook, `showToast(message, type)`)

### Key modules

**Rush Mode (NEW architecture as of 2026-04-11)**
- `src/lib/rush/types.ts` — `RushEvent`, `RushEventType` (8 types), `ToolDef`, `ToolAction`, `EventContext`
- `src/lib/rush/mockClients.ts` — 3 mock clients (Иван Петров farmer, Мелница Зърнен дом buyer, Трансфлот ООД transport)
- `src/lib/rush/mockEvents.ts` — 6 mock seed events + derived from state
- `src/lib/rush/contextBuilders.ts` — `buildDraftContext`, `buildReservedContext` for deal-derived events
- `src/lib/rush/scanner.ts` — `runRushScanner(state)` aggregates all event sources, sorts desc by createdAt
- `src/lib/rush/toolkits.ts` — `RUSH_TOOLKITS[eventType]` returns per-event `ToolDef[]` with pure `invoke()` functions
- `src/components/admin/RushModeWizard.tsx` — rewritten from deal_action wizard to orchestrator UI
- `src/components/admin/RushModeFAB.tsx` — floating action button, calls `runRushScanner`

**Quality configuration**
- `src/lib/quality/cropQualityConfig.ts` — per-crop quality fields (wheat, corn, sunflower, etc.)
- `src/lib/pricing/engine.ts` — `QUALITY_STANDARDS` per crop, `calculateAdjustments()` function
- Corn now has full `HL_CORN` field (base 72 kg/hl, penalty 2.0, bonus 1.5) matching pricing engine standards

**Store**
- `src/lib/store.tsx` — central `AppState` interface, `appReducer`, `getInitialState`, `StoreProvider`
- `rushEvents: RushEvent[]` is in `AppState` — seeded by `createMockRushEvents()` on init
- `MOCK_RUSH_CLIENTS` merged into `state.users` at init — prefix `u-rush-` for filtering
- `PERSISTED_KEYS` = `['tradePositions', 'dispatches', 'depots', 'transportDrafts', 'deals']` — `rushEvents` NOT persisted (always fresh seed)

### Rush Mode as orchestrator — the 2026-04-11 shift

After a strategic conversation with Kivi on 2026-04-11, Rush Mode was **restructured** from a simple deal_action wizard into the **mobile orchestrator of the whole app**.

Key framing: *"Rush Mode не е wizard за deal suggestions. Rush Mode е МОБИЛНИЯТ ОРКЕСТРАТОР на цялата апликация."*

It now:
- **Surfaces ALL incoming events** from all sides — not just draft deal suggestions
- **8 event types**: `farmer_offer`, `farmer_question`, `buyer_request`, `buyer_counter`, `transport_bid`, `transport_counter`, `reserved_depot`, `draft_deal`
- **Each event has dynamic toolkit** — tools that INVOKE existing app functions (calculator, dispatcher, trader assign, depot reserve, messaging) with **pre-filled context**
- **Expand view uses hierarchical big-font layout**: H1 primary (`text-3xl`) → H2 message (`text-lg amber italic`) → medium context facts → toolkit buttons → AI slot placeholder → messaging → skip
- **AI slot** is a dashed-border card with `aiSuggestion: null`, ready for future Claude API integration

**Recommended reading order** when you need to understand Rush Mode:
1. `src/lib/rush/types.ts` — data model
2. `src/lib/rush/toolkits.ts` — per-event tool definitions
3. `src/components/admin/RushModeWizard.tsx` — UI + tool handlers (look at `handleTool` switch)
4. `src/lib/rush/scanner.ts` — event aggregation logic
5. `src/lib/rush/mockEvents.ts` — seed events

## CRITICAL KNOWN GAPS — do not assume these are built

These are features described or implied in summaries but NOT actually in the code. See `blueprint-phase-protocol` skill for why this matters.

### Not implemented
- **"Сутрешен вестник" (Morning Newspaper)** — planned as per-role daily content with prices/weather/pending deals. **Zero code exists.** It's a concept.
- **Farmer dashboard** — stub page at `src/app/(dashboard)/farmer/*`. No real flow (submit offer → see status → get notification).
- **Buyer dashboard** — stub page. Not wired to real marketplace.
- **Transport dashboard** — stub page.
- **Trader dashboard** — partial. Visits work (`trader/visits/page.tsx`), profile works, but no full workflow.
- **Claude API integration** — **NO LLM anywhere.** AI agent is rule-based scanner. AI slot in Rush Mode is a placeholder card labeled "AI препоръка (предстоящо)".
- **Push notifications** — in-app `AppNotification` objects exist. Real FCM/APNs push does NOT.
- **EIK onboarding** — designed in memory files but NOT implemented. Commercial Registry scraping + КИД auto-role is future work.
- **Real authentication** — dev mode role switcher. No actual login/signup.
- **Firebase / any backend** — ZERO. Everything is localStorage.

### Known "not broken but could improve"
- Some mock corn deals don't have `hectoliterWeight` data → quality grid shows "—" (expected, not a bug)
- Toast is top-right light theme; conflicts visually with dark Rush Mode wizard but functional via z-index
- Rush Mode wizard big font uses `break-words` + `leading-tight` to handle narrow mobile screens
- Desktop Rush Mode uses `max-w-lg` center wrapper to avoid empty space on wide viewports

## Field research — mid-April 2026

Kivi will physically ride along with Christos observing real daily workflow. This is the **first real calibration** of the ATBos vision.

Expected outcomes:
- Significant new insights about what Christos actually needs
- Course corrections on assumptions Kivi has been building on
- Possible invalidation of pre-research priorities
- New features discovered that nobody has thought of yet

**DO NOT assume pre-research priorities are still valid after the research.** Any session after mid-April 2026 should start with asking Kivi:
> "Как мина field research-ът? Какво искаш да е приоритет сега?"

Expect the roadmap to shift significantly.

## Pre-field-research priorities (as of 2026-04-11)

1. Rush Mode wizard enrichment / polishing (quality data always visible, etc.)
2. Сутрешен вестник v1 — per-role daily content
3. Farmer page basic flow (submit offer → status → notification)
4. Rush Mode UX polishing

**After field research, these may change radically.** Don't attach too firmly.

## Business model (context)

- **White-label B2B SaaS** sold to 1-2 large grain trading companies per country
- **Fat license** + modules + ongoing support
- Rationale: marketplace model = cannibalizing Christos. Each client gets their own branded instance.
- Pricing: 10-20k€/year base + modules (AI, auctions, market info, ratings, mobile, ERP integration, extra language) + premium support
- **Platform play layer** (added 2026-04-10): farmers/transport/mills use FREE (network effect), brokers PAY subscription. Lock-in via integrated services.

## Companion skills

- `kivi-collaboration-mode` — how to work with Kivi (pace, language, principles)
- `blueprint-phase-protocol` — correction protocol for blueprint optimism
- `project-context-offroad-republika` — Kivi's other project (occasional cross-session switching)

## Where to look for more

- `C:/Users/Киви/.claude/projects/C--Users------Desktop-agro-trading-app/memory/MEMORY.md` — full index of memory files
- `C:/Users/Киви/.claude/projects/C--Users------Desktop-agro-trading-app/memory/session_handoff_2026-04-11.md` — cornerstone session with orchestrator rewrite
- `C:/Users/Киви/.claude/projects/C--Users------Desktop-agro-trading-app/memory/session_handoff_2026-04-10.md` — prior session (Rush Mode FAB, reserved depot flow, draft action buttons)
- `C:/Users/Киви/.claude/projects/C--Users------Desktop-agro-trading-app/memory/session_blueprint_2026-04-01.md` — master blueprint
- Working directory: `C:/Users/Киви/Desktop/agro-trading-app/`

## Origin

This skill was created 2026-04-11 as part of establishing cross-session continuity for Kivi's projects. Consolidates in-session observations with memory file review. Updated with the Rush Mode orchestrator architecture from the same session.
