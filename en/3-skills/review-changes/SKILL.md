---
name: review-changes
description: Reviews the changes in a branch, PR or the working tree against their TASK.md/PLAN.md and returns concrete findings ordered by severity, without modifying files. Use it before opening or approving a PR.
argument-hint: "[branch, PR or 'local changes'] [task folder, optional]"
---

# Change review

**Mode: review only.** Do not modify files.

> For a less biased review, run it in a new session or with a different model from the one that implemented the change.

## Input
- The changes to review: branch against the main branch, PR, commits or working tree diff.
- The task folder (`TASK.md` and `PLAN.md`), if there is one. Without it, ask the user for the goal and the acceptance criteria.

## What to check
1. **Correctness**: does the change do what the task and the plan require? Are edge cases and errors covered?
2. **Scope**: are there changes unrelated to the task, unrequested refactors or unnecessary files?
3. **Tests**: do they cover the acceptance criteria? Would they fail without the change? Has any test been weakened or disabled?
4. **Consistency with the project**: repository conventions and architecture, reuse of existing code, duplication.
5. **Risks**: security, sensitive data, performance, accessibility, compatibility, public contracts and migrations.
6. **Leftovers**: debugging code, commented-out code, TODOs, unjustified mocks and lint suppressions.

## Output format
Findings ordered by severity. For each one:
- Severity: blocker / major / minor.
- Location: `file:line`.
- Problem and the concrete scenario in which it fails.
- Suggested fix.

Finish with the status of each acceptance criterion and a verdict: ready for PR / changes required.
If you find no relevant problems, say so. Do not pad the list with style suggestions that the linter already enforces.
