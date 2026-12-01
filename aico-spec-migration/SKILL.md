---
name: aico-spec-migration
description: "Audit, normalize, consolidate, and upgrade AICO repositories to canonical blueprint standards (governed by plugin.json). Enforces permanent domain-epic taxonomy, feature consolidation with deterministic codebase @implements/@verifies relinking, relative links, and vertical DAG plans."
disable-model-invocation: false
---

# AICO Spec Migration: Blueprint Modernization & Domain-Epic Consolidation

Upgrade legacy AICO specifications, plans, brainstorms, and ADRs to the canonical **Blueprint Standard** (governed by `plugin.json`) **and** reorganize fragmented, request-scoped epics into clean, permanent **domain/component epics** with lossless codebase relinking.

Use `/aico-spec-migration` when:
1. Upgrading an older specs repo to the current Blueprint version (`aico_skills_version`).
2. Reorganizing a cluttered specs repo (many prompt-scoped or overlapping `ec-*` / `ft-*` artifacts) into durable domain epics and consolidated component features while preserving 100% traceability across codebases.

---

## 1. Target Blueprint & Domain-Epic Rules

Every migrated artifact must comply with these mandatory rules:

### Rule 1: Universal Line-1 YAML Frontmatter with Decoupled Ordering
```yaml
---
id: <artifact-id>
type: <spec|plan|brainstorm|deep_dive|adr>
aico_skills_version: "{aico_skills_version}" # Read dynamically from aico-skills/plugin.json
epic: "ec-<domain>" # or null for standalone features / system ADRs
order: 1            # Integer sequence for UI and roadmap sorting
title: "<Title>"
status: <Draft|Pending|In Progress|Completed>
derives_from: [<Upstream IDs>]
created_at: "<ISO-8601 Timestamp>"
---
```

### Rule 2: Permanent Domain-Epic & Cohesive Feature Naming
- **Domain Epics**: `epics/ec-<domain>/` representing durable architectural components (e.g. `ec-foundation`, `ec-addons-and-streams`, `ec-desktop-ui`), **never** numeric prefixes (`001-*`) or prompt-scoped grab-bags (`ec-feature-a-bugfix-b-and-polish`).
- **Epic Brainstorm**: `brain-ec-<domain>.md` linking relatively to all child feature specs.
- **Child Features**: `epics/ec-<domain>/features/ft-<feature_slug>/` with `spec-ft-<feature_slug>.md` and `plan-ft-<feature_slug>.md`.
- **Standalone Features**: `<specs-root>/features/ft-<feature_slug>/` (`epic: null`), reserved only for small cross-cutting utilities.
- **Lowercase Everywhere**: All epic IDs, feature slugs, filenames, and frontmatter IDs must be strictly lowercase.

### Rule 3: Strict Relative Linking & Single Source of Truth
- All markdown links must use portable relative paths (`../../adr/...`, `features/ft-.../spec-ft-....md`). Never use `file:///` URIs.
- Never duplicate frontmatter fields (`ID`, `Status`, `Derives From`, `Title`) in the markdown body.

### Rule 4: Vertical Tracer-Bullet DAGs & Dynamic Frontiers
- Plans use structured 6-state task records (`Pending`, `In Progress`, `Done`, `Blocked`, `Skipped/Canceled`, `Rewritten`) with explicit `Addresses`, `Blocked by`, `What it delivers`, and `Verification Seam`.
- Never include static `## Active Frontier` sections; consolidate amendments under a single `## 3. Amendment Log`.

---

## 2. Mode A — Blueprint Modernization Sequence

1. **Directory & Filename Normalization**: Rename numeric folders (`epics/001-*` -> `epics/ec-*`, `specs/` -> `features/`, add `ft-` prefixes).
2. **Frontmatter Injection & Version Bump**: Add Line-1 YAML frontmatter with `aico_skills_version` matching `plugin.json` and remove redundant body metadata.
3. **Relative Link Audit**: Convert absolute or broken links to portable relative paths.
4. **Plan DAG Cleanup**: Convert flat checklists to 6-state vertical tasks and strip static `## Active Frontier` sections.
5. **Verification**: Run `verify-artifacts.mjs` until 0 errors and 0 warnings.

---

## 3. Mode B — Domain-Epic Consolidation & Codebase Relinking

When reorganizing a fragmented specs repository into permanent domain epics (and optionally merging overlapping incremental `ft-*` features):

### Step 1: Isolate on a Dedicated Branch
Create a rework branch (e.g., `rework/domain-epics`) across both the `specs` repository and every linked `codebase` repository so `main` stays untouched for review.

### Step 2: Complete Inventory & Lossless Mapping Table
1. Inventory **100%** of existing `spec-ft-*.md` files in `<specs-root>` AND **100%** of unique `spec-ft-*` IDs referenced in `@implements` / `@verifies` annotations across linked codebases.
2. Construct an explicit JSON mapping table assigning every legacy feature to its target `(ec-<domain>, ft-<consolidated_slug>)` and validate:
   - `missing.length === 0` (zero dropped legacy features)
   - `duplicates.length === 0` (no ambiguous double-mappings)
3. **Halt at Phase 2/3 Gate**: Present the complete consolidation map to the developer via `ask_question` and obtain confirmation before running the migration.

### Step 3: Deterministic Spec & Plan Consolidation
Use a repeatable script (never error-prone manual copy/paste) driven by the approved mapping JSON to:
1. Merge each legacy feature group into a clean consolidated `spec-ft-<slug>.md` and `plan-ft-<slug>.md`, preserving **every EARS requirement** under grouped provenance headings and assigning deterministic sequential `REQ-001..REQ-NNN` and `TASK-*` IDs.
2. Record an exact rewrite lookup table:
   - `(old_spec_id, old_req_id) -> (new_spec_id, new_req_id)`
   - `(old_spec_id, old_task_id) -> (new_spec_id, new_task_id)`
3. Regenerate `brain-ec-<domain>.md` for every target domain epic and update `<specs-root>/README.md` with relative links.
4. Delete obsolete fragmented epic/feature folders once targets are written.

### Step 4: Bulk Codebase Annotation Relinking
Run the deterministic relinker against every linked codebase repository:
1. Rewrite all `@implements` and `@verifies` tags (3-segment `spec-ft-*::TASK-*::REQ-*` and bare `spec-ft-*`) using the exact lookup table from Step 3.
2. Deduplicate consecutive identical annotation lines created when merged legacy tasks collapse onto the same requirement.
3. Update prose `ec-*` / `spec-ft-*` references in comments, ADRs, and docs.
4. Assert **zero** dangling legacy `spec-ft-*` IDs remain in `@implements`/`@verifies` tags.

### Step 5: Full Verification Gate
Confirm 100% pass across all verification seams before committing and pushing the rework branch:
- `node <skills-path>/aico-verify/scripts/verify-artifacts.mjs <specs-root>` (`0` errors, `0` warnings)
- Repository parity gates (e.g., `cargo test -p xtask` / `parity_gate_test`)
- Full workspace linters, builds, and unit/integration test suites.

---

## Completion Criteria
- [ ] All legacy features mapped 100% with zero orphans or lost EARS requirements.
- [ ] All `brain-ec-*`, `spec-ft-*`, `plan-ft-*`, and `README.md` artifacts conform to Blueprint v0.1.2 with relative links.
- [ ] All `@implements` and `@verifies` annotations in linked codebases relinked with zero broken IDs.
- [ ] `verify-artifacts.mjs`, parity gates, linters, and test suites pass 100%.
