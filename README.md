# AICO SDD Skills (`aico-skills`)

> The canonical Spec-Driven Development (SDD) harness for autonomous and human-in-the-loop AI coding agents.

`aico-skills` is a streamlined 11-skill suite implementing rigorous **Spec-Driven Development** with **domain-epic-first architecture**, mandatory human approval gates, EARS requirements, vertical tracer-bullet DAG plans, and `@implements`/`@verifies` code traceability.

---

## 1. Core Skill Catalog (11 Skills)

| Skill | Role | Invocation | Primary Artifact / Output |
| :--- | :--- | :--- | :--- |
| **[`aico-start`](aico-start/SKILL.md)** | Universal front door, Socratic brainstorming & domain-epic-first triage | User-invoked | Domain-epic placement & routing decision |
| **[`aico-epic`](aico-epic/SKILL.md)** | Scaffold, frame & orchestrate permanent domain/component epics | Model/User | `epics/ec-<domain>/brain-ec-<domain>.md` |
| **[`aico-feature`](aico-feature/SKILL.md)** | End-to-end atomic feature engine (deep-dive, EARS spec, DAG plan, red-to-green tests/code, parallel subagents, two-axis review) | Model/User | `features/ft-<slug>/spec-ft-<slug>.md` & `plan-ft-<slug>.md` |
| **[`aico-plan-amendment`](aico-plan-amendment/SKILL.md)** | Non-destructive 6-state plan & task mutation across epics | Model/User | Updated `plan-*.md` DAG & recomputed frontier |
| **[`aico-diagnosing-bugs`](aico-diagnosing-bugs/SKILL.md)** | Tight-loop defect diagnosis & seam regression locking | Model/User | Passing regression test & clean code |
| **[`aico-spec-migration`](aico-spec-migration/SKILL.md)** | Blueprint upgrades, domain-epic consolidation & codebase `@implements`/`@verifies` relinking | User-invoked | Normalized domain-epic specs & relinked codebase |
| **[`aico-code-to-spec`](aico-code-to-spec/SKILL.md)** | Brownfield codebase reverse-engineering to domain epics & EARS specs | User-invoked | Reconstructed EARS specs & test seams |
| **[`aico-domain-modeling`](aico-domain-modeling/SKILL.md)** | Ubiquitous domain language & Architecture Decision Records | Model/User | `glossary.md` & `adr/*.md` |
| **[`aico-codebase-health`](aico-codebase-health/SKILL.md)** | Deep-module design vocabulary & Kùzu graph structural scan | User-invoked | Visual HTML before/after deepening report |
| **[`aico-verify`](aico-verify/SKILL.md)** | Dual-axis blueprint conformance & ground-truth codebase parity audit | User-invoked | Dual-axis verification report (`verify-artifacts.mjs`) |
| **[`aico-git`](aico-git/SKILL.md)** | Decoupled multi-repo Git sync (`specs` + `codebase`) | Model/User | Clean commits & pushed branches across repos |

---

## 2. The Spec-Driven Development Lifecycle

```
/aico-start (Inspect existing ec-* domain epics + Socratic grilling)
      │
      ├──► Matching domain epic(s) ──► /aico-feature (Deep-dive → EARS Spec → DAG Plan)
      └──► New major subsystem     ──► /aico-epic    (ec-<domain> → child /aico-feature)
                                              │
                                  [MANDATORY PHASE 3 GATE]
                                              │
                                              ▼
                       /aico-feature Phase 4 (Red @verifies → Green @implements → Review)
                                              │
                                              ▼
                                 /aico-verify ──► /aico-git
```

---

## 3. Installation & Integration

```bash
# Workspace-scoped Antigravity skills
git clone https://github.com/Lexer727/aico-skills.git .agents/skills
```

### Verification & Tests
```bash
node --test tests/*.test.mjs
```
