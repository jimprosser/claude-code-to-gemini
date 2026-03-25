[← Back to README](../README.md)

## Section 2: Architecture Overview

### Component Map

| Claude Code Concept | Primary Gemini Equivalent | Secondary / Alternative | When to Use Which |
|---|---|---|---|
| Claude Code CLI (interactive) | **Gemini CLI** (`gemini`) | Gemini app (web/mobile) | Gemini CLI for terminal-based workflows; Gemini app for casual use |
| `claude -p` (headless) | **`gemini -p`** (headless) | Apps Script + Gemini API | `gemini -p` for local automation; Apps Script for cloud-based |
| CLAUDE.md | **GEMINI.md** | — | Direct rename + minor adjustments |
| `.claude/settings.json` | **`~/.gemini/settings.json`** | — | Same concept, JSON format in both |
| `.claude/commands/*.md` | **`.gemini/commands/*.toml`** | — | TOML format, `{{args}}` instead of `$1` |
| `.claude/agents/*.md` | **`.gemini/agents/*.md`** | ADK `Agent` classes | Gemini CLI agents for local; ADK for cloud/production |
| SKILL.md (claude.ai) | **`.gemini/skills/*/SKILL.md`** | — | Nearly identical format |
| MCP servers | **MCP servers** (same protocol) | Connected Apps (Gemini app) | MCP for CLI; Connected Apps for Gemini web/mobile |
| `--dangerously-skip-permissions` | **`--yolo`** / `--approval-mode=yolo` | Policy engine TOML rules | `--yolo` for headless; policies for granular control |
| Agent tool (subagents) | **Built-in subagents** + custom agents | ADK `ParallelAgent` / `SequentialAgent` | CLI agents for interactive; ADK for production orchestration |
| launchd + `claude -p` | **launchd + `gemini -p`** | Cloud Scheduler + Cloud Functions | Local: same pattern; Cloud: Apps Script or Cloud Functions |
| Hooks (PreToolUse, PostToolUse) | **Hooks** (BeforeTool, AfterTool, +9 more) | — | Gemini CLI hooks are a superset of Claude Code hooks |
| Memory system (`~/.claude/projects/*/memory/`) | **`/memory` commands** + `save_memory` tool | GEMINI.md manual edits | Gemini CLI memory appends to GEMINI.md; less structured than Claude Code |
| `--max-budget-usd` | **No equivalent** | `timeout` + `model.maxSessionTurns` | Use time-based limits as proxy |
| WebFetch / WebSearch | **`google_web_search`** + `web_fetch` | — | Built-in tools in Gemini CLI |
| Claude Projects (claude.ai) | **Gems** | Google AI Studio | Gems for custom instructions; AI Studio for API prototyping |
| Claude Artifacts | **No direct equivalent** | Google AI Studio | — |

### Decision Framework: Which Google Product?

```
Is the task developer/terminal-oriented?
  ├── Yes → Gemini CLI
  │     ├── Interactive? → gemini (standard mode)
  │     ├── Automated/headless? → gemini -p
  │     └── Needs subagents? → .gemini/agents/*.md
  │
  └── No → Which layer?
        ├── Cloud automation (scheduled, serverless)
        │     ├── Simple triggers (time, spreadsheet, form) → Apps Script
        │     ├── Complex orchestration → Cloud Functions + Cloud Scheduler
        │     └── Multi-agent production → ADK + Agent Engine (Vertex AI)
        │
        ├── Knowledge management
        │     ├── Source synthesis + audio → NotebookLM
        │     └── Vault/file operations → Gemini CLI + filesystem
        │
        ├── Enterprise Workspace AI
        │     ├── Email/Docs/Sheets/Slides → Gemini for Workspace (built-in)
        │     ├── Custom Workspace automation → Apps Script
        │     └── Admin control → Workspace Admin Console
        │
        └── Mobile / casual
              └── Gemini app (iOS/Android)
```

---
