# Manual Regression Checklist

Use this checklist when automated tests do not cover the changed behavior.

## Access

- Correct user roles can access the changed flow.
- Unauthorized users are blocked.
- Logged-out behavior is correct if applicable.

## Main Journey

- Happy path works from start to finish.
- Failure path shows a useful safe error.
- Empty/loading states are acceptable.
- Repeated actions do not create duplicate side effects.

## Data

- Created/updated records are correct.
- Reports/exports match source-of-truth records.
- Financial/accounting values are reconciled when relevant.
- Audit records are preserved when relevant.

## UI

- Desktop and mobile layouts are usable.
- Primary actions are visible.
- Browser console has no relevant errors.

## Background Work

- Jobs/mail/notifications process successfully when involved.
- Failures do not leave critical state half-applied.

