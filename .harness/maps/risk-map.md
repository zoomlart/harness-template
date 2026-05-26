# Risk Map

Replace this file after installing the harness.

## High Risk

| Change | Why |
| --- | --- |
| Auth/permission changes | Can expose data or actions |
| Financial/accounting changes | Can create incorrect charges, balances, or reports |
| Production data migrations | Can corrupt or lose data |
| File import/user-generated content | Can create security or data quality issues |

## Medium Risk

| Change | Why |
| --- | --- |
| API response changes | Existing clients may depend on shape |
| Admin CRUD/report changes | Operational workflows may break |
| Queue/job changes | Failures may be delayed or invisible |

## Low Risk

| Change | Why |
| --- | --- |
| Static copy | Verify wording only |
| Isolated styling | Check UI only |
| Harness docs | Verify instructions are coherent |

## Default Response By Risk

- High risk: inspect before coding, write plan, verify manually.
- Medium risk: patch narrowly, run targeted checks.
- Low risk: patch directly, run lightweight verification.

