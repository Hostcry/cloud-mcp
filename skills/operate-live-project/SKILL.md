---
name: operate-live-project
description: Operate an existing HostCry Cloud project. Use when the user wants project status, a redeploy, restart, start, stop, auto-deploy, build pack change, logs, or to delete a HostCry app.
---

# Operate a live HostCry project

Use the HostCry Cloud MCP connector. Prefer read tools first. Mutating production needs a clear user request. Destructive actions need explicit confirmation.

## Find the project

1. Call `list_projects` if the user did not give a slug.
2. Call `get_project` and `get_project_status`.
3. If the user asked for history, call `list_deployments`. Open one deployment with `get_deployment` when they want logs.

Return the slug, live URL, status, and latest deploy result before offering changes.

## Safe operations

These can run when the user asks for them:

- `deploy_project` to ship the current branch again
- `restart_project` to bounce a running app
- `start_project` to bring a stopped app back
- `set_auto_deploy` with `enabled` true or false
- `set_build_pack` with `railpack`, `nixpacks`, or `dockerfile`

After `deploy_project` or `set_build_pack`, poll `wait_for_deployment` until the build finishes or fails. If it fails, switch to the diagnose-failed-deploy skill.

Change the build pack only when the user asks or the current pack is clearly wrong for the repo. `set_build_pack` starts a new deploy.

## Stop a project

Stopping takes the live site offline.

1. Name the project and live URL.
2. Ask the user to confirm the stop.
3. Only then call `stop_project` with `confirm: true`.
4. Call `get_project_status` and report that it is stopped.

## Delete a project

Deletion is permanent.

1. Name the project, slug, and live URL.
2. Ask the user to confirm deletion in explicit words.
3. Only then call `delete_project` with `confirm: true`.
4. Call `list_projects` and confirm the slug is gone.

Never delete a project to "clean up" after a failed deploy.

## What to return

Reply with the project slug, live URL, action taken, and resulting status. If you only inspected the project, say that no change was made.

Do not print secret environment values. Use `list_env` only when the operation depends on configuration, and report keys, not values.
