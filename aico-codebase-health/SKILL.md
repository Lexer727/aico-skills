---
name: aico-codebase-health
description: "Scan the codebase for structural friction and shallow modules using Kùzu graph metrics, applying deep-module design principles and presenting visual deepening refactoring candidates in an HTML report."
disable-model-invocation: true
---

# AICO Codebase Health: Deep Modules, Seams & Graph-Assisted Refactoring

Surface structural friction, shallow pass-through modules, and tangled dependencies across the codebase. Present visual refactoring candidates that deepen modules, increase caller leverage, and improve testability at public seams.

---

## 1. Deep-Module Design Vocabulary & Principles

Design **deep modules**: significant behavior behind a compact interface, located at an agreed public seam, and tested through that interface.

### Canonical Vocabulary
- **Module**: Anything with an interface and an implementation (function, class, crate, package, or vertical slice).
- **Interface**: Everything a caller must know to use the module correctly: types, invariants, ordering constraints, error modes, configuration, and performance characteristics.
- **Depth**: Leverage at the interface. A **deep** module hides substantial complexity behind a small interface; a **shallow** module has an interface nearly as complex as its implementation.
- **Seam** *(Michael Feathers)*: A place where you can observe or alter behavior without editing inside that module; the location where a public interface and its tests meet.
- **Adapter**: A concrete implementation satisfying an interface at a seam (e.g., SQLite adapter, in-memory fake).
- **Leverage & Locality**: One deep implementation pays back across $N$ callers and $M$ tests; fix once, fixed everywhere.

### Core Principles
1. **The interface is the test surface**: Callers and tests cross the same public seam. If tests reach inside to mock internal collaborators or inspect private state, the seam is misplaced.
2. **The deletion test**: *"If this module were deleted, would complexity vanish (shallow pass-through) or scatter across callers (real deep module)?"*
3. **One adapter = hypothetical seam; two adapters = real seam**: Avoid premature abstraction layers unless multiple implementations or a verified testing seam require it.
4. **Design-It-Twice**: For critical interfaces or schemas, sketch at least two contrasting designs (e.g., minimal declarative input vs. composable pipeline) and compare interface surface area, seam clarity, and caller leverage.

---

## 2. Health Audit Process

### Step 1: Kùzu Graph Structural Scan
Run graph queries (or static dependency inspection) to detect architectural smells:

```cypher
// 1. High Coupling / Shotgun Surgery Candidates (High fan-out)
MATCH (m:Module)-[r:IMPORTS|CALLS]->(target:Module)
WITH m, count(r) AS outgoing_edges
WHERE outgoing_edges > 10
RETURN m.name, outgoing_edges ORDER BY outgoing_edges DESC;

// 2. Circular Module Dependencies
MATCH (a:Module)-[:IMPORTS]->(b:Module)-[:IMPORTS]->(a:Module)
RETURN a.name, b.name;

// 3. Shallow Modules (High interface surface, low internal complexity)
MATCH (m:Module)-[:EXPOSES]->(s:CodeSymbol)
WITH m, count(s) AS symbol_count
WHERE symbol_count > 8 AND m.line_count < 100
RETURN m.name, symbol_count, m.line_count;
```

### Step 2: Apply the Deletion Test & Rank Candidates
Evaluate each candidate against the deletion test and rank by leverage (`Strong`, `Worth Exploring`, `Speculative`).

### Step 3: Generate Visual HTML Report
Write a self-contained HTML file to the OS temp directory (`architecture-report-<timestamp>.html`) using Tailwind CSS and Mermaid diagrams (see [`HTML-REPORT.md`](HTML-REPORT.md)) showing Module & Files, Structural Friction, Proposed Deepening Solution, Before/After Mermaid diagram, and Recommendation Strength.

### Step 4: Interactive Grilling & Handoff
Invoke `ask_question` to select which candidate to pursue, grill the target interface using the Design-It-Twice pattern, and hand off to **`/aico-feature`** under the matching domain epic.

---

## Completion Criteria
- [ ] Structural scan completed across graph / module boundaries.
- [ ] Visual HTML report generated with concrete deepening candidates.
- [ ] Selected candidate grilled and routed to `/aico-feature` under its domain epic.
