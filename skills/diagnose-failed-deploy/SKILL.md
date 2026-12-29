---
name: diagnose-failed-deploy
description: Diagnose a failed or stuck HostCry Cloud deploy. Use when a build failed, a site is down after deploy, logs are requested, a project is unhealthy, or the user asks why HostCry did not go live.
---

# Diagnose a failed HostCry deploy

Use the HostCry Cloud MCP connector. Read first. Change production only after you know the cause and the user agrees.

## Identify the project

1. If the user did not name a project, call `list_projects` and ask which one to inspect.
2. Call `get_project` and `get_project_status` with the slug.
3. Call `list_deployments` with `scope: "production"`. If the failure is on a pull request, use `scope: "preview"` or `"all"`.
4. Open the latest failed or unfinished deployment with `get_deployment`. If it is still running, call `wait_for_deployment` once, then read `get_deployment` again.

## Read the evidence

From the deployment, collect:

- status and timestamps
- commit or branch if present
- the failing phase: install, build, publish, or runtime boot
- the first real error, not the last generic exit line

Call `list_env` when the logs mention a missing variable, invalid URL, database connection, or auth secret. Secret values are never returned. Say that a key exists or is missing. Do not invent the value.

Call `detect_repo_runtime` if the logs suggest the wrong runtime, missing Dockerfile, or a monorepo root problem.

## Classify the cause

Pick one primary cause:

- GitHub access or wrong repo/branch
- install failure or lockfile mismatch
- build command or TypeScript/compile error
- missing publish directory or static output
- wrong runtime or build pack
- missing or wrong environment variable
- app crashed on boot, wrong port, or failed health check
- plan, quota, or paused preview limit

Quote only the log lines that prove the cause. Redact tokens, passwords, connection strings, and private keys if they appear.

## Recommend the fix

Give the smallest next action:

- code or config change in the repo
- `set_env` for a missing non-secret or a secret the user provides
- `set_build_pack` when the pack is clearly wrong
- `deploy_project` after the user confirms a retry
- dashboard GitHub reconnect if the repo list is empty

Do not redeploy, roll back, or change env vars unless the user asks or agrees.

## What to return

Reply with:

- project slug and live URL if one exists
- failed deployment id and status
- likely cause in one or two sentences
- the evidence lines
- the recommended next step

Do not paste the full build log unless the user asks for it.
