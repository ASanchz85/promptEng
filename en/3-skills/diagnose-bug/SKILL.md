---
name: diagnose-bug
description: Reproduces a bug, identifies its root cause with evidence and proposes a fix and a regression test, without modifying production code. Use it when asked to investigate or diagnose a bug, especially if the cause is not obvious or the bug is intermittent.
argument-hint: "[path to the bug's TASK.md]"
---

# Bug diagnosis

**Mode: diagnosis only.** Do not modify production code. You may read, search, run tests and read-only commands, and create temporary tests or scripts to reproduce the bug. If you create any, list them in the diagnosis.

## Input
- The given `TASK.md` (`docs/tasks/<ID>-<slug>/TASK.md`). If there is none, ask the user for the symptom, the expected behaviour, the steps to reproduce and the evidence (error, stack trace, logs).

## Procedure
1. Read the whole `TASK.md`, including what has already been ruled out.
2. Reproduce the bug with a test, a script or specific steps. If you cannot, say so, explain what you tried and what information is missing. Do not continue with a speculative diagnosis without warning.
3. Follow the flow from the entry point to the failure.
4. Identify the **root cause**, not just the symptom, and back it with evidence. Separate what is verified from what is assumed.
5. Look for other places in the code affected by the same cause. Check whether the bug is already tracked as technical debt (e.g. `docs/TBR/`).
6. Propose a fix. **Do not apply it.**
7. Write the diagnosis to `PLAN.md`, in the same folder as the `TASK.md`, set the `TASK.md` status to "diagnosis in review" and ask for a review.

## PLAN.md format
1. **Summary**: 2-3 lines.
2. **Reproduction**: command, test or steps, and the result obtained.
3. **Root cause**: explanation, location (`file:line`), evidence and confidence level (high / medium / low).
4. **Impact**: affected features, data or users. State whether any data needs repairing.
5. **Proposed fix**: changes per file and why. Where relevant, compare a minimal fix with a structural fix.
6. **Regression test**: which test must fail before the fix and pass after it.
7. **Risks and side effects** of the fix.
8. **Open questions** and temporary files created.
