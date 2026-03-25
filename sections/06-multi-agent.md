[← Back to README](../README.md)

## Section 6: Multi-Agent / Subagent Patterns

| Claude Code | Gemini CLI Equivalent | ADK Equivalent | Differences & Gotchas |
|---|---|---|---|
| **Dispatch model:** Parent uses `Agent` tool to spawn subagents. Each defined in `~/.claude/agents/*.md`. Parent passes detailed prompt. Subagents run in fresh context windows. | **Dispatch model:** Parent invokes agents via built-in delegation or `@agent_name` syntax. Each defined in `.gemini/agents/*.md` or `~/.gemini/agents/*.md`. Independent context windows with isolated tools. | **`Agent` class** with `sub_agents` list. `ParallelAgent`, `SequentialAgent`, `LoopAgent` for orchestration patterns. Deploy to Agent Engine (Vertex AI) for production. | **Gemini CLI is the direct match** for interactive use. ADK is for production/cloud deployments with formal orchestration patterns. |
| **Parallel execution:** Multiple subagents run simultaneously. No documented concurrency limit. Results collected and presented when all complete. | **Parallel execution:** Supported. Model can dispatch multiple agents. Subagents cannot spawn their own subagents (recursion blocked). | **`ParallelAgent`:** Explicit parallel dispatch with defined sub_agents list. Results aggregated. | **Recursion difference:** Gemini CLI blocks subagent recursion. Claude Code doesn't document a restriction. For the flat triage→workers pattern, this doesn't matter. |
| **Tool scoping:** `tools` frontmatter in agent markdown (e.g., `Gmail, Granola, Calendar, Bash`). Agent only has listed tools. | **Tool scoping:** `tools` frontmatter with wildcard support (`*`, `mcp_*`, `mcp_server_*`). Inherits all tools if `tools` is omitted. Settings overrides available per agent. | **Tool scoping:** Defined per agent in constructor. Each agent has its own tool list. | **More flexible in Gemini CLI.** Wildcard patterns like `mcp_todoist_*` scope to all tools from a specific MCP server. Claude Code uses category names. |
| **Agent config:** `name`, `description`, `tools` in frontmatter. Model and limits inherited from parent. | **Agent config:** `name`, `description`, `kind`, `tools`, `model`, `temperature`, `max_turns` (default 30), `timeout_mins` (default 10) in frontmatter. Overridable in settings.json. | **Agent config:** Constructor params including `model`, `instruction`, `tools`, `sub_agents`, `output_key`. | **Gemini CLI agents are more configurable.** You can set model, temperature, turn limits, and timeouts per agent — Claude Code uses global defaults. |
| **Built-in agents:** None — all user-defined. | **Built-in agents:** `codebase_investigator`, `cli_help`, `generalist_agent`, `browser_agent` (experimental). Custom agents override built-in names. | **Built-in agents:** None — all code-defined. | **Gemini CLI ships with useful defaults** that Claude Code doesn't. `codebase_investigator` is particularly useful for code-heavy projects. |
| **Communication:** Subagents return results to parent. No inter-agent messaging. All coordination through parent. | **Communication:** Same hub-and-spoke pattern. `complete_task` tool returns result to parent. No inter-agent messaging. | **Communication:** Shared `session.state` dict for passing data between agents. Parent orchestration. | **ADK adds shared state** — agents can read/write a shared state dictionary, enabling data passing without explicit prompt injection. Claude Code and Gemini CLI both rely on explicit context in dispatch prompts. |

### Morning Sweep Architecture in Gemini CLI

```
gemini (interactive) ← morning-sweep command
│
├── Phase 1-3: Single-agent reasoning (gather, classify, present)
│   Uses: MCP tools (Todoist, Calendar, Granola, iMessage)
│
├── Human approval gate ("go" / "go green" / "go 1,3,5")
│
└── Phase 4: Parallel subagent dispatch
    ├── @comms-agent → email drafts, iMessage replies
    ├── @calendar-agent → scheduling, availability
    ├── @knowledge-agent → Obsidian updates
    ├── @research-agent → web research
    ├── @document-agent → reports, memos
    └── @task-agent → Todoist cleanup
```

**Key architectural decision:** Run the morning sweep interactively in Gemini CLI (not headless), because the approval gate between Phase 3 and Phase 4 requires human input. This is the same pattern as Claude Code — the sweep is interactive, not automated.

---
