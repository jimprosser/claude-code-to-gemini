[← Back to README](../README.md)

## Section 14: Enterprise Considerations

### Edition Comparison

| Feature | Gemini (free) | Google One AI Premium ($20/mo) | Gemini Business ($14/user/mo) | Gemini Enterprise ($30/user/mo) |
|---|---|---|---|---|
| Gemini in Gmail, Docs, Sheets, Slides, Meet | No | Personal use only | Yes — Workspace integration | Yes — Workspace integration |
| Gemini Advanced (2.5 Pro, Gems, files) | No | Yes | Yes | Yes |
| Gemini Live | Limited | Yes | Yes | Yes |
| NotebookLM Plus | No | Yes (100 notebooks) | Business features | Enterprise features + admin |
| Code Assist | No | No | No | Yes (Standard or Enterprise tier) |
| Admin controls | N/A | N/A | Workspace Admin Console | Full admin + DLP + audit |
| Data governance | Consumer ToS | Consumer ToS | Enterprise data processing | Enterprise + data residency |
| Gemini CLI | Free tier (1K req/day) | Free tier | Via Code Assist license | Via Code Assist license |

### Gemini CLI Enterprise Deployment

Gemini CLI supports enterprise deployment through:

1. **System settings files** (highest precedence):
   - macOS: `/Library/Application Support/GeminiCli/settings.json`
   - Linux: `/etc/gemini-cli/settings.json`
   - Override path via `GEMINI_CLI_SYSTEM_SETTINGS_PATH`

2. **Admin policy directory** with OS-level security:
   - macOS: `/Library/Application Support/GeminiCli/policies/`
   - Must be root-owned, not world-writable
   - TOML rules override all user/project policies

3. **Enterprise-specific settings:**
   - `enforcedAuthType` — force specific auth method (e.g., `"oauth-personal"`)
   - `admin.secureModeEnabled` — disallows YOLO mode and "Always allow"
   - `admin.extensions.enabled` — toggle extension system
   - `admin.mcp.enabled` — toggle MCP support
   - `admin.mcp.config` — centrally managed MCP server config
   - `admin.skills.enabled` — toggle skill system

4. **Code Assist license** for paid Gemini CLI usage:
   - Set `GOOGLE_CLOUD_PROJECT` env var to the licensed GCP project
   - Unlocks paid-tier models and higher rate limits

### Gemini Code Assist

Code Assist is Google's IDE-integrated AI coding assistant. It's distinct from Gemini CLI.

| Feature | Claude Code | Gemini Code Assist |
|---|---|---|
| **Interface** | CLI (terminal) | IDE extension (VS Code, JetBrains, Cloud Shell Editor) |
| **Code generation** | Full-file generation, multi-file edits | Inline completion, chat, transformation |
| **Repository context** | CLAUDE.md, file reading, grep | Code customization with repo indexing |
| **Enterprise** | Team plan, SSO | Workspace/Cloud organization management |
| **Pricing** | Per-API-usage or subscription | Standard: $19/user/mo; Enterprise: $45/user/mo |
| **CLI component** | Is the CLI | Gemini CLI is separate but complementary |

### NotebookLM / NotebookLM Enterprise

NotebookLM is a knowledge synthesis tool — not a direct Claude Code equivalent, but a powerful complement for research and briefing preparation.

| Feature | Consumer | Enterprise |
|---|---|---|
| Source uploads | Up to 50 sources per notebook | Same + organizational data sources |
| Source types | PDFs, Docs, Slides, web URLs, text, YouTube, audio | Same + potentially internal data sources |
| Audio overview | Yes — AI-generated podcast-style summaries | Yes |
| Sharing | Link sharing | Organizational sharing, admin controls |
| Data governance | Consumer ToS | Enterprise data processing, no training |
| NotebookLM Plus | 100 notebooks, 300 sources per notebook | Included with Enterprise |

**Mapping to Claude Code:** NotebookLM fills a gap that Claude Code handles differently. Where Claude Code loads vault files into context for synthesis, NotebookLM provides a dedicated UI for source management and synthesis. For pre-meeting research or competitive briefings, NotebookLM can produce high-quality summaries from uploaded sources. The output can then be saved to the vault via Gemini CLI.

### Workspace AI Feature Matrix

| App | Feature | What It Does |
|---|---|---|
| Gmail | Help me write | Draft, refine, formalize, shorten emails |
| Gmail | Summarize thread | Condense long email threads |
| Docs | Help me write | Generate, rewrite, summarize content |
| Docs | Summarize document | Overview of long documents |
| Sheets | Help me organize | Generate formulas, pivot tables, charts |
| Sheets | Sidebar chat | Ask questions about data |
| Slides | Create image | Generate images for presentations |
| Slides | Generate slides | Create slide content from prompts |
| Meet | Take notes | Automated meeting summaries |
| Meet | Translate captions | Real-time caption translation |
| Chat | Summarize space | Condense conversation history |

---
