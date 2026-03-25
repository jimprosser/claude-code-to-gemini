[← Back to README](../README.md)

## Section 15: Migration Checklist

### Phase 1: Gemini CLI Installation and Configuration

- [ ] **Install Gemini CLI:** `npm install -g @google/gemini-cli` or `brew install gemini-cli`
- [ ] **Authenticate:** Run `gemini` and sign in with Google (free tier: 1K req/day). Or set `GEMINI_API_KEY` env var.
- [ ] **Rename CLAUDE.md → GEMINI.md** at each level (global, project). Migration bridge: add `"context": {"fileName": ["CLAUDE.md", "GEMINI.md"]}` to settings so both filenames are discovered.
- [ ] **Translate settings.json:** Map `allowedTools` → policy TOML rules; `mcpServers` → `mcpServers` section (same JSON format). Add any desired settings from Gemini CLI's expanded options (UI, model, agents, etc.). Example policy rule (`~/.gemini/policies/allowed-tools.toml`):
  ```toml
  [[rule]]
  toolName = "run_shell_command"
  commandPrefix = ["git", "td", "obsidian", "node"]
  decision = "allow"
  priority = 10

  [[rule]]
  toolName = ["read_file", "glob", "grep_search", "list_directory"]
  decision = "allow"
  priority = 10

  [[rule]]
  toolName = "mcp_*"
  decision = "allow"
  priority = 10
  ```
- [ ] **Translate hooks:** Map `PreToolUse` → `BeforeTool`; `PostToolUse` → `AfterTool`. Consider using new lifecycle events (`SessionStart`, `BeforeModel`).
- [ ] **Create .geminiignore** from `.claudeignore` (same syntax, direct rename).
- [ ] **Migrate memory content:** Claude Code's structured memory files → organized sections in `~/.gemini/GEMINI.md`. Accept the loss of typed taxonomy; preserve the knowledge.

### Phase 2: Command and Skill Translation

- [ ] **Translate commands:** `.claude/commands/*.md` → `.gemini/commands/*.toml`. Convert markdown to TOML format, `$1`/`$2` → `{{args}}`, `` !`cmd` `` → `!{cmd}`, add `@{path}` file injections where useful.
- [ ] **Copy skills:** Move SKILL.md files to `.gemini/skills/<name>/SKILL.md`. Frontmatter works as-is. Update tool references in body (see Appendix A).
- [ ] **Translate agent definitions:** `.claude/agents/*.md` → `.gemini/agents/*.md`. Add `kind`, `model`, `max_turns`, `timeout_mins` frontmatter fields. Tool lists may need wildcard notation (`mcp_todoist_*` instead of "Todoist").
- [ ] **Test each command and skill** interactively before automating.

### Phase 3: MCP Connector Reconfiguration

- [ ] **Identify all `*.mcp.claude.com` URLs** — these are Anthropic-proxied and will not work.
- [ ] **For each Anthropic-proxied connector,** find the Gemini equivalent:
  - Gmail → Google Gmail MCP server with direct OAuth, or Extensions
  - Google Calendar → Google Calendar MCP server with direct OAuth
  - Google Drive → Google Drive MCP server with direct OAuth
  - Granola → Test direct auth against `mcp.granola.ai`; fallback to REST API
- [ ] **Local stdio MCP servers** (BlueBubbles, Telegram, custom) → **direct copy.** Translate config to Gemini CLI's `mcpServers` format.
- [ ] **Test each connector independently** before combining into skills/automations.

### Phase 4: Automation Migration

- [ ] **For each launchd automation,** create a Gemini CLI equivalent:
  - Replace `claude -p "prompt"` → `gemini -p "prompt"`
  - Replace `--model sonnet` → `-m gemini-2.5-flash`
  - Replace `--dangerously-skip-permissions` → `--yolo`
  - Replace `--max-budget-usd` → `timeout` command
  - Replace `--allowedTools` → policy TOML rules
- [ ] **Wrapper script template:** See Appendix C
- [ ] **State files** at `~/.local/state/<name>/` → work as-is
- [ ] **Logging** at `~/.local/log/<name>-<date>.log` → work as-is
- [ ] **Test each automation** manually before scheduling via launchd.

### Phase 5: Subagent Pattern Adaptation

- [ ] **Copy agent definitions** from `.claude/agents/` to `.gemini/agents/`
- [ ] **Add Gemini CLI-specific frontmatter:** `model`, `temperature`, `max_turns`, `timeout_mins`
- [ ] **Update tool scoping:** Translate category names to wildcard patterns or explicit tool lists
- [ ] **Test the morning sweep pattern** end-to-end: gather → classify → present → approve → dispatch → report

### Phase 6: Cloud Automation Setup (if needed)

- [ ] **For cloud-scheduled tasks,** create Apps Script projects with Gemini API integration
- [ ] **Set up triggers** using `ClockTriggerBuilder` for time-based automation
- [ ] **Store credentials** in `PropertiesService` (script properties for API keys)
- [ ] **Test quota limits** — consumer accounts have 90 min/day trigger runtime; Workspace gets 6 hr/day

### Phase 7: Testing and Validation

- [ ] **Interactive skill test:** Invoke each skill with original trigger phrases
- [ ] **Automation dry run:** Run each automation manually, check output and state files
- [ ] **Multi-agent test:** Run morning sweep, verify agent dispatch and result collection
- [ ] **MCP connectivity test:** Verify each connector independently
- [ ] **Policy test:** Verify `--yolo` automations run without prompts, interactive sessions prompt appropriately

### Phase 8: Known Gotchas

1. **Anthropic MCP proxy URLs don't work.** Every `*.mcp.claude.com` URL must be replaced with direct service authentication.
2. **No per-run budget cap.** Use `timeout` + `model.maxSessionTurns` as proxies.
3. **Commands are TOML, not markdown.** Format change for all custom commands.
4. **Memory is unstructured.** No typed taxonomy (user/feedback/project/reference). Facts append to GEMINI.md as free text.
5. **Subagents cannot recurse.** Subagents cannot spawn their own subagents. The flat triage→workers pattern is fine; deep hierarchies are not.
6. **Time triggers are ±15 minutes.** Apps Script time triggers fire within a 15-minute window. Don't use for precision scheduling.
7. **Policy engine is more powerful but more complex.** TOML policy rules with priority tiers replace Claude Code's simple `allowedTools` array. More to configure, more to get wrong.
8. **`--yolo` is CLI-only.** Cannot be set in settings.json. Must be passed as a flag to `gemini -p`.
9. **Context window is much larger.** 1M tokens (CLI) or 2M (API) vs. 200K. Compaction happens less frequently but `model.compressionThreshold` should be tuned.
10. **Free tier is generous.** 1,000 req/day with Google OAuth sign-in. Many automations can run at zero cost.
11. **Checkpointing exists.** Enable `general.checkpointing.enabled` for automatic file snapshots. No Claude Code equivalent — this is an upgrade.
12. **Browser agent is available.** Gemini CLI has an experimental browser agent for web automation. Claude Code has no equivalent.
13. **Extensions bundle MCP + skills + themes.** Gemini CLI's extension system (`gemini extensions install`) can install full packages. No Claude Code equivalent.
14. **Hooks are a superset.** 11 lifecycle events vs. Claude Code's 2. Consider `SessionStart` for setup scripts, `PreCompress` for context management.
15. **Folder trust system.** First run in a new directory triggers a trust prompt. Untrusted folders disable MCP servers, custom commands, extensions, and memory loading. Claude Code has `hasTrustDialogAccepted` but it's less restrictive. For automated setups, pre-configure `~/.gemini/trustedFolders.json`.
16. **No official Google MCP server for Workspace.** Google does NOT ship MCP servers for Gmail, Calendar, or Drive. Their Workspace integration uses proprietary Connected Apps (only available in Gemini web/mobile app, not CLI). For Gemini CLI, you need community MCP servers or direct API calls via `run_shell_command` + `curl`. This is the biggest architectural gap vs. Claude Code's proxied MCP connectors.

---
