# Agent Runbook

This is the short operating loop for every project task.

## 1. Route

Read:

```text
.harness/agent-policy.md
.harness/harness-router.md
.harness/project-context.md
```

Select the smallest relevant workflow/checklist set.

The user only needs to provide the desired outcome. Infer actor, risk, data source, constraints, and harness selection yourself.

## 2. Analyze

Before code edits, state:

```text
Harness selected:
Risk level:
Reason:
Inferred business rules:
Implementation constraints:
Open assumptions:
Verification plan:
```

## 3. Execute

Use the selected workflow.

Keep default coding rules:

- follow existing project conventions;
- keep logic in the established project layer;
- validate input at the established boundary;
- preserve route/API contracts unless the task requires changing them;
- keep user-facing text aligned with the product language;
- keep identifiers aligned with existing code style;
- use transactions/audit/idempotency for financial or critical mutations.

## 4. Verify

Run the smallest meaningful checks for the project.

Examples:

```bash
npm test
npm run build
php artisan test
pytest
cargo test
```

Only run commands that fit the change and stack.

## 5. Maintain

For medium/high-risk tasks, check `.harness/harness-maintenance.md`.

Update harness only when a stable convention, workflow, map, or checklist has changed.

