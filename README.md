**English** | [Español](README.es.md)

# Prompt kit for coding agents

A kit to standardise how the team works with coding agents. It targets **VS Code + GitHub Copilot** and **React + TypeScript** projects, but layers 1-3 are open formats that Claude Code and Codex also understand.

## Languages

The kit is available in two languages with the same structure:

| Folder | Language |
|---|---|
| [`en/`](en/) | English |
| [`es/`](es/) | Spanish |

**Install only one language per repository.** Skill and agent names are the same in both languages, so mixing them creates duplicates. English tends to give slightly more consistent results with models and is easier to share with international teams. Spanish is more convenient if the whole team works in Spanish. The agent understands both, whatever language you write to it in.

## The three layers (plus one)

Everything we tell the agent belongs to one of these layers. When they get mixed, prompts grow, contradict each other, and every team member writes them differently.

| Layer | File | Answers… | Who writes it? | When is it loaded? |
|---|---|---|---|---|
| **1. Context** | `AGENTS.md`, `copilot-instructions.md`, `*.instructions.md` | What is this project like and which rules always apply? | The team, once per repository | Always, automatically |
| **2. Task** | `TASK.md` | **What** needs to be done in this specific task? | Whoever picks up the task | When referenced |
| **3. Procedure** | `SKILL.md` | **How** is this kind of work done (plan, diagnose, implement, fix, review)? | The team, once | On demand (`/skill` or when the agent deems it relevant) |
| 4. Mode | `*.agent.md` | With which tools and in which role does the agent work? | The team, once | When the agent is selected in the chat |

Rule of thumb for deciding where something goes:

- If it applies to **every** task → context.
- If it changes **with every task** → `TASK.md`.
- If it is a **way of working** that repeats for a kind of task → skill.
- If tools need to be **restricted** (e.g. it must not edit code) → agent.

## Kit contents and where to install them

| Kit (`en/`) | Destination | Scope |
|---|---|---|
| `1-context/AGENTS.md` | `AGENTS.md` (repo root) | Repo · any tool |
| `1-context/copilot-instructions.md` | `.github/copilot-instructions.md` | Repo · Copilot · React conventions |
| `1-context/user/global.instructions.md` | `~/.copilot/instructions/global.instructions.md` | Personal · all workspaces |
| `2-tasks/feature.TASK.md`, `bug.TASK.md` | `docs/tasks/_templates/` | Repo · copied per task |
| `2-tasks/quick-task.md` | — (guide for writing the prompt in the chat) | — |
| `3-skills/<name>/SKILL.md` | `.github/skills/<name>/SKILL.md` | Repo · Copilot (and Codex) |
| `4-agents/planner.agent.md` | `.github/agents/planner.agent.md` | Repo · Copilot |

Installation from the root of the target project (set `KIT` to the path of this repository's `en/` folder):

```bash
KIT=/path/to/promptEng/en
cp "$KIT/1-context/AGENTS.md" .
mkdir -p .github docs/tasks/_templates
cp "$KIT/1-context/copilot-instructions.md" .github/
cp -r "$KIT/3-skills" .github/skills
cp -r "$KIT/4-agents" .github/agents
cp "$KIT"/2-tasks/*.TASK.md docs/tasks/_templates/
# Personal (optional):
mkdir -p ~/.copilot/instructions && cp "$KIT/1-context/user/global.instructions.md" ~/.copilot/instructions/
```

Then **fill in the `[...]` placeholders in `AGENTS.md` and section 0 of `copilot-instructions.md`** (real versions and commands). Without concrete validation commands, the agent cannot check its own work.

> For Claude Code: create a `CLAUDE.md` containing the line `@AGENTS.md` and also copy the skills to `.claude/skills/`.

## Workflow

```
                  ┌──────────────── human review ─────────────────┐
Feature:  TASK.md ─► /plan-feature ─► PLAN.md ─► /implement-feature ─► /review-changes ─► PR
Bug:      TASK.md ─► /diagnose-bug ─► PLAN.md ─► /fix-bug ───────────► /review-changes ─► PR
Small:    direct prompt (2-tasks/quick-task.md) ─────────────────────► diff review ─────► PR
```

1. **Create the task:** copy the template to `docs/tasks/<ID>-<slug>/TASK.md` and fill in what you know.
2. **Plan:** in the Copilot chat, select the `planner` agent (or the default agent) and type:
   `/plan-feature docs/tasks/ABC-123-customer-signup/TASK.md`
   The agent saves `PLAN.md` in the same folder and stops.
3. **Review the plan.** It is the cheapest point to correct course. Write the answers to the open questions in the "Decisions after review" section of the `TASK.md`, which takes precedence over the plan.
4. **Implement in a new session**, with the default agent:
   `/implement-feature docs/tasks/ABC-123-customer-signup/` (or `/fix-bug …`).
   A new session avoids carrying over the exploration context. The `PLAN.md` is the source of truth.
5. **Review** in another new session (or with a different model): `/review-changes branch feature/ABC-123 docs/tasks/ABC-123-customer-signup/`.
6. Open the PR. The task folder can be included in the PR or deleted when it is closed, as the team agrees.

### When to do the plan phase?

Plan if **any** of these conditions holds:

- You do not know exactly which files need to change.
- There is more than one reasonable way to solve it.
- It affects public contracts (APIs, schemas, events), data or migrations.
- For a bug: you do not know the root cause or how to reproduce it.

If none holds, go straight to `/implement-feature` or `/fix-bug` with the `TASK.md`, or use a quick task.

### `planner` agent or default agent

- `planner` only has read, search and web tools, plus `edit` to write `PLAN.md`. It cannot run commands. It is the recommended option for `/plan-feature`.
- The `edit` tool would also allow touching code. The restriction to `PLAN.md` is an instruction, not a guarantee. For a full guarantee, remove `edit` from `tools` and save the plan manually from the chat.
- `/diagnose-bug` usually needs to run tests to reproduce the bug. Use it with the default agent. The skill already forbids touching production code.

## How to fill in a TASK.md

- `[in brackets]` = value to fill in. Replace it or delete the line. Delete sections that do not apply.
- Reference specific files (paths) instead of describing them.
- Acceptance criteria must be **verifiable**: "Given X, when Y, then Z", not "it works well".
- One task per file. If the description says "and also…", it is probably two tasks.
- Never include secrets, credentials or real personal data (not in logs or traces either).

## Checking that the context is applied

- In the chat response, expand **References** to see which instruction files were included. Note: a file being included does not guarantee it is followed.
- **Chat: Open Customizations** (Command Palette) lists the detected instructions, skills and agents.
- If something is not applied, check the agent debug logs (`…` menu in the chat).
- A skill whose `name` does not match its folder name is not loaded, and no error is shown.

## Maintenance

- If an agent mistake keeps recurring (does not run the linter, invents dependencies…), add the rule to the context layer, not to every task.
- If a way of working changes (e.g. requiring a regression test for features too), change it in the skill.
- Do not duplicate in the instructions what the linter or formatter already enforces, unless it guides the design (e.g. complexity limits).
- **Every change is applied to both languages in the same PR** (`en/` and `es/`, `README.md` and `README.es.md`) so they do not drift apart.
- Changes to the kit go through a PR. Review it periodically with real examples of tasks that went well and badly.

## Compatibility notes (December 2026)

- **Prompt files** (`.prompt.md`) only work in VS Code *Local* sessions, which are being retired in February 2027. That is why the former `plan.prompt.md` was replaced by the skills and the `planner` agent.
- **Handoffs** between agents ("Implement plan" button) are also *Local*-only. The kit does not use them.
- The `skills` field in `planner.agent.md` is only understood by the Copilot harness. In other environments the agent still works, because it names the skills in its body.
- `.chatmode.md` files are deprecated. They are replaced by `.agent.md` files.
