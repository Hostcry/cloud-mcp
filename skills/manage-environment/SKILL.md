---
name: manage-environment
description: Create, update, or remove HostCry Cloud environment variables and redeploy. Use when the user mentions env vars, secrets, API keys, database URLs, config, .env, or says the live app is missing configuration.
---

# Manage HostCry environment variables

Use the HostCry Cloud MCP connector. Environment changes redeploy the project. Treat every value as sensitive until proven otherwise.

## Identify the project

1. If the slug is unclear, call `list_projects` and confirm the target.
2. Call `get_project` so you know the live URL and current status.
3. Call `list_env`. Use the returned keys, secret flags, and uuids. Secret values are never returned.

## Add or update

For each change:

1. Confirm the key name with the user if it is ambiguous.
2. Ask the user for the value. Do not guess secrets, copy them from chat history into the reply, or reuse a value from another project.
3. Call `set_env` with `slug`, `key`, and `value`.
4. Set `isSecret: true` for passwords, tokens, private keys, webhook secrets, and connection strings.
5. When updating an existing variable, pass its `uuid` from `list_env`.

`set_env` starts a redeploy. After the last change, poll `wait_for_deployment` or `get_deployment` until the new deploy finishes. If it fails, switch to the diagnose-failed-deploy skill.

## Delete

1. Show the key name and whether it is secret. Do not show a value.
2. Ask the user to confirm deletion of that exact key.
3. Only then call `delete_env` with `slug`, `uuid`, and `confirm: true`.
4. Wait for the follow-up deploy and report the result.

Never call `delete_env` because a key looks unused.

## What to return

Reply with:

- project slug
- keys added, updated, or deleted
- whether each changed key is secret
- deploy status and live URL

Never print secret values, even if the user pasted them earlier. Say that the secret was written.
