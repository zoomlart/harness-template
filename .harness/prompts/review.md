# Review Prompt

Use this prompt for code review.

```text
Review the change with findings first.

Prioritize:
- Correctness bugs.
- Security and authorization gaps.
- Financial/data integrity issues.
- Transaction/idempotency/audit issues.
- API/route contract regressions.
- Missing verification or manual regression.

Output:
- Findings ordered by severity, with file/line references.
- Open questions.
- Short summary.
```

