---
name: aico-epic
description: "Scaffold, frame, and orchestrate a permanent domain/component engineering epic. Enforces component-oriented ec-<domain> taxonomy (forbidding grab-bag PR-shaped epics), coordinates child features via /aico-feature, and tracks milestone convergence."
disable-model-invocation: false
---

# AICO Epic: Permanent Domain & Component Epic Orchestration

An **Epic** is a **permanent architectural domain or product component container** (e.g., `ec-foundation`, `ec-catalog-and-search`, `ec-addons-and-streams`, `ec-player-and-playback`, `ec-desktop-ui`, `ec-specs`). It is identified by the canonical lowercase prefix `ec-<domain>`, bundling an overarching architecture overview (`brain-ec-<domain>.md`) and cohesive child feature specifications under `features/ft-<feature_slug>/`.

> **Domain-Epic Governance Principle**:
> - **DO** name epics after durable architectural domains or subsystems (`ec-addons-and-streams`, `ec-sync`, `ec-telemetry`).
> - **DO NOT** create request-scoped, date-stamped, or multi-topic grab-bag epics (e.g., `ec-trailers-torbox-library-and-addon-filters` or `ec-detail-anime-sync-and-youtube-fix`). If a user request spans multiple domains, route each piece to its matching existing domain epic via `/aico-feature`.
> - `aico-epic` does **not** redundantly define feature mechanics; it frames the domain container and delegates each child feature to **`/aico-feature`**.

---

## 1. Blueprint & Artifact Rules

1. **Domain Epic Naming**: Always use `epics/ec-<domain>/` (lowercase, no numeric prefixes like `001-`, no grab-bag conjunctions combining unrelated components).
2. **Child Features Directory**: Child features live under `epics/ec-<domain>/features/ft-<feature_slug>/`.
3. **Mandatory `ft-` Feature Prefix**: Every child feature directory and slug starts with `ft-`.
4. **Decoupled Ordering**: Sequence is declared via `order: <number>` in YAML frontmatter, never by numeric folder/filename prefixes.
5. **Universal Line-1 YAML Frontmatter**: Every artifact (`brain-ec-*.md`, `spec-ft-*.md`, `plan-ft-*.md`) starts on Line 1 with canonical YAML frontmatter including `id`, `type`, `aico_skills_version: "{aico_skills_version}"` (read dynamically from `aico-skills/plugin.json`), `epic: "ec-<domain>"`, `order: <number>`, `title`, `status`, `derives_from`, and `created_at`.
6. **Strict Relative Linking**: All cross-document links use portable relative markdown paths (e.g., `../../adr/...`, `features/ft-.../spec-ft-....md`), never absolute `file:///` URLs.

---

## 2. Process

```
From /aico-start ───> Verify no existing ec-* owns this domain
                             │
                             ▼
                      /aico-epic ───> scaffold-epic ───> Draft brain-ec-<domain>.md
                                                                   │
                                                                   ▼
                                                     Decompose child ft-* via /aico-feature
```

### Step 1: Verify Domain Uniqueness & Scaffold via `aico-cli.mjs`
1. Confirm no existing `<specs-root>/epics/ec-*` already owns this architectural domain. If one does, stop creating a new epic and add/extend features inside the existing domain epic instead.
2. Execute the deterministic CLI scaffolder to create `epics/ec-<domain>/features/` and initialize `brain-ec-<domain>.md`:
   ```bash
   node <skills-path>/scripts/aico-cli.mjs scaffold-epic --specs-dir <project>-specs --id <domain> --title "<Domain Epic Title>" --derives-from "ADR-####"
   ```

### Step 2: Overarching Architecture & Shared Brainstorm
Populate `<project>-specs/epics/ec-<domain>/brain-ec-<domain>.md` with:
- Domain scope, boundaries, and ownership responsibilities.
- Core architectural decisions, invariants, and trade-offs.
- Relative links to every child feature specification (`features/ft-<slug>/spec-ft-<slug>.md`).

### Step 3: Decompose into Cohesive Child Features via `/aico-feature`
1. Break the domain into cohesive, component-level child features (`ft-<slug>`). For future refinements, bugfixes, or incremental additions to an already-existing child feature, **extend that existing `spec-ft-*.md` and `plan-ft-*.md`** rather than spawning new micro-feature folders.
2. For each genuinely distinct new child feature, invoke **`/aico-feature` (Phase 1–3: Scaffolding & Planning)** with `epic: "ec-<domain>"` and `derives_from: ["brain-ec-<domain>"]`.

### Step 4: Human Review & Approval Gate (MANDATORY STOP)
> [!IMPORTANT]
> **Strict SDD Phase Boundary**: Once `brain-ec-*.md` and child `spec-ft-*.md` / `plan-ft-*.md` artifacts are written (`status: "Draft"`) and verified with `verify-artifacts.mjs`, the agent **MUST STOP**.
> - Output `[AICO GATE: Waiting for Confirmation]` and invoke the interactive `ask_question` tool with structured choices (`(Recommended) Approve and proceed`, adjustments, `Cancel`).
> - **DO NOT proceed to implementation** (red tests or production code) without explicit developer confirmation.

### Step 5: Cross-Feature Milestone Convergence & Execution
Only entered after developer confirmation:
- Execute child features through `/aico-feature` (Phase 2: Red `@verifies` tests → Green `@implements` code → Two-axis review).
- Verify all child specs/plans pass `verify-artifacts.mjs` and repository test/parity suites.
- Update completed artifact frontmatter statuses to `Completed` and sync via `/aico-git`.

---

## 3. Parallel Subagent Execution & Per-Task Model Routing (`invoke_subagent`)

In multi-feature epics, unblocked child features (`ft-*`) with independent seams can execute concurrently:

### Ready Frontier Inspection across Epics
```bash
node <skills-path>/scripts/aico-cli.mjs frontier --specs-dir <specs-root> --epic ec-<domain> --json
```
When two or more child features or tasks are unblocked, evaluate parallel execution via `scripts/subagent-model-router.mjs`.

### Seam Disjointness Check (REQ-004)
Before launching parallel child feature subagents, verify file and seam disjointness:
- **Disjoint Child Features**: Target separate repositories, crates, or independent modules/seams → eligible for parallel execution.
- **Overlapping Seams**: If two unblocked features touch shared files, schemas, or verification seams, the orchestrator **MUST serialize** their execution.

### Per-Task / Per-Feature Model Selection & Role Title Formatting (REQ-003, REQ-006)
Prompt the developer before launching parallel subagents:
- **Default Model (`Model: "flash"`)**: Defaults to `Model: "flash"` (**Gemini 3.8 Flash**), with `Role` tag `(3.8 Flash High)` (or effort variants `(3.8 Flash Low)`, `(3.8 Flash Medium)`).
- **High-Complexity Override (`Model: "inherit"` or `Model: "pro"`)**: For complex architectural work, pass `Model: "inherit"` (e.g., **Gemini 4 Argon High**) or `Model: "pro"`, reflecting `(4 Argon High)` in the `Role` title.
- **Explicit Role Tag Format**: Always append `<Version> <Model> <Effort>` to `Role`:
  - Default: `<Role Title> (3.8 Flash High)`
  - Complex override: `<Role Title> (4 Argon High)`

### Subagent Dispatch Protocol (REQ-002, REQ-003, REQ-006)
```json
{
  "TypeName": "self",
  "Role": "Child Feature Lead (3.8 Flash High)",
  "Model": "flash",
  "Prompt": "Execute child feature ft-<slug> from epic ec-<domain>. Strictly confine changes to designated repos and seams. Update status via aico-cli.mjs task-status."
}
```
```json
{
  "TypeName": "self",
  "Role": "Child Feature Lead (4 Argon High)",
  "Model": "inherit",
  "Prompt": "Execute child feature ft-<slug> from epic ec-<domain>. Strictly confine changes to designated repos and seams. Update status via aico-cli.mjs task-status."
}
```
- Subagents update plan tasks via `aico-cli.mjs task-status`, synchronized by atomic `.lock` files.
- The parent epic orchestrator collects reports, validates cross-feature integration seams, and runs `verify-artifacts.mjs`.

---

## Completion Criteria (Framing & Planning Phase)
- [ ] Verified no existing domain epic already owns the component.
- [ ] Epic container scaffolded at `<project>-specs/epics/ec-<domain>/features/` with `brain-ec-<domain>.md`.
- [ ] Cohesive child `ft-*` features drafted via `/aico-feature` with decoupled `order`, `aico_skills_version`, and relative links.
- [ ] `verify-artifacts.mjs` executed with zero blueprint errors on the new artifacts.
- [ ] Agent emitted `[AICO GATE: Waiting for Confirmation]` and invoked `ask_question` before modifying any code.
