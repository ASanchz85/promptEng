# Project Instructions: React + TypeScript

## 0. Stack & Commands

- Versions: React [19.x], TypeScript [5.x], Vite [x], TanStack Query [5.x], Vitest [x]
- Type check: `[npm run typecheck]`
- Lint (with autofix): `[npm run lint]` / `[npm run lint -- --fix]`
- Tests (all / single file): `[npm test]` / `[npm test -- path/to/File.test.tsx]`
- Build: `[npm run build]`
- Run these before declaring a change done. Report real results, never assumed ones.

## 1. Modular Screaming Architecture

- Organize code by **domain features** (Screaming Architecture). Folder structure must express business capabilities, not technical roles. No root-level technical buckets like `/components`, `/services` or `/helpers`.
- **Pragmatic shared infrastructure:** cross-cutting technical concerns (HTTP client, third-party library setup, global hooks, design system) live in `src/shared/`. Do not create abstraction layers or dependency-injection providers around standard frontend tools (Axios, TanStack Query).

### Directory Structure

```plaintext
src/
  app/               # Application entrypoints, global router, top-level providers
  features/          # Domain modules (business capabilities)
    <feature-name>/
      api/           # API calls, queries and mutations for this feature
      components/    # UI components bound to this feature's domain
      hooks/         # Business logic and state hooks for this feature
      routes/        # Screen/page entry points for this feature
      types/         # Feature-specific DTOs and domain types
      utils/         # Domain-specific helpers
      index.ts       # Barrel file: the feature's only public API
  shared/            # Cross-cutting, domain-agnostic reusables
    api/             # Base HTTP client, interceptors, fetchers
    lib/             # Configured third-party SDKs (e.g. QueryClient)
    ui/              # Pure design system components (Button, Modal, Input)
    hooks/           # Low-level reusable hooks
    utils/           # Pure, framework-agnostic utilities
    types/           # Shared primitive types and global DTOs
```

### Architectural Rules & Isolation

- **Feature encapsulation:** a feature MUST NOT import another feature's internals (e.g. `@/features/billing/components/Foo`). Consume other features only through their `index.ts`. Enforced by eslint (`eslint-plugin-boundaries` / `import/no-restricted-paths`).
- **Dependency flow:** imports flow downwards only: `app` → `features` → `shared`.
  - `shared/` MUST NEVER import from `features/` or `app/`.
  - `features/` may import from `shared/` and from other features via their `index.ts`.
- **Absolute imports only:** always import with the `@/` alias (`@/shared/ui/Button/Button`, `@/features/billing`), including same-folder files, re-exports (`export … from`), `import()` and `vi.mock()` paths. Translation JSON files in `public/locales` use the `@locales/` alias (`@locales/en/common.json`). Never use `./` or `../`. Enforced by `no-relative-import-paths` and `no-restricted-syntax` in `eslint.config.js`; `eslint --fix` rewrites plain imports. Do not add suppressions for these rules.

## 2. Naming

- Folders: `kebab-case` (`features/user-profile/components`).
- `PascalCase.tsx`: React components only (`UserProfileCard.tsx`).
- `camelCase.ts`: hooks, utilities, API files and types (`useUserSession.ts`, `formatCurrency.ts`).
- Exception: a hook that returns JSX uses `camelCase.tsx`. The extension follows the content.
- Use named exports for components, hooks and utilities. No default exports.

## 3. Code Style

- No semicolons at the end of statements unless syntactically required.
- Never `import React from 'react'` (modern JSX transform). Import what you use: `import { useState } from 'react'`, `import type { ReactNode } from 'react'`.
- Prefer modern methods (`flatMap`, `find`, `Object.hasOwn`, `replaceAll`) and `for...of` or array pipelines over `for...in` and `forEach` (`eslint-plugin-unicorn`).
- Use early returns and guard clauses instead of nested `if` statements.

## 4. TypeScript

- Never use `any`. Avoid type assertions (`as`): narrow with type guards, `satisfies` or schema validation at boundaries. `as const` is allowed.
- `interface` for object shapes (props, DTOs, domain models); build larger contracts by extending small interfaces. `type` for what an interface cannot express: unions, discriminated unions, tuples, primitive aliases, mapped/conditional types.
- No TypeScript `namespace` (`@typescript-eslint/no-namespace`). Co-locate related interfaces as plain, suffixed interfaces in the same file.
- Never use `React.FC` / `React.FunctionComponent`. Declare a props interface and mark the whole props object `Readonly<…>` in the signature (not individual fields):

```tsx
interface UserProfileIdentifier {
  userId: string
}

interface UserProfileCardProps extends UserProfileIdentifier {
  onProfileUpdate: () => void
}

export function UserProfileCard({
  userId,
  onProfileUpdate
}: Readonly<UserProfileCardProps>) {
  // Implementation
}
```

## 5. React

- Keep components presentational. Move state orchestration and side effects into custom hooks (`use*.ts`).
- Never mutate state. Use pure functional updates.
- Prefer composition and explicit props over premature React Context.
- **Remote state:** use TanStack Query, not ad-hoc `useEffect` + `useState` fetching. Query and mutation hooks live in each feature's `api/` folder.
- Do not use `useEffect` for derived state or for reacting to user events. Compute during render or handle it in the event handler.
- [React 19+] Pass `ref` as a regular prop; do not use `forwardRef`.
- [If React Compiler is enabled] Do not add `useMemo`/`useCallback`/`memo` by default; only with a measured reason.
- **Accessibility:** semantic HTML first, ARIA only when needed (`eslint-plugin-jsx-a11y`).
- **Size and complexity limits (ESLint errors):** per function, at most 50 lines (100 in `.tsx` components; without blanks/comments), 20 statements, 4 parameters, cyclomatic complexity 10, cognitive complexity 15, block nesting depth 3 and callback nesting 3. Split into smaller functions, hooks or components. Test files are exempt.
- **Code smells (`sonarjs/recommended`, errors):** no nested ternaries, props always `Readonly<…>`, no deprecated APIs, no `===` between decimals, no nested template literals, no new `TODO`/`FIXME` comments.
- **Zero suppressions:** the project has no violations and no suppressions. Never add `eslint-disable` and never run `--suppress-all` / `--suppress-rule`. Fix the code instead.

## 6. Testing

- Vitest (`vitest`, `vi`) for runner, mocks and assertions.
- **Components with state, effects or interaction, and custom hooks:** integration tests with `@testing-library/react` and `@testing-library/user-event` (`renderHook` for hooks). Test user behaviour and full flows (state updates, API mocked with MSW or `vi` spies, DOM interactions), not implementation details.
- Query by accessible role, label or text (`getByRole`, `getByLabelText`) before `getByTestId`.
- **Purely presentational components:** a light render test that asserts the key content is enough. Avoid large snapshots.
- **Utilities and helpers:** pure unit tests covering edge cases, empty values, invalid inputs and boundaries.
- Test-only relaxations (e.g. typed mocks with `as`) are allowed only in `*.test.ts(x)` files.

## 7. Technical Debt

- Known debt lives in `docs/TBR/` (`urgent.md`, `warnings.md`, `improvements.md`, `roadmap.md`). Before touching an area, read its entries. When you resolve one, delete it in the same change.
- Classification, entry template, priorities and agent rules: `docs/technical-debt.md`. Do not create new TODO/backlog files.
