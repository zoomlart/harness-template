# Plan Prompt

Use this prompt before medium/high-risk implementation.

```text
Create an implementation plan for this change using .harness.

Requirements:
- Follow existing project conventions.
- Infer business rules and technical constraints from code.
- If financial/auth/data risk exists, include idempotency, audit, validation, and manual regression.
- Avoid broad refactors outside scope.

Output:
- Files to change/create.
- Business rules.
- Edge cases.
- Manual regression checklist.
- Verification commands.
```

