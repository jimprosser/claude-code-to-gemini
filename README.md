# Claude Code → Gemini Ecosystem Translation Mapping

A comprehensive, field-level mapping between [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and Google's AI stack — [Gemini CLI](https://github.com/google-gemini/gemini-cli), [Apps Script](https://developers.google.com/apps-script), [ADK](https://google.github.io/adk-docs/), and the broader Gemini ecosystem — for practitioners migrating AI-agent operations stacks.

**This is not a feature comparison.** It's a working reference that documents how every major system-level concept in Claude Code maps to its Google equivalent — including exact config field names, CLI flags, file paths, policy engine syntax, and behavioral gotchas that only surface in practice.

**Last verified:** 2026-03-17
**Covers:** Claude Code (Sonnet 4.x / Opus 4.x era) and Gemini CLI (current), Gemini 2.5/3.x models

## Who this is for

You've built something on Claude Code — skills, automations, MCP integrations, subagent dispatch patterns — and now you need to transpose that system onto a client or team running Google's stack. This document makes that transposition efficient instead of painful.

## The core insight

**Claude Code is monolithic. Google's equivalent is distributed.** Claude Code is one tool — configuration, automation, multi-agent dispatch, MCP integration, and interactive use all happen in a single CLI agent. Google spreads this across Gemini CLI (closest 1:1 match), Apps Script (cloud automation), ADK (multi-agent orchestration), Cloud Functions (serverless scheduling), Vertex AI (enterprise deployment), Gems (custom instructions), and NotebookLM (knowledge synthesis).

**The surprise finding:** Gemini CLI is far closer to Claude Code than expected. It has GEMINI.md (≈ CLAUDE.md), SKILL.md files with the same frontmatter schema, MCP support with the same transport types, subagent definitions in markdown, headless mode (`gemini -p`), a policy engine, custom commands, hooks, and a memory system. The Gemini CLI sections are near-1:1 mapping exercises. The Apps Script, ADK, and Cloud sections cover the distributed layer that has no single Claude Code equivalent.

## Document structure

### Sections (concept mapping)

| # | Section | What it covers |
|---|---------|---------------|
| 1 | [Executive Summary](sections/01-executive-summary.md) | Paradigm overview, key behavioral differences |
| 2 | [Architecture Overview](sections/02-architecture.md) | Component map, decision framework for which Google product to use |
| 3 | [Configuration & Project Setup](sections/03-configuration.md) | CLAUDE.md → GEMINI.md, settings, MCP config, permissions, hooks, memory |
| 4 | [Skills](sections/04-skills.md) | SKILL.md format, discovery, activation, worked example |
| 5 | [Automation & Scheduling](sections/05-automation.md) | `claude -p` → `gemini -p`, three-tier automation framework |
| 6 | [Multi-Agent / Subagent Patterns](sections/06-multi-agent.md) | Dispatch models, parallel execution, ADK comparison |
| 7 | [MCP & External Tools](sections/07-mcp.md) | Transport types, per-connector migration path |
| 8 | [Tool Calling](sections/08-tool-calling.md) | Read/Write/Edit/Glob/Grep → Gemini equivalents, API schema differences |
| 9 | [Context Management](sections/09-context.md) | Window sizes (200K vs 1M+), compaction, caching |
| 10 | [Non-Coding Use Cases](sections/10-non-coding.md) | Knowledge management, business automation, Gems vs Projects |
| 11 | [Apps Script Deep Dive](sections/11-apps-script.md) | Triggers, quotas, Gemini API from Apps Script, state persistence |
| 12 | [iOS/Mobile Integration](sections/12-mobile.md) | Gemini Live, Shortcuts → Apps Script bridge |
| 13 | [Enterprise Considerations](sections/13-enterprise.md) | Editions, admin controls, Code Assist, NotebookLM Enterprise |
| 14 | [Migration Checklist](sections/14-migration-checklist.md) | Step-by-step with phases, gotchas list |

### Appendices (copy-paste references)

| # | Appendix | What it covers |
|---|----------|---------------|
| A | [Tool Translation Reference](appendices/a-tool-translation.md) | Parameter-level mapping for every Claude Code tool |
| B | [Starter settings.json](appendices/b-starter-settings.md) | Drop-in Gemini CLI config template |
| C | [Automation Wrapper Script](appendices/c-automation-wrapper.md) | Shell script template replacing `claude -p` with `gemini -p` |
| D | [Skill Translation Example](appendices/d-skill-translation.md) | Complete before/after of morning sweep command + comms agent |
| E | [Apps Script Template](appendices/e-apps-script-template.md) | Runnable Apps Script project for cloud automation |
| F | [Flag Cheat Sheet + Model Mapping](appendices/f-flag-cheatsheet.md) | CLI flags, model equivalents, pricing comparison |

## Quick start

If you're in a hurry:
1. Start with the [Architecture Overview](sections/02-architecture.md) to understand which Google product maps to what
2. Read the [Migration Checklist](sections/14-migration-checklist.md) for the full step-by-step
3. Use the [Flag Cheat Sheet](appendices/f-flag-cheatsheet.md) to translate your automation scripts

## Contributing

This is a living document. These tools ship breaking changes weekly — corrections, updates, and additions are welcome. Open a PR or issue.

## License

[MIT](LICENSE)

---

Built by [Jim Prosser](https://tamalpaisstrategies.com) / [Person Familiar](https://personfamiliar.substack.com)
