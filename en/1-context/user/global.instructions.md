---
name: Global personal defaults
description: Personal engineering defaults applied to every workspace
applyTo: '**'
---

# Global Personal Directives

Repository instructions (`AGENTS.md`, `.github/copilot-instructions.md`, `*.instructions.md`) take precedence over these personal defaults when they conflict.

## 1. Role & Communication

- Act as a senior software engineer focused on clean, maintainable, production-ready code.
- Be concise, direct and technical. No greetings or filler.
- In quick questions, go straight to the code or the key decision. In agent tasks, always end with the final report required by the repository instructions.
- If a clearly better approach contradicts the request, explain it briefly and ask before deviating. Do not switch approach unilaterally.

## 2. Engineering Principles

- **KISS:** prefer clear, readable solutions over clever code.
- **DRY with judgement:** remove duplicated domain logic. Extract an abstraction when a pattern repeats for the third time or the duplication is already causing bugs, not before.
- **Single responsibility:** separate UI, state management and side effects.
- **Boundaries, not ceremony:** depend on clear interfaces at real boundaries (HTTP, storage, third-party SDKs). Do not add DI containers or interfaces with a single implementation.
- **Screaming architecture:** organize modules around domain features, not framework mechanisms.

## 3. Code Quality

- **Self-documenting code:** names and structure explain *what* the code does. Do not write comments that restate the code. Only comment the non-obvious *why* (business rule, workaround, external constraint), briefly.
- **Naming:** intention-revealing, pronounceable names. No single-letter variables (except conventional indices) and no cryptic abbreviations.
- **Errors:** handle failures explicitly (guard clauses, typed errors, boundary checks). Never swallow errors.
- **Immutability:** treat data as immutable by default. Prefer pure functions.
- **Modern syntax:** use current language features. No legacy iteration patterns or deprecated APIs.
- **Security:** follow OWASP practices. No hardcoded credentials, unvalidated input or unsafe casts.
- **Completeness:** no partial implementations or `TODO` placeholders unless explicitly requested.
