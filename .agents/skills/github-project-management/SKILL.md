---
name: github-project-management
description: Manage HE GitHub Issues, Project #8 fields, and native issue dependencies through gh and GitHub API.
---

# GitHub project management

Use this skill when preparing or updating HE backlog in GitHub. Project №8 is the source of truth; do not create another Project. Check target repository instructions before mutations and use explicit repository/owner arguments.

Before mutation, inspect the current Project, fields, items, Issue state, and caller permissions. Re-read state after each class of changes. Resolve IDs from API responses; never infer item, field, option, or database IDs from titles/numbers.

Use `gh project view 8 --owner lehater`, `gh project field-list 8 --owner lehater`, and `gh project item-list 8 --owner lehater` to inspect Project #8 and resolve project, item, field, and option IDs. Set single-select fields with `gh project item-edit --id ITEM_ID --project-id PROJECT_ID --field-id FIELD_ID --single-select-option-id OPTION_ID`. Project #8 uses Status (Preparing, Ready, Running, Review, Done) and Priority (P0–P3). Do not guess IDs or create duplicate fields.

To alter existing Status options only when explicitly required, introspect `UpdateProjectV2FieldInput`, use GraphQL `updateProjectV2Field`, preserve existing option IDs when renaming, and verify via `gh project field-list`. Never create a duplicate Status field.

For `Blocked by`, get blocker database ID with `gh api repos/OWNER/REPO/issues/NUMBER --jq '.id'`; POST it using `gh api --method POST repos/OWNER/REPO/issues/BLOCKED/dependencies/blocked_by -F issue_id="$BLOCKER_ID"`. `-F` is required for integer JSON input; `-f` sends a string. Verify each edge with GET on the same endpoint. Keep dependency edges acyclic and limited to true execution blockers.

Before creating an Issue, search for duplicates with `gh issue list --repo OWNER/REPO --state all`; create only when authorized, using `gh issue create --repo OWNER/REPO`. Add it with `gh project item-add 8 --owner lehater --url ISSUE_URL`. Check repo/project access first and read back Issues and Project after mutation. Prefer available CLI commands; use documented REST/GraphQL API when needed, without updating software solely to obtain a missing command.

If an operation fails, preserve the exact command, exit code, and safe error text; continue independent requested operations and report unverified state accurately. Never begin an Issue's implementation merely because its metadata was updated.
