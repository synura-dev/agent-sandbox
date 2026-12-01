# Setup prompt

The dashboard builds this prompt for you (one per client, with your real client_id and redirect URIs). Paste it into your AI agent. The client secret is shown once, on the page that creates the client; the saved prompt asks the agent to ask you for it. Never paste the secret into a public place and never put it on a command line.

```
Please configure this MCP server for me (OAuth authorization code flow).

MCP server URL: https://sandbox.synura.dev/mcp
client_id: <CLIENT_ID>
client_secret: <ask me for the secret; do not guess>
Registered redirect URIs: <the redirect URIs of this client, joined with " / ">

With Claude Code run:
  claude mcp add --transport http agent-sandbox https://sandbox.synura.dev/mcp --client-id <CLIENT_ID> --client-secret
The command asks for the client secret: paste the secret above when prompted (it is kept off the command line).

For Cursor, n8n or other clients: use the URL, client_id and client_secret above with OAuth 2.1 (PKCE S256), and add the redirect URI that client uses if it is not registered.
```

`--client-secret` takes no value: Claude Code prompts for it. For a non-interactive run, set the environment variable `MCP_CLIENT_SECRET` instead.
