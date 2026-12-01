# n8n

Use the MCP Client node:

- Endpoint URL: `https://sandbox.synura.dev/mcp`
- Transport: HTTP Streamable
- Authentication: OAuth2
  - Grant type: Authorization Code with PKCE (S256)
  - Client ID / Client Secret: from your dashboard

Add the redirect URI shown by n8n to your client in the dashboard if it is not registered.
Endpoints are discovered from `/.well-known/oauth-protected-resource`.
