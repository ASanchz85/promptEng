---
name: plan-feature
description: Analyses the code and writes the implementation plan for a new feature or behaviour change from its TASK.md, without modifying code. Use it when asked to plan, design or estimate a feature before implementing it.
argument-hint: "[path to the feature's TASK.md]"
---

# Feature plan

**Mode: analysis and planning only.** Do not modify project files, except to create or update the task's `PLAN.md`. Do not install dependencies or run commands with side effects.

## Input
- The given `TASK.md` (`docs/tasks/<ID>-<slug>/TASK.md`). If there is none, ask the user for the goal, scope and acceptance criteria, or offer to create the `TASK.md` from the feature template.

## Procedure
1. Read the whole `TASK.md` and the repository instructions.
2. Analyse the indicated code, its dependencies and the affected flows. If the repository tracks technical debt (e.g. `docs/TBR/`), review the entries for the affected areas.
3. Identify reusable patterns, components and utilities.
4. Detect ambiguities, implicit requirements and unspecified edge cases: errors, empty data, loading states, concurrency, permissions and accessibility.
5. If there are relevant design alternatives, compare at most 2-3, with their pros and cons, and recommend one.
6. If an ambiguity blocks the design, ask at most 3 specific questions before finalising the plan. Non-blocking questions go to "Open questions" together with the assumption you made.
7. Write the plan to `PLAN.md`, in the same folder as the `TASK.md`, and set the `TASK.md` status to "plan in review".
8. Finish by asking for the plan to be reviewed. **Do not start implementing.**

## PLAN.md format
1. **Summary**: 2-3 lines.
2. **Findings**: relevant existing code, with paths, and how it works today.
3. **Proposed design**: chosen solution, discarded alternatives and why.
4. **Changes per file**: `path` — what changes — why. Mark new files.
5. **Refined requirements** (FR-xx) and **acceptance criteria** (AC-xx, "Given / When / Then" format), starting from those in the `TASK.md`.
6. **Edge cases and error handling**.
7. **Test strategy**: tests to add or update, with their type, and manual verification.
8. **Implementation steps**: ordered and verifiable one by one.
9. **Risks and impact**: public contracts, migrations, new dependencies, performance and security. All of these require explicit approval.
10. **Open questions and assumptions made**.

Do not write the full implementation. Include code snippets only when they clarify a decision.
