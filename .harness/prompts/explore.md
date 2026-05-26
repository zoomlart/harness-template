# Explore Prompt

Use this prompt when asking an agent to inspect before implementation.

```text
Explore the relevant flow before editing code.

Goals:
- Identify routes/actions, controllers/handlers, services/modules, models/data, validation, UI, jobs/mail, and migrations involved.
- State existing conventions to preserve.
- State risks, especially data, auth, financial, queue, deploy, or security risks.
- Do not edit files.

Output:
- Current flow summary.
- Related files.
- Risks to consider.
- Recommended next step.
```

