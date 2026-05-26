# Queue, Mail, And Scheduler Checklist

Use this checklist when changing mail, notifications, background jobs, queue workers, scheduler, cron, or process manager config.

## Background Jobs

- Job is queued or synchronous intentionally.
- Retry behavior is understood.
- Failure does not leave critical state half-applied.
- Idempotency is considered for retried jobs.

## Mail/Notifications

- User-facing copy is correct for the product language.
- Links use stable route/URL builders.
- Sensitive data is not leaked.

## Runtime

- Worker/scheduler process is configured if needed.
- Logs are configured.
- Local/staging verification command is known.

