---
name: deploy-hostcry
description: Deploy a GitHub repository to HostCry Cloud. Use when the user wants to publish, host, ship, or put a site or app live on HostCry, create a new HostCry project, or launch a first production deploy.
---

# Deploy a GitHub repo to HostCry Cloud

Use the HostCry Cloud MCP connector. Prefer OAuth. Never invent, print, or store a token.

## Before you create anything

1. Call `get_account`. Confirm the user is signed in and note the plan and token scope.
2. If GitHub is not connected, stop and tell the user to open `https://cloud.hostcry.com/dashboard/connect-github`. Do not guess a repo.
3. Call `list_github_repos`. Match the user's repo in `owner/name` form. If several repos match, ask which one.
4. Call `detect_repo_runtime` with `repo`, and `branch` or `path` when the user named them. Use the detected runtime unless the user overrides it.
5. If this is a monorepo, call `list_repo_folders` and set `baseDirectory` to the app folder the user wants live.
6. Propose a slug from the repo or project name. Call `check_slug_available`. If it is taken, offer the next clear alternative and check again.
7. If the app needs environment variables to boot, collect keys from the user. Mark credentials, tokens, and private keys as `isSecret: true`. Never echo secret values back.

## Create and wait

Call `create_project` with:

- `name`
- `githubRepo`
- `slug` when chosen
- `branch` when not the default
- `baseDirectory` for a monorepo
- `runtime` or `buildPack` when detection or the user requires it
- `installCommand`, `buildCommand`, or `publishDirectory` only when the repo needs them
- `envVars` when the first deploy cannot succeed without them

Then poll `wait_for_deployment` with the returned slug and deployment id. If `timedOut` is true, call it again. Use `get_deployment` when you need the latest logs.

Do not start a second create for the same repo unless the user asks for another project.

## If the deploy fails

Switch to the diagnose-failed-deploy skill. Read the failed deployment logs, name the likely cause, and recommend the next fix. Do not dump the full log unless the user asks.

## What to return

Reply with:

- project name and slug
- live HTTPS URL
- branch and runtime
- deploy status
- any follow-up the user must do, such as DNS or a missing secret

Keep the reply short. Do not paste raw tool JSON.

## Safety

Ask before `delete_project`, `stop_project`, `rollback_project`, `delete_env`, or `destroy_preview`. Those tools require `confirm=true` after the user agrees.
