# Harness Router

Use this file to select the smallest effective harness set for a task.

## Routing Algorithm

1. Interpret the user's desired outcome.
2. Infer business rules, technical constraints, actor, data touched, and likely source of truth.
3. Classify the task type.
4. Classify the risk level.
5. Select required workflow/checklist/map files.
6. Run the pre-implementation gate from `.harness/agent-policy.md`.
7. Implement or stop for review depending on user intent.
8. After medium/high-risk work, run `.harness/harness-maintenance.md`.

## Base Context

Always load:

```text
.harness/agent-policy.md
.harness/harness-router.md
.harness/project-context.md
```

## Task Routing Matrix

| Signal | Risk | Load additionally |
| --- | --- | --- |
| New feature | Medium by default | `.harness/workflows/feature.md` |
| Bugfix | Low/Medium | `.harness/workflows/bugfix.md` |
| Database schema, migration, model relationship | Medium/High | `.harness/checklists/database-change.md` |
| Admin/backoffice route/controller/view | Medium | `.harness/workflows/admin-change.md`, `.harness/maps/route-map.md` |
| Frontend UI, CSS, JS, view layer | Low/Medium | `.harness/workflows/frontend-change.md` |
| Queue, mail, notification, scheduler | Medium/High | `.harness/checklists/queue-mail.md` |
| Deploy, infrastructure, backup, restore, production config | High | `.harness/workflows/deploy.md`, `.harness/checklists/queue-mail.md` |
| Auth, roles, permissions, tokens, admin access | High | `.harness/checklists/security-review.md`, `.harness/maps/route-map.md` |
| Money, billing, credit, balance, order, refund, subscription | High | `.harness/workflows/financial-change.md`, `.harness/checklists/security-review.md`, `.harness/checklists/manual-regression.md` |
| API route/response | Medium | `.harness/workflows/feature.md` or `.harness/workflows/bugfix.md`, `.harness/maps/route-map.md` |
| Documentation or harness-only update | Low | `.harness/harness-maintenance.md` if changing harness |
| Code review request | Varies | Relevant workflow/checklist plus `.harness/prompts/review.md`; do not edit files |
| Manual testing request | Varies | `.harness/prompts/test-manual.md`, `.harness/checklists/manual-regression.md` |

## Requirement Inference Matrix

Use this matrix when the user gives only a high-level requirement.

| Requirement shape | Infer |
| --- | --- |
| "Add admin export/report/list" | Admin actor, read-only by default, admin middleware, route/view or streamed download, query/service extraction, no mutation unless stated |
| "Show total/spent/revenue/balance" | Financial reporting risk, source of truth must be inspected, avoid inventing amounts not present in schema |
| "User can buy/pay/refund/revoke/subscribe" | Financial high risk, idempotency required, transaction/audit rules likely apply |
| "Send email/notification" | Queue/mail checklist, user-facing copy, verify worker path |
| "Import content/file/html" | Security review, validation/sanitization, admin route unless existing flow says otherwise |
| "Change permission/access" | Security high risk, route middleware and role model must be inspected |
| "Deploy/run/supervisor/backup" | Deploy high risk, do not assume production commands are safe |
| "Fix UI on page" | Frontend workflow, inspect view/assets, verify desktop/mobile |

Do not require the user to provide these constraints. Infer them, state them, and proceed unless the product decision is unsafe to assume.

## Keyword Signals

Treat these words as high-risk financial signals:

```text
money, amount, balance, credit, wallet, ledger, payment, charge, refund,
invoice, order, purchase, subscription, billing, topup, payout, revenue
```

Treat these words as auth/security signals:

```text
auth, login, role, admin, middleware, policy, permission, banned, verified,
token, CSRF, XSS, import, HTML, webhook, secret
```

Treat these words as deploy/runtime signals:

```text
deploy, supervisor, queue, scheduler, cron, backup, restore, production,
server, env, worker, infrastructure
```

## Escalation Rules

Upgrade to High risk when:

- a medium-risk change touches money or access control indirectly;
- a frontend change can start payment, purchase, subscription, or account mutation;
- a queue/mail change affects financial confirmation or account access;
- a migration changes existing production data;
- a route change weakens middleware or changes admin access.

Downgrade to Low risk only when the change is clearly documentation, copy, or isolated visual styling with no behavior.

## Minimum Output By Risk

Low:

```text
Harness selected, risk, one-sentence reason, verification.
```

Medium:

```text
Harness selected, risk, affected files/flow, plan, verification.
```

High:

```text
Harness selected, risk, affected flow, invariants, edge cases, implementation plan, verification, manual regression.
```

