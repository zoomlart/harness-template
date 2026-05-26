# Manual Test Prompt

Use this prompt when asking an agent to produce manual test steps.

```text
Create a manual regression checklist for this change.

Requirements:
- Match the real project flow.
- Include happy path and failure path.
- Include retry/idempotency if mutation exists.
- Include source-of-truth reconciliation for reports/financial data.
- Include desktop/mobile/browser-console checks for frontend changes.

Output:
- Short test steps.
- Data/accounts needed.
- Expected result.
```

