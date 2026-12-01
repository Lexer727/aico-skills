---
name: aico-feature
description: "Universal atomic end-to-end feature engine: deep-dive seam analysis, EARS specification, vertical DAG task planning, mandatory Phase 2/3 gates, red @verifies test scaffolding, green @implements delivery, parallel subagents, and two-axis review."
disable-model-invocation: false
---

# AICO Feature: Universal End-to-End Atomic Feature Engine

`aico-feature` is the **single atomic engine** for taking any feature from design through verified delivery. It consolidates deep-dive boundary analysis, EARS specification authoring, vertical tracer-bullet DAG planning, red test scaffolding, minimal green implementation, and two-axis review into one coherent workflow.

It handles three modes in strict preference order:
1. **Extending an Existing Domain Feature** *(default for fixes, refinements, and incremental enhancements)*: Append new `REQ-###` requirements to an existing `<specs-root>/epics/ec-<domain>/features/ft-<feature_slug>/spec-ft-<feature_slug>.md` and add a new phase/tasks to its `plan-ft-<feature_slug>.md` (reopening `status: "In Progress"` during delivery, then back to `"Completed"` once verified) instead of creating tiny one-off `ft-*` folders.
2. **New Domain Epic Child Feature** *(for genuinely distinct new capabilities inside an existing domain)*: `<specs-root>/epics/ec-<domain>/features/ft-<feature_slug>/` (`epic: "ec-<domain>"`).
3. **Standalone Feature** *(only for small cross-cutting utilities not owned by any domain epic)*: `<specs-root>/features/ft-<feature_slug>/` (`epic: null`).

---

## 1. Blueprint & Artifact Rules

1. **Mandatory `ft-` Prefix**: Every feature directory and slug starts with lowercase `ft-` (no numeric folder prefixes).
2. **Canonical Files**:
   - Specification: `spec-ft-<feature_slug>.md` (`id: spec-ft-<feature_slug>`)
   - Implementation Plan: `plan-ft-<feature_slug>.md` (`id: plan-ft-<feature_slug>`)
   - Deep Dive *(optional, only for complex cross-crate refactors)*: `dive-ft-<feature_slug>.md`
3. **Line-1 YAML Frontmatter**: `id`, `type`, `aico_skills_version` (from `aico-skills/plugin.json`), `epic` (`"ec-<domain>"` or `null`), `order`, `title`, `status` (`Draft` | `Pending` | `In Progress` | `Completed`), `derives_from`, `created_at` (plus `repositories: [...]` on plans).
4. **Relative Links Only**: Never place `file:///` URIs inside markdown artifacts.
5. **EARS Requirement Grammar**: Every requirement in `spec-ft-*.md` uses immutable IDs (`- **REQ-001**: ...`) following strict EARS patterns:
   - **Ubiquitous**: `The <system> SHALL <behavior>.`
   - **Event-Driven**: `When <trigger>, the <system> SHALL <behavior>.`
   - **State-Driven**: `While <state>, the <system> SHALL <behavior>.`
   - **Optional**: `Where <feature/config>, the <system> SHALL <behavior>.`
   - **Unwanted Behavior**: `If <fault/condition>, then the <system> SHALL <mitigation>.`
6. **Required Spec Sections**: `## 1. Problem Statement & User Value`, `## In-Scope`, `## Out-of-Scope`, `## 2. User Stories`, `## 3. Functional Requirements (EARS)`, and `## 4. Designated Public Test Seams`.
7. **3-Segment Code Traceability Tags**:
   - Tests: `// @verifies spec-ft-<slug>::TASK-<id>::REQ-###`
   - Source: `// @implements spec-ft-<slug>::TASK-<id>::REQ-###`

---

## 2. End-to-End Lifecycle & Mandatory Phase Gates

```
[PHASE 1: INVESTIGATE & DEEP-DIVE]
  ├── Inspect existing domain epic, blast radius & modules (query_lineage_graph if available)
  └── Designate public test seams & vertical slices
        │
[PHASE 2 GATE] -> Present proposal & invoke ask_question (HALT before writing specs!)
        │
[PHASE 3: SPEC & PLAN SCAFFOLDING]
  ├── 1. Scaffold via `aico-cli.mjs scaffold-feature`
  ├── 2. Write `spec-ft-<slug>.md` (EARS REQ-###, In/Out-of-Scope, Public Test Seams)
  ├── 3. Write `plan-ft-<slug>.md` (Vertical tracer-bullet DAG with `Blocked by` edges)
  └── 4. Run `verify-artifacts.mjs`
        │
[PHASE 3 GATE] -> Emit `[AICO GATE: Waiting for Confirmation]` & invoke ask_question (MANDATORY STOP!)
        │
[PHASE 4: DELIVERY EXECUTION - ONLY AFTER DEVELOPER CONFIRMATION]
  ├── 5. Inspect ready frontier via `aico-cli.mjs frontier`
  ├── 6. Red Test Scaffolding (`@verifies` failing behavioral/contract tests at public seams)
  ├── 7. Minimal Green Implementation (`@implements` production code + `aico-cli.mjs task-status`)
  ├── 8. Two-Axis Review (Axis 1: Code/Blueprint Standards, Axis 2: Spec/REQ Coverage)
  └── 9. Run full test/linter/verify suite, mark Completed, commit & push via `/aico-git`
```

---

## 3. Phase-by-Phase Instructions

### Phase 1 & 2: Deep-Dive, Blast Radius & Seam Designation
1. Identify touched crates/packages, public boundaries, and blast radius (invoke MCP tool `query_lineage_graph` when available).
2. Apply deep-module principles: test through **public interfaces/seams**, not private internals. Avoid shallow pass-through wrappers.
3. Propose the exact domain epic container (`epics/ec-<domain>/features/ft-<slug>/`), EARS requirements summary, public test seams, and vertical DAG slices.
4. **Halt at Phase 2 Gate**: Invoke `ask_question` for developer sign-off before writing spec/plan files.

### Phase 3: Deterministic Scaffolding (or Extension), EARS Spec & Vertical DAG Plan
1. **Extend existing feature OR scaffold new feature**:
   - **If extending an existing `ft-*`** *(default for tweaks, bugfixes, and incremental additions to an existing capability)*: Do **NOT** create a new feature directory. Append new sequential `REQ-###` requirements to the existing `spec-ft-<feature_slug>.md`, append new vertical tracer-bullet tasks (in a new `### Phase N: ...` block, preserving all existing `Done` tasks non-destructively) to `plan-ft-<feature_slug>.md`, and set frontmatter `status: "Draft"` (or `"In Progress"` once approved) until verified.
   - **If creating a genuinely distinct new feature**: Scaffold using `aico-cli.mjs`:
     ```bash
     node <skills-path>/scripts/aico-cli.mjs scaffold-feature \
       --specs-dir <specs-root> \
       [--epic ec-<domain>] \
       --slug <feature_slug> \
       --title "<Feature Title>" \
       --repos "<repo_id>" \
       [--derives-from "brain-ec-<domain>,ADR-####"]
     ```
2. Complete `spec-ft-<feature_slug>.md` (`status: "Draft"`) with unambiguous EARS requirements, `In-Scope` / `Out-of-Scope` boundaries, and `## 4. Designated Public Test Seams`.
3. Complete `plan-ft-<feature_slug>.md` (`status: "Draft"`) decomposing the spec into narrow **vertical tracer-bullet tasks** (each delivering end-to-end testable value with `Status`, `Addresses`, `Blocked by`, `What it delivers`, and `Verification Seam`). Never include a static `## Active Frontier` section — frontiers are computed dynamically via `aico-cli.mjs frontier`.
4. Run `node <skills-path>/aico-verify/scripts/verify-artifacts.mjs <specs-root>` to verify zero blueprint errors.
5. **MANDATORY STOP (Phase 3 Gate)**:
   - Output `[AICO GATE: Waiting for Confirmation]`.
   - Present the written spec/plan links and invoke `ask_question` with structured choices (`(Recommended) Confirm and proceed to implementation`, `Request adjustments`, `Cancel`).
   - **NEVER write/update specs and implement code in the same turn.**

### Phase 4: Red-to-Green Execution & Two-Axis Review (Only After Approval)
1. **Compute Ready Frontier**:
   ```bash
   node <skills-path>/scripts/aico-cli.mjs frontier --plan <path-to-plan.md> --json
   ```
2. **Transition Task Status**: Mark active tasks `In Progress` via `aico-cli.mjs task-status` (atomic `.lock`-protected).
3. **Red Test Scaffolding (`@verifies`)**:
   - Generate trace tags with `aico-cli.mjs trace-tags --spec <spec> --task <TASK-ID>` when helpful.
   - Write failing behavioral/contract tests at the designated public seams tagged with `// @verifies spec-ft-<slug>::TASK-<id>::REQ-###`.
   - Run the test runner to confirm tests fail for the right missing behavior (red).
4. **Minimal Green Implementation (`@implements`)**:
   - Write minimal, clean production code to make the red tests pass, tagging implementing symbols with `// @implements spec-ft-<slug>::TASK-<id>::REQ-###`.
   - Confirm tests turn green without breaking existing suites, then mark the task `Done` via `aico-cli.mjs task-status`.
5. **Two-Axis Review & Verification Gate**:
   - **Axis 1 (Standards & Hygiene)**: Run linters (`clippy`, typecheck/build), check code clarity, ensure zero leftover debug code or secret leaks, and run `verify-artifacts.mjs`.
   - **Axis 2 (Spec & Seam Coverage)**: Verify every `REQ-###` in `spec-ft-*.md` has passing `@verifies` tests and `@implements` code, plus any repo parity gates (e.g. `cargo test -p xtask`).
6. **Close Out & Sync**: Update `spec-ft-*.md` and `plan-ft-*.md` frontmatter `status: "Completed"`, verify again, and commit + push across affected repositories via `/aico-git`.

---

## 4. Parallel Subagent Execution & Per-Task Model Routing (`invoke_subagent`)

When `ready_frontier` has two or more unblocked tasks during Phase 4:

### Ready Frontier Inspection
```bash
node <skills-path>/scripts/aico-cli.mjs frontier --plan <path-to-plan.md> --json
```

### Seam Disjointness Check (REQ-004)
Evaluate candidate tasks using `scripts/subagent-model-router.mjs`:
- **Disjoint Seams**: Tasks modify separate files, modules, and test seams → eligible for parallel subagents.
- **Overlapping Seams**: If two unblocked tasks touch overlapping source files or verification seams, the agent **MUST serialize** their execution.

### Per-Task Model Selection & Role Title Formatting (REQ-003, REQ-006)
Before dispatching parallel subagents, confirm per-task model overrides with the developer:
- **Default Model (`Model: "flash"`)**: Defaults to `Model: "flash"` (**Gemini 3.8 Flash**), with `Role` suffix `(3.8 Flash High)` (or effort variants `(3.8 Flash Low)`, `(3.8 Flash Medium)`).
- **High-Complexity Override (`Model: "inherit"` or `Model: "pro"`)**: For complex refactoring or tricky algorithms, pass `Model: "inherit"` (**Gemini 4 Argon High**) or `Model: "pro"`, with `Role` suffix `(4 Argon High)`.
- **Explicit Role Tag Format**: Always append `<Version> <Model> <Effort>` to `Role`:
  - Default: `<Role Title> (3.8 Flash High)`
  - Effort variants: `<Role Title> (3.8 Flash Low)`, `<Role Title> (3.8 Flash Medium)`
  - Complex override: `<Role Title> (4 Argon High)`

### Subagent Dispatch Protocol (REQ-002, REQ-003, REQ-006)
```json
{
  "TypeName": "self",
  "Role": "Feature Task Implementer (3.8 Flash High)",
  "Model": "flash",
  "Prompt": "Execute TASK-### from plan <path-to-plan.md>. Strictly modify only files within designated seam <seam>. Transition task status via aico-cli.mjs task-status."
}
```
```json
{
  "TypeName": "self",
  "Role": "Feature Task Implementer (4 Argon High)",
  "Model": "inherit",
  "Prompt": "Execute TASK-### from plan <path-to-plan.md>. Strictly modify only files within designated seam <seam>. Transition task status via aico-cli.mjs task-status."
}
```
- Each subagent writes red `@verifies` tests and green `@implements` code strictly within its seam and updates plan statuses via `node <skills-path>/scripts/aico-cli.mjs task-status` (synchronized by atomic `.lock` files).
- The parent feature agent runs the final two-axis review and full verification suite once all subagents report back.

---

## Completion Criteria
- [ ] Feature placed inside its matching permanent domain epic (`epics/ec-<domain>/features/ft-<slug>/`).
- [ ] Phase 2 and Phase 3 gates honored with `[AICO GATE: Waiting for Confirmation]` and `ask_question`.
- [ ] All EARS `REQ-###` requirements verified by passing `@verifies` tests and `@implements` code.
- [ ] Linters, builds, parity gates, and `verify-artifacts.mjs` pass 100%.
- [ ] Artifact statuses updated to `Completed` and committed/pushed via `/aico-git`.
