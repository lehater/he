---
name: github-project-management
description: Manage HE GitHub Issues, Project #8 fields, and native issue dependencies through gh and GitHub API.
---

# GitHub project management

Use this skill when preparing or updating HE backlog in GitHub. Project №8 is the source of truth; do not create another Project. Check existing Issues before creating one, use explicit repository arguments, and read [the HE workflow](../../../docs/workflow.md) for field and dependency procedures.

Before mutation, inspect the current Project, fields, items, Issue state, and caller permissions. Re-read state after each class of changes. Resolve IDs from API responses; never infer item, field, option, or database IDs from titles/numbers.

Use `gh project field-list` and `gh project item-list` to resolve Priority/Status IDs and set single-select values with `gh project item-edit`. To alter existing Status options, introspect `UpdateProjectV2FieldInput`, use GraphQL `updateProjectV2Field`, preserve existing option IDs when renaming, and verify via `field-list`. Do not create a duplicate Status field.

For `Blocked by`, get blocker database ID with `gh api repos/OWNER/REPO/issues/NUMBER --jq '.id'`; POST it using `gh api --method POST repos/OWNER/REPO/issues/BLOCKED/dependencies/blocked_by -F issue_id="$BLOCKER_ID"`. `-F` is required for integer JSON input; `-f` sends a string. Verify each edge with GET on the same endpoint. Keep dependency edges acyclic and limited to true execution blockers.

If an operation fails, preserve the exact command, exit code, and safe error text; continue independent requested operations and report unverified state accurately. Never begin an Issue's implementation merely because its metadata was updated.
