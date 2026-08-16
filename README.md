# Ocean MCP

Plugin/client config for Ocean's MCP server at `https://api.ocean.security/mcp`
(streamable HTTP, OAuth 2.1 or `X-Api-Key`).

## Layout

```
.codex-plugin/plugin.json   plugin manifest (name, version, description, interface)
.mcp.json                   server definition — also read by Claude Code as project scope
assets/                     logo + screenshots referenced by interface
```

Once the MCP connection is registered in ChatGPT developer mode, add `.app.json` with the
returned id and point the manifest at it with `"apps": "./.app.json"`:

```json
{ "apps": { "ocean": { "id": "asdk_app_…" } } }
```

## Codex

```bash
codex plugin install https://github.com/Ocean-Security/Ocean-MCP
```

Or point at a local clone. First tool call runs the OAuth flow (Descope is the authorization
server) and opens a browser for consent.

To skip OAuth with an Ocean API key, add to `~/.codex/config.toml`:

```toml
[mcp_servers.ocean]
url = "https://api.ocean.security/mcp"
env_http_headers = { "X-Api-Key" = "OCEAN_API_KEY" }
```

## Claude Code

`.mcp.json` uses the same schema Claude Code expects. Run `claude` from this directory and
approve the project-scoped server, or install it globally:

```bash
claude mcp add --transport http --scope user ocean https://api.ocean.security/mcp
```

Check status with `/mcp`; re-run auth from the same menu. For an API key instead:

```bash
claude mcp add --transport http --scope user ocean https://api.ocean.security/mcp \
  --header "X-Api-Key: $OCEAN_API_KEY"
```

## Other clients

Any client with streamable-HTTP transport works. Point it at `https://api.ocean.security/mcp`;
OAuth discovery is served from `/.well-known/oauth-protected-resource/mcp`.

## Tools

`list_threats`, `get_threat`, `get_threat_metrics_summary`, `list_phishing_reports`,
`get_phishing_report`, `get_phishing_report_stats`, `list_allow_deny_entries`,
`query_decision_center`.

Server source: `Ocean/src/go/api/mcp`.
