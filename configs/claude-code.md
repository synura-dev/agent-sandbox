# Claude Code

```
claude mcp add --transport http agent-sandbox https://sandbox.synura.dev/mcp --client-id <CLIENT_ID> --client-secret
```

`--client-secret` has no value on the command line: Claude Code prompts for the secret, so it stays out of your shell history. For a non-interactive run, set the environment variable `MCP_CLIENT_SECRET` instead.

Then a browser opens to sign in. Run `/mcp` to check the status. The redirect URI Claude Code uses is a local `http://localhost` address (any port); add it to your client in the dashboard if it is not registered.
