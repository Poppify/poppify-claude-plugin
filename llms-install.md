# Installing Poppify (for AI agents)

Poppify is a **remote MCP server** — nothing to clone, build or run locally.

- URL: `https://poppify.ai/mcp`
- Transport: streamable HTTP
- No API key or environment variable is needed to connect.

## Cline

Add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "poppify": {
      "type": "streamableHttp",
      "url": "https://poppify.ai/mcp"
    }
  }
}
```

## Any other MCP client

Add a remote (streamable HTTP) server named `poppify` at `https://poppify.ai/mcp`. Client-specific guides: https://poppify.ai/mcp/claude · https://poppify.ai/mcp/codex · https://poppify.ai/mcp/opencode · https://poppify.ai/mcp/antigravity · https://poppify.ai/mcp/others

## After connecting

1. Call `get_capabilities` to see the three families — AI Video, Motion, Slides — and what each costs.
2. Sign in with Google once. Claude Code and claude.ai do it through the connector: the first tool call answers 401 "needs authentication" — in Claude Code run `/mcp` → poppify → Authenticate — and every later call carries the account, with no `apiKey` to pass. Clients without OAuth: `account({register:{}})` returns a sign-in link (`signInUrl`) and a code; after the user signs in, `account({wallet:{action:"link", code}})` returns the `apiKey` to pass on every later call.
3. Planning, Motion cards, library music, publishing and scheduling are free; generation is priced in seeds and shown before anything is made.
