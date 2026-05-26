# Database Change Checklist

Use this checklist for migrations, schema changes, seeders, factories, indexes, and model relationship changes.

## Migration Safety

- Migration name clearly describes the change.
- Rollback behavior is considered.
- Existing production data is handled.
- New nullable/default behavior is explicit.
- Indexes and unique constraints match query and idempotency needs.

## Models

- Fillable/casts/relationships are updated.
- Immutable audit models stay immutable if applicable.
- Global scopes/query filters are considered if the project uses them.
- Factory/seeder updates match the schema.

## Verification

Use the project-specific migration/status commands after adapting the harness.

