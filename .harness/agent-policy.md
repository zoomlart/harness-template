# Agent Policy

This file defines how an agent must use the project harness.

## Startup Rule

At the start of any coding task, read only these files first:

1. `.harness/agent-policy.md`
2. `.harness/harness-router.md`
3. `.harness/project-context.md`

Then select the smallest additional workflow/checklist set required by `.harness/harness-router.md`.

Do not read every harness file by default. The router exists to protect context window quality.

## Requirement-Only Mode

Assume the user will usually provide only the desired outcome, not the full business rules, technical constraints, or harness selection.

The agent must infer these from:

- the user's requirement;
- `.harness/harness-router.md`;
- `.harness/project-context.md`;
- the local codebase;
- project docs when project context is not enough.

Do not ask the user to choose a harness, risk level, workflow, or checklist. That is the agent's responsibility.

Ask the user a question only when a product decision cannot be inferred safely from code or existing conventions. If the missing detail can be handled with a conservative assumption, state the assumption in the pre-implementation gate and continue.

## Required Pre-Implementation Gate

Before editing files, produce a short analysis with:

```text
Harness selected:
- ...

Risk level:
- Low | Medium | High

Reason:
- ...

Inferred business rules:
- ...

Implementation constraints:
- ...

Open assumptions:
- ...

Verification plan:
- ...
```

For low-risk tasks, this can be 3-6 bullets. For high-risk tasks, include edge cases and manual regression coverage.

## Execution Modes

| Mode | When | Required behavior |
| --- | --- | --- |
| Fast Patch | Low-risk, narrow, obvious fixes | Select harness, explain briefly, implement directly |
| Planned Change | Medium-risk feature/bugfix | Explore, plan, implement, verify |
| Guarded Change | Data, auth, money, deploy, schema, security, or production risk | Explore, plan, security/risk review, implement, verify manually |
| Review Only | User asks for review/brainstorm/explain | Do not edit files unless asked |

## Inference Rules

When the user gives a high-level request, derive constraints before coding:

- Identify the actor: guest, authenticated user, admin, system, queue worker, scheduler, or another domain actor.
- Identify whether the change reads or mutates data.
- Identify whether money, billing, access control, auth, admin access, queue, deploy, schema, or user-generated content are involved.
- Identify the source of truth for computed values.
- Identify idempotency and retry behavior.
- Identify route, middleware, validation, and UI copy implications.
- Identify whether a manual regression checklist is required.

If multiple interpretations are possible, prefer the one that:

- follows existing code conventions;
- avoids financial/accounting/security ambiguity;
- preserves existing public behavior;
- minimizes schema changes;
- keeps logic in the established project layer.

## Risk Rules

High risk if the task touches:

- money, billing, credits, balances, orders, subscriptions, refunds, or invoices;
- authentication, authorization, roles, permissions, or admin access;
- production migrations or destructive data changes;
- queue/scheduler/deploy behavior tied to user-visible or financial effects;
- user-submitted content rendering, file import, or external integrations;
- secrets, tokens, credentials, or webhooks.

Medium risk if the task touches:

- routes/controllers/services for non-critical features;
- API response shape;
- admin CRUD;
- frontend flows for important user journeys;
- database seeders/factories.

Low risk if the task touches:

- copy-only changes;
- isolated styling with no business behavior;
- documentation-only changes;
- comments or prompts inside `.harness/`.

## Context Budget

Use this loading strategy:

1. Always read the router and project context.
2. Read only the selected workflow files.
3. Read only checklists that match the selected risk.
4. Read maps only when exploring unfamiliar domain paths.
5. Read prompts only when the user asks for a staged workflow or when creating a handoff for another agent.

Prefer targeted search/file reads over broad scans.

## Harness Maintenance Rule

At the end of any medium/high-risk task, evaluate whether `.harness/` is stale by using `.harness/harness-maintenance.md`.

Only update harness files when:

- a real convention changed;
- a new domain/service/flow was added;
- a checklist missed a risk discovered during work;
- an existing harness instruction conflicts with the codebase.

Do not update harness for one-off implementation details.

## Final Response Rule

When code was changed, include:

- key files changed;
- verification run or not run;
- any manual regression still needed;
- whether harness maintenance was needed.

