[← Back to README](../README.md)

## Section 8: Tool Calling and Function Definitions

| Claude Code Tool | Gemini CLI Equivalent | Translation Notes |
|---|---|---|
| `Read` — dedicated file reading tool. Absolute paths, optional offset/limit. Supports images, PDFs, notebooks. | `read_file` — params: `file_path`, `start_line`, `end_line`. Reads text, images, audio, PDF. | **Near-identical.** `Read` → `read_file`. Both support line ranges. Both handle binary formats. |
| `Write` — create/overwrite files. Absolute paths. | `write_file` — params: `file_path`, `content`. | **Direct equivalent.** `Write` → `write_file`. |
| `Edit` — surgical string replacement. Find `old_string`, replace with `new_string`. Uniqueness requirement. | `replace` — params: `file_path`, `instruction`, `old_string`, `new_string`, `allow_multiple`. | **Near-identical.** `Edit` → `replace`. Gemini CLI adds `instruction` (natural language description of intent) and `allow_multiple` (replace all occurrences). Claude Code's `replace_all` parameter maps to `allow_multiple`. |
| `Glob` — file pattern matching. Returns sorted file paths. | `glob` — params: `pattern`, `dir_path`, `case_sensitive`, `respect_git_ignore`, `respect_gemini_ignore`. | **Direct equivalent** with more parameters. Claude Code's `pattern` + `path` map directly. |
| `Grep` — regex content search. Multiple output modes. | `grep_search` — params: `pattern`, `dir_path`, `include`, `exclude_pattern`, `names_only`, `max_matches_per_file`, `total_max_matches`. | **Direct equivalent** with more filtering options. Claude Code's regex patterns work as-is. |
| `Bash` — shell command execution. 2-min default timeout. | `run_shell_command` — params: `command`, `description`, `dir_path`, `is_background`. | **Direct equivalent.** `Bash` → `run_shell_command`. Gemini CLI adds `description` (shown to user) and `is_background` (async execution). |
| `WebSearch` — returns search results with links. | `google_web_search` — params: `query`. Built-in Google Search grounding. | **Enhanced.** Gemini CLI uses Google Search directly — higher quality results than Claude Code's search tool. |
| `WebFetch` — fetches URL content, processes with small model. | `web_fetch` — params: `prompt`. Fetches URL content. | **Similar but different API.** Claude Code takes a URL; Gemini CLI takes a prompt that includes the URL. Gemini CLI warns that `web_fetch` can access localhost. |
| `Agent` — spawns subagents with specific types and prompts. | Built-in agent delegation — model decides or `@agent_name` forces. `complete_task` returns results to parent. | **Different dispatch mechanism.** Claude Code explicitly names a `subagent_type`; Gemini CLI uses natural language routing or `@` prefix. |
| `AskUserQuestion` — prompts user for input. | `ask_user` — params: `questions`. | **Direct equivalent.** In headless mode, both treat this as a denial/skip. |
| N/A | `activate_skill` — loads a SKILL.md by name. | **New in Gemini CLI.** No Claude Code equivalent — Claude activates skills implicitly. |
| N/A | `save_memory` — persists facts to GEMINI.md. | **New in Gemini CLI.** Claude Code's memory is managed externally (Write tool to memory files). |
| N/A | `enter_plan_mode` / `exit_plan_mode` — switches to read-only planning. | **New in Gemini CLI.** Claude Code has plan mode via the `EnterPlanMode` tool, but it's less formally integrated. |
| N/A | `write_todos` — internal subtask tracking. | **New in Gemini CLI.** Similar to Claude Code's TaskCreate/TaskUpdate but built into the tool system. |
| N/A | `get_internal_docs` — accesses Gemini CLI's own documentation. | **New in Gemini CLI.** Self-documenting tool — no Claude Code equivalent. |
| N/A | `list_directory` — lists files/subdirs in a directory. | **New in Gemini CLI.** Claude Code would use `Bash` with `ls` for this. |
| N/A | `read_many_files` — batch file reading with include/exclude patterns. | **New in Gemini CLI.** Claude Code reads files one at a time or uses the Agent tool for batch operations. |

### Gemini API Function Calling Schema (for Apps Script / ADK)

When calling the Gemini API directly (from Apps Script, Cloud Functions, or ADK), function declarations use this format:

```json
{
  "tools": [{
    "function_declarations": [{
      "name": "search_emails",
      "description": "Search Gmail for messages matching a query",
      "parameters": {
        "type": "object",
        "properties": {
          "query": {
            "type": "string",
            "description": "Gmail search query"
          },
          "max_results": {
            "type": "integer",
            "description": "Maximum number of results"
          }
        },
        "required": ["query"]
      }
    }]
  }]
}
```

**vs. Claude API tool_use format:**
```json
{
  "tools": [{
    "name": "search_emails",
    "description": "Search Gmail for messages matching a query",
    "input_schema": {
      "type": "object",
      "properties": {
        "query": { "type": "string", "description": "Gmail search query" },
        "max_results": { "type": "integer", "description": "Maximum" }
      },
      "required": ["query"]
    }
  }]
}
```

**Key differences:** (1) Claude uses `input_schema` at the tool level; Gemini nests under `function_declarations[].parameters`. (2) Gemini uses OpenAPI 3.0 Schema with UPPERCASE type names (`STRING`, `INTEGER`, `OBJECT`, `ARRAY`, `BOOLEAN`, `NUMBER`); Claude uses standard JSON Schema with lowercase types (`string`, `integer`, `object`). (3) Gemini supports up to 512 function declarations per request. (4) Tool calling mode: Gemini uses `toolConfig.functionCallingConfig.mode` (`AUTO`/`ANY`/`NONE`/`VALIDATED`); Claude uses `tool_choice.type` (`auto`/`any`/`tool`).

---
