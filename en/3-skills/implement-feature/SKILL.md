---
name: implement-feature
description: Implements a feature following its approved PLAN.md (or its TASK.md if it is small and well defined), with tests and validations. Use it when asked to implement a feature or carry out an approved plan.
argument-hint: "[path to the TASK.md or the task folder] [plan steps, optional]"
---

# Feature implementation

## Input
- The task folder (`docs/tasks/<ID>-<slug>/`) with `TASK.md` and, usually, `PLAN.md`.
- The source of truth is the `PLAN.md`, plus the "Decisions after plan review" section of the `TASK.md`, which takes precedence over the plan.
- If there is no `PLAN.md`, implement from the `TASK.md` only if the scope is small and the acceptance criteria are clear. Otherwise, recommend using the `plan-feature` skill first.
- If the user specifies which plan steps to implement, limit yourself to those.

## Procedure
1. Read the whole `TASK.md` and `PLAN.md` before touching code. Set the `TASK.md` status to "in progress".
2. Follow the plan. If you find it is wrong or incomplete in a relevant way, **stop and explain** before deviating. Minor, reversible deviations are applied and documented.
3. Work through the plan steps and validate each one (types and affected tests) before the next.
4. Add or update tests that cover the acceptance criteria, following the repository's conventions.
5. Review the final diff: no changes unrelated to the task, dead code, debug logs or pending TODOs.
6. Run all the repository validations (types, lint, tests and build) and fix the errors you introduced.
7. If you resolved tracked technical debt, delete its entry in the same change.

## Definition of done
- All acceptance criteria are met and, where feasible, covered by tests.
- Validations pass, or the remaining failures are identified as pre-existing.
- Affected existing behaviour still works as before.

## Final response
The one required by the repository instructions, plus:
- Status of each acceptance criterion: met / pending / not verifiable.
- Deviations from the plan and why.
- Pending plan steps, if any.
