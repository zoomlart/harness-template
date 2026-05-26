# Financial Or Ledger Workflow

Use this workflow for changes touching money, balances, credits, purchases, orders, invoices, refunds, subscriptions, ledgers, payouts, or revenue reports.

## Non-Negotiable Rules

- Identify the source of truth before implementing calculations.
- Do not invent monetary values from incomplete data.
- Use transactions for financial mutations.
- Preserve audit trails.
- Make repeated requests idempotent where retry is possible.
- Ensure state transitions cannot be replayed to duplicate financial effects.
- Keep reporting read-only unless the task explicitly requires mutation.

## Review Checklist

- What happens if the request is retried?
- What happens if two requests arrive concurrently?
- What record proves the amount is correct?
- Is there an immutable audit trail?
- Are refunds/reversals represented explicitly?
- Does the report distinguish money from credits/points/units?
- Are canceled, failed, pending, or reversed records excluded correctly?

## Manual Regression

Include:

- one happy path;
- one failure path;
- one retry/idempotency path if mutation exists;
- one source-of-truth reconciliation check.

