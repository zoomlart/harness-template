# Security Review Checklist

Use this checklist for auth, admin, financial, file import, user-generated content, API, webhook, token, and external integration changes.

## Authorization

- Route/action uses the correct auth and permission layer.
- Admin/internal actions are not exposed to regular users.
- User IDs from requests are not trusted when the authenticated user should be used.

## Input

- Validate API payloads and form input explicitly.
- Sanitize user-submitted rich content before rendering.
- Validate file type, size, and parsing behavior for imports.
- Validate redirect/return URLs.

## Financial Or Critical Data

- Mutations are transactional.
- Amounts are validated and use the correct units/currency.
- State transitions cannot be replayed for duplicate effects.
- Audit records are sufficient.

## Secrets And Integrations

- No secrets, tokens, credentials, or private keys are committed.
- Webhooks verify signatures when applicable.
- External calls have clear failure behavior.

## Output

- Error messages are safe.
- Logs do not include secrets, raw tokens, or sensitive personal data.

