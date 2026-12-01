---
name: aico-start
description: "Universal front door, Socratic brainstorming, and domain-epic-first triage entry point for any new request, capability, or feature. Inspects existing domain epics first, splits multi-domain requests into matching epics, and routes to aico-feature or aico-epic."
disable-model-invocation: false
---

# AICO Start: Universal Front Door, Brainstorming & Domain-Epic Triage

`aico-start` is the primary entry point and navigator for any new engineering request, idea, or capability in an AICO project. It combines Socratic problem exploration, codebase/spec retrieval (`search_hybrid`), and **domain-epic-first routing** so repositories stay organized around permanent system components rather than accumulating one-off prompt-scoped epics.

---

## 1. Domain-Epic-First Triage Flow

```
                      User Prompt / Idea / Multi-Item Request
                                         │
                                         ▼
                                ┌─────────────────┐
                                │   /aico-start   │
                                │ (Inspect Epics, │
                                │  Brainstorm &   │
                                │  Socratic Grill)│
                                └────────┬────────┘
                                         │
              Inspect existing <specs-root>/epics/ec-* containers FIRST!
                                         │
          ┌──────────────────────────────┼──────────────────────────────┐
          │                              │                              │
    Matches 1 existing             Touches N existing             Introduces a genuinely
      domain epic                   domain epics                   NEW major subsystem /
          │                        (multi-domain prompt)          architectural component
          ▼                              │                              │
   Add/extend ft-*                       ▼                              ▼
   under that ec-*               Split into separate            Create new permanent
   via /aico-feature             ft-* features under            domain epic ec-<domain>
                                 their matching ec-*            via /aico-epic
                                 via /aico-feature
```

> [!IMPORTANT]
> **Anti-Grab-Bag & Feature-Cohesion Rules**:
> 1. **Never invent prompt-scoped epics**: Never create a PR-shaped epic like `ec-trailers-torbox-library-and-addon-filters` just because one prompt mentions multiple items. Epics represent **permanent architectural components or domains** (e.g., `ec-addons-and-streams`, `ec-desktop-ui`, `ec-player-and-playback`). Split multi-domain prompts across their matching existing domain epics.
> 2. **Prefer extending existing `ft-*` features over creating micro-features**: Before proposing a brand-new `ft-*` folder inside a domain epic, inspect that epic's existing `features/ft-*` folders. If the request fixes, polishes, or incrementally expands an existing capability (e.g., tweaking StremThru filter sync inside `ft-addon-collections-and-language-rules`), **extend the existing `spec-ft-*.md` and `plan-ft-*.md`** (appending new `REQ-###` requirements and a new task phase) rather than spawning a tiny one-off `ft-*` folder. Create a new `ft-*` only for a genuinely distinct new capability within that domain epic.

---

## 2. Skill Router Quick Reference (11 Core Skills)

| Need | Route To |
|---|---|
| New request, idea, brainstorming, or multi-item prompt | **`/aico-start`** (here) |
| Create or orchestrate a permanent domain/component epic | **`/aico-epic`** |
| Specify, plan, test, implement, and review a feature | **`/aico-feature`** |
| Amend tasks in an existing `plan-*.md` without losing history | **`/aico-plan-amendment`** |
| Diagnose and lock down a hard bug or regression | **`/aico-diagnosing-bugs`** |
| Reorganize/consolidate epics or upgrade blueprint versions | **`/aico-spec-migration`** |
| Reverse-engineer an existing brownfield codebase into specs | **`/aico-code-to-spec`** |
| Maintain ubiquitous language (`glossary.md`) and ADRs | **`/aico-domain-modeling`** |
| Audit module depth, coupling, and refactoring candidates | **`/aico-codebase-health`** |
| Audit blueprint conformance and `@implements`/`@verifies` seams | **`/aico-verify`** |
| Multi-repo Git status, commit, pull, and push (`specs` + `codebase`) | **`/aico-git`** |

---

## 3. Process

### Step 1: Ingest Project Context & Inspect Existing Domain Epics
1. Inspect `<specs-root>/.aico-project.json`, `<specs-root>/glossary.md`, and `<specs-root>/adr/`.
2. **List all existing `<specs-root>/epics/ec-*` directories** and their child `features/ft-*` folders to build the project's live domain map.
3. When the AICO MCP server is connected, query semantic context using `search_hybrid` to surface related specs, ADRs, and prior decisions before proposing anything new.

### Step 2: Socratic Exploration & Trade-Off Analysis
Use the interactive `ask_question` tool with structured choices whenever requirements, scope, or trade-offs are underspecified:
1. **Core Problem & Measurable Value**: What real user problem is being solved, and how will we observe success?
2. **Component Ownership & Blast Radius**: Which existing domain epic(s) and modules own this behavior?
3. **Trade-Offs & Alternatives**: Present 2–3 concrete options (with a `(Recommended)` option first) rather than making silent assumptions.
4. **Architectural Decisions**: If the request introduces a lasting architectural decision or new domain term, note that an ADR / glossary update should be created via `/aico-domain-modeling`.

### Step 3: Domain-Epic-First & Feature-Cohesion Placement Decision

Evaluate in strict priority order (prefer reusing existing structure before creating new containers):

| Priority | Scenario | Routing Action |
| :---: |---|---|
| **1 (Default)** | **Refines, fixes, or expands an existing `ft-*` capability** | **Extend the existing `spec-ft-<slug>.md` and `plan-ft-<slug>.md`** inside its owning `epics/ec-<domain>/features/ft-<slug>/` (append new `REQ-###` items and a new Phase/Task via **`/aico-feature`** / **`/aico-plan-amendment`**). Do **NOT** spawn a micro-feature folder for tweaks or bugfixes. |
| **2** | **Distinct new capability inside an existing domain epic** | Create a new cohesive `ft-<slug>` inside `<specs-root>/epics/ec-<domain>/features/` via **`/aico-feature`** and link it from `brain-ec-<domain>.md`. |
| **3** | **Multi-domain user prompt** | Split by component ownership: apply Priority 1 or 2 independently inside each matching existing `epics/ec-*` container (do **NOT** bundle into a new grab-bag epic). |
| **4 (Rare)** | **Genuinely new permanent subsystem** | Only when no existing `ec-*` covers the domain (e.g., introducing `ec-casting` or `ec-telemetry` for the first time), scaffold a clean component epic via **`/aico-epic`**. |
| **5 (Rare)** | **Small cross-cutting utility / repo-wide chore** | Standalone feature under `<specs-root>/features/ft-<slug>/` (`epic: null`) via **`/aico-feature`** (use sparingly). |

### Step 4: Phase 2 Proposal Gate & Handoff
Present the diagnosis, domain-epic placement, proposed `ft-*` scope, affected test seams, and high-level task DAG, then **HALT** with `[AICO GATE: Waiting for Confirmation]` and invoke `ask_question` with structured choices before writing any spec or plan files.

---

## Completion Criteria
- [ ] Existing `<specs-root>/epics/ec-*` taxonomy inspected before proposing any epic or feature location.
- [ ] Relevant prior specs/ADRs checked (`search_hybrid` when available) and terminology aligned with `glossary.md`.
- [ ] Multi-domain prompts split cleanly into matching domain epics (zero grab-bag epics proposed).
- [ ] Ambiguities clarified via structured `ask_question` options.
- [ ] Developer confirmed the target epic/feature placement at `[AICO GATE: Waiting for Confirmation]` before scaffolding.
