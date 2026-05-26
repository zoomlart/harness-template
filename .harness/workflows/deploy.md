# Deploy Workflow

Use this workflow for deployment scripts, runtime config, process managers, queue workers, schedulers, backup/restore, env, or production setup.

## Rules

- Preserve existing deploy scripts unless the change explicitly replaces them.
- Confirm whether a command is intended for local, staging, or production.
- Do not include secrets in tracked files.
- Back up data before risky migration or restore work.
- Keep long-running worker/scheduler responsibilities clear.

## Runtime Checks

List project-specific deploy/runtime commands here after adapting the harness.

## Process Checks

- Worker/scheduler config exists if needed.
- Log paths exist and are writable.
- Process names are clear.
- Restart behavior is explicit.

