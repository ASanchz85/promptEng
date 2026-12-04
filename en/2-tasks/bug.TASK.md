<!--
Task template: BUG. Copy to docs/tasks/<ID>-<slug>/TASK.md
- The quality of the diagnosis depends on the evidence: paste the full stack trace and
  logs (without sensitive data) instead of summarising them.
- State what has already been ruled out so the agent does not repeat the work.
- Delete this comment once filled in.
-->

# [ID] [Short bug title]

- Type: bug
- Ticket: [link]
- Severity: [blocker / high / medium / low]
- Status: draft | diagnosis in review | diagnosis approved | fixing | done

## Description
- Symptom: [what happens]
- Expected behaviour: [what should happen]
- Steps to reproduce:
  1. [...]
  2. [...]
- Frequency: [always / intermittent / only when...]
- Environment: [production / staging / local, version, browser, OS]
- Since when: [version, deployment or commit, if known]

## Evidence
- Error / stack trace:
  ```
  [...]
  ```
- Relevant logs: [...]
- Sample data, request IDs, screenshots: [anonymised]

## Context
- Suspected areas: [paths]
- Hypotheses and what has already been ruled out: [...]
- Related recent changes: [PR, commit]

## Fix constraints
- [e.g. hotfix: minimal change; keep compatibility with existing data]

## Decisions after diagnosis review
<!-- Filled in when reviewing PLAN.md: chosen fix and what to do with other affected spots. -->
- Chosen fix: [minimal fix / structural fix]
- Other spots affected by the same cause: [fix in this task / separate task]
