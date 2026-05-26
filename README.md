# Engineering Harness Template

A reusable `.harness/` workspace for coding agents.

The harness helps an agent:

- infer business and technical constraints from short user requests;
- route each task to the right workflow/checklists;
- explain risk and implementation reasoning before editing;
- keep project-specific harness docs fresh over time.

## Install Into A Project

From this template repo:

```bash
cp -R .harness /path/to/your-project/.harness
```

Then ask your agent:

```text
Adapt .harness for this project.
Read the codebase, update project-context.md, maps, workflows, and checklists.
Keep agent-policy, harness-router, harness-maintenance, and agent-runbook unless the project needs different routing.
```

## Daily Usage

After adapting, the user should only need to state the desired outcome:

```text
Add an admin export for all users.
```

The agent should then:

1. read `.harness/agent-policy.md`, `.harness/harness-router.md`, and `.harness/project-context.md`;
2. infer risk, actor, data touched, and source of truth;
3. select the smallest relevant workflow/checklist set;
4. state reasoning before code edits;
5. implement, verify, and maintain harness if it is stale.

## Template Layout

```text
.harness/
  agent-policy.md
  harness-router.md
  harness-maintenance.md
  agent-runbook.md
  project-context.md
  workflows/
  checklists/
  maps/
  prompts/
```

## What To Customize First

- `.harness/project-context.md`
- `.harness/maps/domain-map.md`
- `.harness/maps/service-map.md`
- `.harness/maps/route-map.md`
- `.harness/maps/risk-map.md`
- `.harness/harness-router.md` if the domain has special high-risk areas

