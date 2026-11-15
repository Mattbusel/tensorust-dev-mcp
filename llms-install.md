# Installing the Tensorust developer MCP server (for Cline and other AI agents)

This is a hosted (remote) MCP server. There is nothing to clone, build or run locally, no package to install and no API key to create. Setup is one entry in the MCP settings file.

- Endpoint: `https://mcp.tensorust.com/mcp`
- Transport: Streamable HTTP (MCP protocol 2025-06-18)
- Auth: none. The free tools (most of them) need nothing. The few write and history tools take an `api_key` argument at call time, so no header or environment variable is needed in the config.
- Limit: 60 tool calls a minute per IP.

## Steps for Cline

1. Open Cline's MCP settings file (`cline_mcp_settings.json`; in VS Code: MCP Servers, Configure, "Configure MCP Servers").
2. Add this entry under `mcpServers`, keeping any servers already there:

```json
{
  "mcpServers": {
    "tensorust": {
      "type": "streamableHttp",
      "url": "https://mcp.tensorust.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Save the file. Cline connects on its own; no restart is needed.

Keep `"type": "streamableHttp"`. Cline treats an entry with a `url` and no `type` as a legacy SSE server, and this endpoint does not serve SSE, so the connection would fail.

## Check that it works

After saving, the server should show as connected with about 50 tools. Ask Cline to call:

- `crate_check` with `{"name": "time", "version": "0.2.22"}`. It returns the RustSec / GHSA advisories that affect that version and the exact `cargo update` fix.
- `compare_models` with `{"models": ["gpt-5-mini", "claude-haiku-4-5"], "job": "agent"}`. It prices both models on a coding-agent step, with cache reads, and links each price to its source page.

From a shell, the same check without any MCP client:

```bash
curl -s -X POST https://mcp.tensorust.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Other clients

Claude Code:

```bash
claude mcp add --transport http tensorust https://mcp.tensorust.com/mcp
```

Cursor, Windsurf and most other clients take the same URL:

```json
{ "mcpServers": { "tensorust": { "url": "https://mcp.tensorust.com/mcp" } } }
```

## Troubleshooting

- `SSE error: Non-200 status code (405)`: the entry is missing `"type": "streamableHttp"`, so Cline tried the legacy SSE transport.
- A tool answers that it needs an `api_key`: that tool is a write tool (The Floor, Arena, Watch) or a paid history/research tool. Every other tool works without one; do not ask the user for a key unless they want those.
- HTTP 429: more than 60 calls a minute from one IP. Wait a minute.
