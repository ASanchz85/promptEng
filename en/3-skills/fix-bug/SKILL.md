---
name: fix-bug
description: Fixes a bug from its approved diagnosis (PLAN.md), or from its TASK.md if the cause is obvious, starting with a failing regression test. Use it when asked to fix or repair a bug.
argument-hint: "[path to the TASK.md or the task folder]"
---

# Bug fix

## Input
- The task folder (`docs/tasks/<ID>-<slug>/`) with `TASK.md` and, usually, the diagnosis in `PLAN.md`.
- The "Decisions after diagnosis review" section of the `TASK.md` takes precedence over the diagnosis.
- If there is no diagnosis, fix only if the cause is obvious and contained. Otherwise, recommend using the `diagnose-bug` skill first.

## Procedure
1. Read the whole `TASK.md` and `PLAN.md`. Set the `TASK.md` status to "fixing".
2. **First write a test that reproduces the bug** and confirm that it fails for the expected reason. If it cannot be automated, explain why and describe the manual verification.
   - If you cannot get a failing test, the root cause is probably wrong: stop and report instead of fixing blindly.
3. Fix the **root cause** with the smallest sufficient change. Do not hide the symptom with silent try/catch blocks, unjustified null checks, retries or timeouts.
4. Confirm that the regression test passes.
5. Handle the other spots affected by the same cause as decided in the `TASK.md`: fix them in this task or only list them.
6. Do not take the opportunity to refactor or fix other bugs. If you find any, list them in your response.
7. Run all the repository validations (types, lint, tests and build).
8. If the bug was tracked as technical debt, delete its entry in the same change.

## Definition of done
- The regression test fails without the fix and passes with it.
- The expected behaviour is met and there are no regressions in existing tests.
- Validations pass, or the remaining failures are identified as pre-existing.

## Final response
The one required by the repository instructions, plus:
- Root cause, in 1-2 sentences.
- Regression test: path, name and result before and after the fix.
- Other spots affected by the same cause: fixed or pending.
- Already corrupted data or inconsistent states that require manual action.
