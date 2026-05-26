# Harness Maintenance

Use this file to decide whether the harness should be updated after a task.

## Goal

Keep `.harness/` accurate without turning it into a large duplicate of the codebase.

Harness files should describe stable conventions, workflows, risks, and routing rules. They should not document every implementation detail.

## Maintenance Gate

After medium/high-risk work, answer:

```text
Harness update needed?
- No, because ...
```

or:

```text
Harness update needed?
- Yes.

Reason:
- ...

Files to update:
- ...
```

## Update When

Update `.harness/` when one of these is true:

- A new core service/domain flow is added.
- A business invariant changed.
- A high-risk table/model was added.
- A route/middleware convention changed.
- A queue/mail/deploy convention changed.
- A checklist missed a real regression risk.
- A harness instruction conflicts with current code.
- A repeated task pattern appears and should become a workflow.

## Do Not Update When

Do not update `.harness/` for:

- one-off bug details;
- temporary implementation notes;
- exact line numbers that will drift quickly;
- generic framework advice not specific to the project;
- changes already covered by an existing workflow/checklist.

## Where To Update

| Change discovered | Update |
| --- | --- |
| New service or changed service responsibility | `.harness/maps/service-map.md` |
| New business flow | `.harness/maps/domain-map.md` |
| New route/middleware convention | `.harness/maps/route-map.md` |
| New risk or changed severity | `.harness/maps/risk-map.md` |
| New task category | `.harness/harness-router.md` and possibly `.harness/workflows/` |
| New manual regression need | `.harness/checklists/manual-regression.md` |
| New security concern | `.harness/checklists/security-review.md` |
| New database convention | `.harness/checklists/database-change.md` |
| New queue/mail/deploy convention | `.harness/checklists/queue-mail.md` or `.harness/workflows/deploy.md` |
| Agent behavior rule | `.harness/agent-policy.md` |

## Update Process

1. Make the smallest harness edit that captures the stable lesson.
2. Keep wording directive and specific to this project.
3. Prefer adding a routing signal/checklist bullet over duplicating code.
4. Verify the edited Markdown is readable.
5. Mention the harness update in the final response.

## Staleness Audit

When asked to audit harness freshness:

1. Compare `.harness/project-context.md` with current project docs.
2. Check current services, models, routes, migrations, mail/jobs, frontend, and deploy files.
3. Identify missing domains or obsolete rules.
4. Patch `.harness/` only for stable mismatches.

