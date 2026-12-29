# HostCry Cloud

HostCry Cloud lets an AI agent deploy a GitHub repository to a live HTTPS site. Connect this plugin, sign in with your Hostcry account, and the agent can list projects, create apps, deploy, read logs, and manage environment variables.

MCP URL: https://cloud.hostcry.com/mcp
Docs: https://cloud.hostcry.com/docs/mcp
Privacy: https://cloud.hostcry.com/privacy-policy
Terms: https://cloud.hostcry.com/terms-of-service
Support: https://cloud.hostcry.com/support

You need a HostCry Cloud account. Connect GitHub in the dashboard before creating a project. OAuth is preferred. A personal token also works as a Bearer header.

## Connect

Add this remote MCP server:

```json
{
  "mcpServers": {
    "hostcry": {
      "url": "https://cloud.hostcry.com/mcp"
    }
  }
}
```

Sign in when the client asks. Then ask the agent to list your Hostcry projects or deploy a GitHub repo.

## Skills

- `deploy-hostcry` — create a project from GitHub and wait for the live URL
- `diagnose-failed-deploy` — read failed deploy logs and name the likely cause
- `manage-environment` — add, update, or delete env vars without exposing secrets
- `rollback-release` — restore a previous production image after confirmation
- `manage-previews` — enable, inspect, retry, or destroy pull request previews
- `operate-live-project` — check status, redeploy, restart, stop, or delete a project

## Tools

The server can read account and project status, create and deploy projects, manage environment variables, and handle previews and rollbacks. Delete, stop, rollback, and destroy preview require confirmation. Secret environment values can be written and are never read back.
