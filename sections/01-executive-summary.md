[← Back to README](../README.md)

## Section 1: Executive Summary

This document maps every major system-level concept in Claude Code to its Google/Gemini equivalent, including behavioral differences and gotchas that surface in practice. It exists to enable efficient transposition of Claude Code-based operations systems onto clients running Google's AI stack.

**The fundamental paradigm difference:** Claude Code is a monolithic CLI agent — one tool handles configuration, automation, multi-agent dispatch, MCP integration, and interactive use. Google's equivalent functionality is distributed across multiple products: Gemini CLI (closest 1:1 match for developer workflows), Apps Script (cloud automation), ADK (multi-agent orchestration), Cloud Functions (serverless scheduling), Vertex AI (enterprise model access), Gems (custom instructions), NotebookLM (knowledge management), and Workspace Studio (no-code automation). This document tells you which Google product to use for each Claude Code pattern, and when to combine them.

**The surprise finding:** Gemini CLI is far closer to Claude Code than expected. It has GEMINI.md (≈ CLAUDE.md), SKILL.md files with the same frontmatter schema, MCP support with the same transport types, subagent definitions in markdown files, headless mode (`gemini -p`), a policy engine, custom commands, hooks, extensions, checkpointing, and even a memory system. The Gemini CLI sections of this document are near-1:1 mapping exercises. The Apps Script, ADK, and Cloud sections cover the distributed automation layer that has no single Claude Code equivalent.

**Behavioral difference worth noting upfront:** Claude models tend toward higher first-attempt accuracy on complex reasoning tasks; Gemini models are faster and have larger context windows (up to 2M tokens on Gemini 2.5 Pro vs. 200K on Claude). Gemini CLI's policy engine is more formal than Claude Code's permission model (TOML-based rules with priority tiers vs. a flat `allowedTools` array). Google's free tier for Gemini CLI is generous (1,000 requests/day with OAuth sign-in), which changes the economics of automation.

---
