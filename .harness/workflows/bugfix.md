# Bugfix Workflow

Use this workflow when fixing incorrect behavior.

## Steps

1. Reproduce or reason from code.
   - Find the smallest route/service/component path that explains the bug.
   - Avoid broad refactors while fixing.

2. Identify the violated rule.
   - Is it validation, authorization, query behavior, transaction safety, queue behavior, UI state, or data shape?

3. Patch narrowly.
   - Keep existing public behavior unless the bug requires changing it.
   - Preserve API response format for unrelated endpoints.
   - Do not rename routes, columns, statuses, or public events unless required.

4. Verify the exact failure path and one adjacent regression path.

