[← Back to README](../README.md)

## Section 9: Context Management

| Feature | Claude Code | Gemini CLI | Gemini API |
|---|---|---|---|
| **Context window** | 200K tokens (Opus/Sonnet) | 1M tokens (Gemini 2.5 Pro/Flash, Gemini 3 Pro) | Up to 2M tokens (Gemini 2.5 Pro via API) |
| **Context compaction** | Automatic — compresses prior messages as context fills. User informed when compaction occurs. | Automatic — `model.compressionThreshold` (default 0.5 of window). `/compress` command for manual. `PreCompress` hook for custom behavior. | N/A (managed by application) |
| **Auto-context** | CLAUDE.md + MEMORY.md loaded at session start. Files loaded on-demand by tools. | GEMINI.md chain loaded at start. Directory tree included by default (`context.includeDirectoryTree`). JIT context loading when tools access new directories. Discovery of up to 200 dirs (`context.discoveryMaxDirs`). | System instructions sent with each API call. |
| **Session persistence** | Conversation history in `~/.claude/` as JSONL. Memory files persist structured facts. | Auto-saved conversations. Resume via `/resume` or `/chat resume <tag>`. Checkpoint-based restore. Session retention configurable (`general.sessionRetention`). | Managed by application. |
| **Context caching** | Automatic prompt caching (server-side, transparent to user). | Automatic prompt caching (server-side). API: explicit `CachedContent` resource with TTL. Minimum 32K tokens. Cache hits priced at ~75% discount. | `CachedContent` API — create, set TTL (default 1 hour), reference by ID in subsequent requests. |
| **Include directories** | N/A | `--include-directories ../lib,../docs` flag or `context.includeDirectories` setting. Loads GEMINI.md and directory trees from additional paths. | N/A |
| **Fuzzy file search** | Glob + Grep tools | Built-in fuzzy search (`context.fileFiltering.enableFuzzySearch`), plus glob and grep tools. | N/A |

**The context window advantage is real.** Gemini's 1M token CLI context (and 2M via API) is 5-10x Claude's 200K. For operations workflows that load meeting transcripts, email threads, and vault files simultaneously, this means less aggressive compaction and fewer lost-context failures.

---
