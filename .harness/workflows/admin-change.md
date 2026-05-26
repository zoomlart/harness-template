# Admin Workflow

Use this workflow for admin/backoffice CRUD, reporting, exports, moderation, user management, operational actions, and internal tools.

## Rules

- Keep admin routes/actions under the existing admin auth/permission layer.
- Use existing layout, navigation, table, filter, and flash/message patterns.
- Keep controllers/actions thin.
- Delegate reporting or state transition logic to the established service/query layer.
- Treat exports/reports involving financial, personal, or operational data as medium/high risk.

## Verification

- Check the route/action exists and has the expected protection.
- Test the list, export, create/edit/update/delete, or approve/reject path that changed.
- Test validation failure messages when input is involved.
- Test unauthorized or wrong-role behavior if access changed.

