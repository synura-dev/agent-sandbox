# Agent Sandbox

Isolated Linux sandboxes for AI agents to run risky or everyday tasks. Your agent connects to one remote MCP endpoint and gets tools to create sandboxes, run commands, and manage files.

Endpoint: `https://sandbox.synura.dev/mcp` (Streamable HTTP, OAuth 2.1 with PKCE; discovery at `/.well-known/oauth-protected-resource`)

## Quick start

1. Sign in with GitHub or Google at https://sandbox.synura.dev/login.
2. In the dashboard, create an MCP client. You get a `client_id` and a one-time secret.
3. Connect your agent: press "Copy setup prompt" and paste it to your agent, or use a config in [configs/](configs/) ([Claude Code](configs/claude-code.md), [Cursor](configs/cursor.json), [n8n](configs/n8n.md), [Claude Desktop](configs/claude-desktop.md)). Template: [setup-prompt.md](setup-prompt.md).

## Tools

- Sandboxes: `sandbox_create`, `sandbox_delete`, `list`, `inspect`, `start`, `stop`, `restart`, `logs`, `stats`, `quota`
- Commands: `exec` (argv, no shell)
- Files: `file_read`, `file_write`, `file_list`
- Background jobs: `job_start`, `job_status`, `job_logs`, `job_kill`

See [examples/](examples/) for prompts.

## Security model

- Each sandbox is isolated; sandboxes cannot reach each other or the host.
- Outbound network traffic goes through a proxy.
- You only see and control your own sandboxes.
- Access uses OAuth 2.1 with PKCE; keep your client secret private.

## Plans, limits and opening hours

A free plan exists. Resource limits depend on your plan and can change; check your dashboard. During the free campaign the service may be open only during certain hours each day; this is a policy of the campaign, shown on the site.

## Links

Site and dashboard: https://sandbox.synura.dev. Security reports: [SECURITY.md](SECURITY.md). License: [MIT](LICENSE).
