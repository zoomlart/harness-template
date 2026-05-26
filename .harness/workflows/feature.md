# Feature Workflow

Use this workflow when adding a new product capability.

## Steps

1. Explore the existing flow.
   - Identify routes, controllers, services, models, requests, views/components, jobs/mail, and migrations involved.
   - Check whether auth, permissions, queue behavior, or external integrations affect the feature.

2. Write a compact implementation plan.
   - Name the files to change.
   - State business rules and failure cases.
   - State verification steps before coding.

3. Implement in the existing project style.
   - Add schema/model changes first if needed.
   - Put business logic in the established layer.
   - Keep route/API contracts stable unless the task requires changing them.
   - Add or update validation.
   - Keep user-facing copy aligned with the product language.

4. Verify.
   - Run the smallest useful command set.
   - Add manual regression notes if automated tests are missing.

## Done Criteria

- The feature follows existing architecture conventions.
- Business failures use explicit validation or typed errors/exceptions.
- Changed routes/actions are protected by the right auth/permission layer.
- Verification is documented in the final handoff.

