[← Back to README](../README.md)

## Section 10: Non-Coding Agentic Use Cases

### Knowledge Management Workflows

Gemini CLI can read and write files via `read_file`, `write_file`, `replace`, and `run_shell_command`, making it capable of Obsidian vault operations. Unlike Codex's `apply_patch` (designed for code diffs), Gemini CLI's `write_file` and `replace` tools work naturally with prose documents.

**Vault workflow parity:** Creating prospect notes with frontmatter, updating client files, appending to daily notes, searching vault content — all work identically to Claude Code. The main difference is tool names (`Write` → `write_file`, `Edit` → `replace`).

**NotebookLM as a complement:** For knowledge synthesis tasks (turning 50 pages of meeting transcripts into a briefing), NotebookLM is a strong complement to Gemini CLI. Upload sources to NotebookLM for synthesis and audio overview generation; use Gemini CLI for structured vault operations.

### Business Process Automation

The pattern of "trigger phrase → gather context from multiple sources → process intelligently → write structured output" translates directly to Gemini CLI Skills. The SKILL.md format is nearly identical.

**Decision tree for non-coding automation:**

```
Does it need to run unattended on a schedule?
├── Yes, and it needs local file access → gemini -p + launchd
├── Yes, and it only needs Google services → Apps Script
├── Yes, and it needs both → Apps Script triggers gemini -p via webhook
└── No, it's interactive → Gemini CLI skill or command
```

### Comparison: Gems vs. Claude Projects vs. GEMINI.md

| Feature | Claude Projects | Gems | GEMINI.md |
|---|---|---|---|
| Platform | claude.ai (web) | gemini.google.com (web/mobile) | Gemini CLI (terminal) |
| Custom instructions | Yes — system prompt | Yes — natural language instructions | Yes — freeform markdown |
| Uploaded knowledge | Yes — project files up to 5 files/200K tokens | No — instruction-only (no file uploads to Gems) | Yes — unlimited via filesystem |
| Sharing | Team sharing in Claude for Work | Shareable via link (enterprise: org-wide) | Share via git/file sync |
| Use case | Deep work on specific topics | Quick personas/assistants | Developer/operations workflows |

---
