# Quick task (direct prompt, no TASK.md)

> **When to use it:** small, unambiguous changes: 1-3 files, no design decisions, and an obvious cause or solution (rename something, adjust a text, add a field, fix a trivial bug, write a specific test).
>
> **If you are unsure** whether it is a quick task, it is not: create a `TASK.md` and use the plan skill.
>
> The general rules are already in the repository context. Write the prompt directly in the chat, with only the task-specific details:

```markdown
[What needs to be done, in 1-2 sentences.]

- Context: [#relevant file(s), why it is being done]
- Done when: [verifiable criterion]
- Constraints: [what must not change]
- Validate with: `[command]`
```

## Examples

```markdown
Add the optional `phone` field to the customer sign-up form.

- Context: #file:src/features/customers/components/CreateCustomerForm.tsx. Follow the pattern of the `email` field, including validation.
- Done when: the field is shown, validates the E.164 format and is sent in the payload; if empty, it is not sent.
- Constraints: do not change the API contract (the backend already accepts `phone`).
- Validate with: `npm run typecheck && npm test -- CreateCustomerForm`
```

```markdown
Fix the total calculation in #file:src/features/cart/utils/calculateTotals.ts: with discounts greater than the subtotal it returns a negative number.

- Done when: the minimum total is 0. Add a test with discount > subtotal that fails before the change.
- Constraints: do not change the current rounding.
- Validate with: `npm test -- calculateTotals`
```
