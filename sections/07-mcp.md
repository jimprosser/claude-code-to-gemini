[← Back to README](../README.md)

## Section 7: MCP and External Tool Integration

| Claude Code | Gemini CLI Equivalent | Differences & Gotchas |
|---|---|---|
| **Anthropic-proxied MCP:** `gmail.mcp.claude.com`, `gcal.mcp.claude.com`, `gdrive.mcp.claude.com`. Auth handled by Anthropic's OAuth proxy. | **No Anthropic proxy equivalent.** Configure MCP servers directly with service credentials, or use Gemini's Connected Apps for Google services. | **This is the biggest migration task.** Every `*.mcp.claude.com` URL must be replaced. Google services may be available as Connected Apps (no MCP needed) or via third-party MCP servers with direct OAuth. |
| **Granola MCP:** `mcp.granola.ai/mcp` via HTTP. Auth through Anthropic proxy. | **Granola MCP:** Configure directly in settings.json. Test if `mcp.granola.ai` accepts direct API key auth. If not, use `run_shell_command` + `curl` to call Granola's REST API. | **Needs verification.** Whether Granola's MCP endpoint accepts direct auth or requires Anthropic's proxy is the key question. |
| **Local MCP (BlueBubbles, Telegram):** stdio servers spawned as child processes. Configured in project settings with `command`, `args`, `env`. | **Local MCP:** Identical model. Configure in `mcpServers` section with `command`, `args`, `env`, `cwd`. Optional `timeout`, `includeTools`/`excludeTools`. | **Direct migration.** Same protocol, same transport. Translate JSON config structure. **Extra:** Gemini CLI adds `includeTools`/`excludeTools` per server, `cwd` for working directory, and `timeout`. |
| **Todoist:** `td` CLI via Bash tool, or Todoist MCP as fallback. | **Todoist:** Same `td` CLI via `run_shell_command`, or configure Todoist MCP server directly in settings.json with API token. | **Identical.** CLI approach works as-is. MCP approach: configure with `httpUrl` or `url` pointing to Todoist's MCP endpoint with bearer token auth. |
| **Connected Apps:** N/A — Claude Code uses MCP for everything. | **Connected Apps:** Gemini app (web/mobile) has built-in connectors for Google Search, Maps, YouTube, Flights, Hotels, Extensions. These are NOT available in Gemini CLI. | **CLI vs. app split.** Connected Apps are a Gemini app feature, not a CLI feature. Gemini CLI uses MCP exclusively. If a client uses Gemini app for casual queries and Gemini CLI for automation, they get different tool sets. |
| **Google's official MCP servers:** N/A — Claude Code ecosystem. | **Google's MCP servers:** Google has released official MCP servers for several services. Check the `google-gemini` GitHub org for current offerings. Gemini CLI's extension system can bundle MCP servers. | **Actively expanding.** Google is building out its MCP server ecosystem. The `gemini extensions install` command can install MCP-bundled extensions from the registry at `geminicli.com/extensions.json`. |

### Per-Connector Migration Path

| Connector | Claude Code Config | Gemini CLI Config | Migration Notes |
|---|---|---|---|
| Gmail | `gmail.mcp.claude.com` (HTTP, Anthropic proxy) | Google Gmail MCP or Connected App | Need direct OAuth setup or Google Workspace MCP server |
| Google Calendar | `gcal.mcp.claude.com` (HTTP, Anthropic proxy) | Google Calendar MCP or Connected App | Same as Gmail — direct OAuth |
| Google Drive | `gdrive.mcp.claude.com` (HTTP, Anthropic proxy) | Google Drive MCP or Connected App | Same as Gmail — direct OAuth |
| Granola | `mcp.granola.ai` (HTTP, Anthropic proxy) | Configure `mcp.granola.ai` directly with API key | Test direct auth; fallback to REST API via shell |
| BlueBubbles (iMessage) | stdio, local process | stdio, local process — **direct copy** | Translate JSON config; same server binary |
| Telegram | stdio, local process | stdio, local process — **direct copy** | Translate JSON config; same server binary |
| Todoist | `td` CLI or Todoist MCP | `td` CLI or Todoist MCP — **direct copy** | CLI approach is identical; MCP needs direct token |
| Xero | MCP server | Same MCP server — **direct copy** | Configure in Gemini CLI settings.json |

---
