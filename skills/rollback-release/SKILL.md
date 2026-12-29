---
name: rollback-release
description: Roll a HostCry Cloud project back to a previous production image. Use when a release broke the live site, the user asks to revert, restore, undo a deploy, or go back to the last good version.
---

# Roll back a HostCry release

Use the HostCry Cloud MCP connector. Rollback changes production. Do not roll back until the user confirms the target image.

## Inspect the current release

1. If the project is unclear, call `list_projects` and confirm the slug.
2. Call `get_project` and `get_project_status`. Record the live URL and current status.
3. Call `list_deployments` with `scope: "production"` and note the latest failed or bad deploy.
4. Call `list_rollback_images`. If the list is empty, stop and say rollback is not available. Offer diagnose-failed-deploy or a new `deploy_project` instead.

## Choose the target

Show the user a short list of rollback images: commit, time, and any label the tool returns. Recommend the most recent image that predates the bad release, unless the user names a commit.

Ask a direct question: "Roll `<slug>` back to commit `<commit>`? This changes the live site."

Wait for a clear yes. Do not treat silence or "maybe" as approval.

## Roll back and verify

1. Call `rollback_project` with `slug`, `commit`, and `confirm: true`.
2. If the tool returns a deployment id, poll `wait_for_deployment`. If it times out, poll again.
3. Call `get_project_status` and confirm the project is running.
4. If rollback fails, read `get_deployment` logs and report the error. Do not try a second commit unless the user asks.

## What to return

Reply with:

- project slug
- previous bad deploy if known
- commit restored
- live URL
- current status

Do not delete the project, stop it, or change environment variables as part of rollback unless the user separately asks.
