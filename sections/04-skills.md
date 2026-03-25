[← Back to README](../README.md)

## Section 4: Skills

| Claude Code | Gemini CLI Equivalent | Differences & Gotchas |
|---|---|---|
| **SKILL.md location:** On claude.ai: `/mnt/skills/user/<skill-name>/SKILL.md`. In Claude Code CLI: loaded via plugin system. | **SKILL.md location:** Discovery tiers (precedence): `.gemini/skills/` or `.agents/skills/` (workspace), `~/.gemini/skills/` or `~/.agents/skills/` (user), extension-bundled. | **Path mapping:** Cloud skills → `~/.gemini/skills/<skill-name>/SKILL.md`. Project skills → `.gemini/skills/<skill-name>/SKILL.md`. |
| **Frontmatter:** `name` (required), `description` (required — trigger conditions), `version` (optional). | **Frontmatter:** `name` (required), `description` (required — trigger conditions). No `version` field. | **Nearly identical.** Remove `version` if present (ignored anyway). `name` and `description` work identically. |
| **Activation:** Claude reads the description and matches against user requests using natural language understanding. Implicit invocation. | **Activation:** Same mechanism. Model calls `activate_skill` tool when task matches description. User sees confirmation prompt (name, purpose, directory path). Skill remains active for session duration. | **Behavioral parity.** Both use description-based implicit matching. **Extra in Gemini CLI:** User gets a confirmation prompt before skill activates — Claude Code activates silently. |
| **Skill management:** Platform-managed on claude.ai. Plugin install in CLI. | **Skill management:** CLI commands: `gemini skills list`, `gemini skills install <url|path>`, `gemini skills link <path>`, `gemini skills disable/enable <name>`. Interactive: `/skills list`, `/skills reload`. | **More explicit management.** Gemini CLI has install, link, enable/disable commands. Claude Code relies on platform management or manual file placement. |
| **Resource files:** `scripts/`, `references/`, `examples/` subdirectories alongside SKILL.md. | **Resource files:** Same convention. `scripts/`, `references/`, `assets/` subdirectories. Skill directory added to allowed file paths on activation. | **Direct copy works.** Directory structure is identical. |
| **Tool references in skills:** Skills reference tools by name in instruction text. No formal dependency declaration. | **Tool references in skills:** Same pattern. No formal dependency declaration (unlike Codex's `openai.yaml`). | **Direct copy works** for tool reference patterns. Translate Claude-specific tool names to Gemini equivalents (see Appendix A). |

### Worked Example: morning-sweep Command Annotation

The morning sweep is Claude Code's most complex command — it demonstrates subagent dispatch, multi-tool orchestration, triage classification, and parallel execution. Here's how each section maps to Gemini CLI.

```toml
# .gemini/commands/morning-sweep.toml
# → Claude Code uses .claude/commands/morning-sweep.md (markdown)
# → Gemini CLI uses TOML format
# → No frontmatter needed — TOML IS the config

description = "Daily task triage and dispatch"
prompt = """
# Morning Sweep
# → The full prompt body goes here as a TOML multi-line string

## Overview
You are running Jim's daily morning sweep. Your job is to triage his
task list, present a clear plan, get approval, then dispatch work to
specialized subagents in parallel.
# → works as-is

## Phase 1: Gather Context
# → works as-is conceptually, but MCP tool names may differ

### Pull today's tasks from Todoist
# → CHANGE: Claude Code uses `td` CLI via Bash. Gemini CLI can use the
#   same CLI if installed, OR configure Todoist MCP server in settings.json.
#   Tool name: `run_shell_command` for CLI, or `mcp_todoist_*` for MCP.

### Pull today's calendar
# → CHANGE: Claude Code uses Google Calendar MCP via Anthropic proxy
#   (gcal.mcp.claude.com). In Gemini CLI, configure Google Calendar
#   either as a Connected App or via a Google Calendar MCP server.
#   If using Gemini CLI's built-in Google integration, tool names
#   will differ from Claude's `gcal_list_events`, `gcal_list_calendars`.

### Pull recent Granola meetings
# → CHANGE: Claude Code uses mcp.granola.ai via Anthropic's OAuth proxy.
#   In Gemini CLI, configure Granola MCP directly with API credentials.
#   Test if mcp.granola.ai accepts direct auth. If not, use Granola's
#   REST API via run_shell_command + curl.

### Scan iMessage for stale logistics threads
# → CHANGE: Claude Code uses BlueBubbles MCP (stdio, local).
#   Direct copy — configure the same BlueBubbles MCP server in
#   Gemini CLI's settings.json mcpServers section. Translate JSON
#   config from Claude format to Gemini format (same fields).

## Phase 2: Classify Each Task
# → works as-is (pure reasoning, no tool dependencies)

## Phase 3: Present the Triage
# → works as-is (output formatting, no tool dependencies)

## Phase 4: Dispatch
# → CHANGE: Claude Code dispatches via the `Agent` tool with
#   subagent_type parameter. Gemini CLI dispatches via its built-in
#   agent delegation. Use @agent_name syntax or let the model
#   choose the right subagent based on task type.
#
# Subagent routing table — same agents, same structure:
# comms-agent → .gemini/agents/comms-agent.md
# calendar-agent → .gemini/agents/calendar-agent.md
# knowledge-agent → .gemini/agents/knowledge-agent.md
# research-agent → .gemini/agents/research-agent.md
# document-agent → .gemini/agents/document-agent.md
# task-agent → .gemini/agents/task-agent.md

## Phase 5: Report
# → works as-is
"""
```

**Summary of changes for morning-sweep translation:**
1. **Format:** Markdown → TOML (wrap prompt in multi-line string)
2. **Arguments:** `$1`/`$2` → `{{args}}` (morning-sweep takes no args, so N/A)
3. **MCP tool names:** Verify each MCP connector's tool names match between Claude and Gemini
4. **Subagent dispatch:** `Agent` tool → built-in agent delegation or `@agent_name` syntax
5. **CLI tools (td, obsidian):** Work as-is via `run_shell_command` if installed
6. **Behavioral instructions and rules:** Work as-is — copy directly

---
