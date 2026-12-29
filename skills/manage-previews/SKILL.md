---
name: manage-previews
description: Manage HostCry Cloud pull request preview deployments. Use when the user asks about preview URLs, PR deploys, enabling or disabling previews, a paused preview, or cleaning up an old preview environment.
---

# Manage HostCry preview deployments

Use the HostCry Cloud MCP connector. Previews are separate from production. Do not destroy a preview or change production settings without a clear user request.

## Identify the project

1. If the slug is unclear, call `list_projects` and confirm the target.
2. Call `get_project` and note whether previews are already enabled if that field is present.
3. Call `list_previews` and `list_deployments` with `scope: "preview"` when you need build status.

## Enable or disable previews

- To turn previews on, call `set_previews_enabled` with `enabled: true`.
- To turn previews off, confirm with the user first, then call `set_previews_enabled` with `enabled: false`.

Disabling previews stops new pull request deploys. It does not by itself destroy existing preview apps. Ask before cleaning those up.

## Inspect a preview

For a named pull request or preview URL:

1. Find the matching preview in `list_previews`.
2. If the build failed, open the preview deployment with `get_deployment` and summarize the cause. Do not print secrets.
3. Return the preview URL, pull request id, and status.

## Retry a paused preview

If a preview is paused by plan limits, call `retry_paused_preview` with `slug` and numeric `pullRequestId`. Then list previews again and report the new status. If it pauses again, say the plan limit is still blocking it.

## Destroy a preview

1. Identify the exact `previewId`.
2. Ask the user to confirm destruction of that preview, including the pull request or URL.
3. Only then call `destroy_preview` with `confirm: true`.
4. Call `list_previews` and confirm it is gone.

Never destroy every preview in a loop unless the user explicitly asked to remove all of them and confirmed the list.

## What to return

Reply with the project slug, preview status, preview URL when available, and any action taken. Keep production URL and status separate so the user can see that production was left unchanged.
