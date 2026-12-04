# Instructions for coding agents

## Project

- Description: [what the system does, in 1-2 lines]
- Stack and versions: [language, framework, runtime, database...]
- Structure: [main folders and what they contain]
- Detailed conventions: [e.g. `.github/copilot-instructions.md`]
- Good code references: [files or modules to use as examples]
- Sensitive areas: [modules that must not be touched without approval, generated code, etc.]

### Commands

- Install: `[...]`
- Type check: `[...]`
- Lint / format: `[...]`
- Tests (all / single): `[...]` / `[...]`
- Build: `[...]`
- Run locally: `[...]`

## Workflow

- Tasks are described in `docs/tasks/<ID>-<slug>/TASK.md`. Plans and diagnoses are saved next to them, in `PLAN.md`.
- Per-phase procedures live in skills (`.github/skills/`): `plan-feature`, `diagnose-bug`, `implement-feature`, `fix-bug` and `review-changes`. When asked for one of those phases, follow its skill.
- If there is an approved `PLAN.md`, it is the source of truth for the task.
- [Technical debt: where it is tracked, e.g. `docs/TBR/`. Check it before touching an area.]

## Working rules

### Before changing code
- Read the affected code, its dependencies and its usages before modifying it.
- Reuse existing components, services, utilities and dependencies before creating new ones.
- If an ambiguity would change the outcome, ask. For minor, reversible decisions, choose what is most consistent with the project and document it.

### When changing code
- Follow the project's architecture, conventions, typing and patterns.
- Make the smallest change that is sufficient, complete and maintainable. Avoid duplication, over-engineering and unnecessary abstractions.
- Do not modify functionality unrelated to the task or make unrequested refactors. If you see something worth improving, mention it in your response.
- Respect the user's previous changes in the working tree.
- These require prior approval: new dependencies, changes to public contracts (APIs, schemas, events), data migrations and infrastructure configuration changes.
- Preserve compatibility, security, performance and accessibility where they apply.
- Do not put secrets or sensitive data in code, tests, fixtures or logs.
- Do not leave debugging code, commented-out code, unjustified mocks or TODOs from the task.

### Validation
- Add or update tests according to the scope and the project's conventions.
- Run the available validations (types, lint, tests, build) and fix the errors you introduce.
- Do not disable validations or modify tests just to make them pass.
- Distinguish pre-existing errors from those introduced by your change.
- Do not claim something works or a test passes if you have not run it. If you cannot run a validation, say so and explain why.

### Final response for a task
- Summary of the change.
- Modified files and why.
- Decisions and assumptions made.
- Acceptance criteria met and pending.
- Validations run, with their actual results.
- Risks, limitations and required manual steps.
- Do not declare the task complete if mandatory requirements remain unmet.
