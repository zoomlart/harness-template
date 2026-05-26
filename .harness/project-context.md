# Project Harness Context

Replace this file after installing the harness into a project.

## Purpose

Describe what the product does, who uses it, and which user journeys are most important.

## Stack

| Area | Value |
| --- | --- |
| Backend | TODO |
| Frontend | TODO |
| Database | TODO |
| Auth | TODO |
| Queue/jobs | TODO |
| Deploy target | TODO |

## Core Domain

| Domain | Main files |
| --- | --- |
| TODO | TODO |

## Project Conventions

- TODO: state controller/service/component conventions.
- TODO: state validation conventions.
- TODO: state route/API conventions.
- TODO: state authorization conventions.
- TODO: state testing conventions.
- TODO: state product language and identifier language conventions.

## High-Risk Areas

- TODO: money, billing, auth, admin, data imports, production migrations, external integrations, etc.

## Testing Reality

State what automated tests exist and what manual regression is required.

## How Agents Should Use This Harness

Agents should not read every file in `.harness/` at startup. Use the base routing layer first:

1. `.harness/agent-policy.md`
2. `.harness/harness-router.md`
3. `.harness/project-context.md`

Then load only the workflow/checklist/map files selected by the router.

Use `.harness/agent-runbook.md` only when a short operating loop is useful for onboarding or handoff.

