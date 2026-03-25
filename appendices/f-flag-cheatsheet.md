[← Back to README](../README.md)

## Appendix F: Flag Translation Cheat Sheet + Model Mapping

### CLI Flag Translation

```bash
# Claude Code → Gemini CLI

# Headless mode:
claude -p "prompt"                    →  gemini -p "prompt"

# Model selection:
claude -p "prompt" --model sonnet     →  gemini -p "prompt" -m gemini-2.5-flash
claude -p "prompt" --model opus       →  gemini -p "prompt" -m gemini-2.5-pro

# Skip permissions:
--dangerously-skip-permissions        →  --yolo

# Output format:
(stdout text only)                    →  --output-format text  (default)
(no JSON option)                      →  --output-format json
(no streaming option)                 →  --output-format stream-json

# Tool scoping:
--allowedTools tool1,tool2            →  (use policy TOML rules instead)

# Budget cap:
--max-budget-usd 1.00                →  (no equivalent — use: timeout 300)

# Working directory:
(inherits cwd)                        →  (inherits cwd; or --include-directories)

# Pipe input:
echo "text" | claude -p "analyze"     →  echo "text" | gemini -p "analyze"
git diff | claude -p "review"         →  git diff | gemini -p "review"

# Sandbox:
(no sandbox)                          →  -s  or  --sandbox  (Docker/Podman/Seatbelt)
```

### Model Mapping

| Claude Code | Gemini CLI | Context Window | Use Case |
|---|---|---|---|
| `--model haiku` | `-m gemini-2.5-flash-lite` | 1M tokens | Cheapest, simple tasks |
| `--model sonnet` | `-m gemini-2.5-flash` | 1M tokens | Daily automations, balanced |
| `--model sonnet` | `-m gemini-3-flash-preview` | 1M tokens | Latest flash model (preview) |
| `--model opus` | `-m gemini-2.5-pro` | 1M tokens | Complex analysis |
| `--model opus` | `-m gemini-3-pro-preview` | 1M tokens | Latest pro model (preview) |
| (auto) | `-m auto` | Varies | Auto-routing between models |

### Gemini API Pricing (verify at ai.google.dev/pricing — Google updates frequently)

| Model | Input (per 1M tokens) | Output (per 1M tokens) | Notes |
|---|---|---|---|
| Gemini 2.5 Flash | $0.15 / $0.30 (>200K) | $0.60 / $1.20 (>200K) | Tiered pricing above 200K input |
| Gemini 2.5 Flash Lite | $0.075 | $0.30 | No tiered pricing |
| Gemini 2.5 Pro | $1.25 / $2.50 (>200K) | $10.00 / $15.00 (>200K) | Tiered pricing above 200K input |
| Gemini 2.0 Flash | $0.10 | $0.40 | Previous gen, still available |
| Gemini 3 Flash (preview) | Check current pricing | Check current pricing | May change before GA |
| Gemini 3 Pro (preview) | Check current pricing | Check current pricing | May change before GA |

**vs. Claude API pricing (for reference):**

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|---|---|---|
| Claude Haiku 4.5 | $0.80 | $4.00 |
| Claude Sonnet 4.6 | $3.00 | $15.00 |
| Claude Opus 4.6 | $15.00 | $75.00 |

**Key takeaway:** Gemini is 5-20x cheaper than Claude at equivalent capability tiers. This changes the economics of automation — high-frequency automations that were cost-conscious on Claude become nearly free on Gemini.

### Gemini CLI Slash Commands Quick Reference

| Claude Code | Gemini CLI | Notes |
|---|---|---|
| `/help` | `/help` or `/?` | Same |
| `/clear` | `/clear` (or Ctrl+L) | Same |
| `/compact` | `/compress` | Same concept, different name |
| (no equivalent) | `/memory show\|add\|list\|refresh` | Memory management |
| (no equivalent) | `/skills list\|reload\|disable\|enable` | Skill management |
| (no equivalent) | `/agents list\|reload\|enable\|disable` | Agent management |
| (no equivalent) | `/resume` or `/chat resume <tag>` | Session management |
| (no equivalent) | `/rewind` (or Esc+Esc) | Conversation rewind |
| (no equivalent) | `/mcp list\|refresh\|schema\|auth` | MCP management |
| (no equivalent) | `/policies list` | View active policies |
| (no equivalent) | `/hooks list\|enable\|disable` | Hook management |
| (no equivalent) | `/extensions install\|list\|update` | Extension management |
| (no equivalent) | `/restore` | Checkpoint restore |
| `/model` | `/model set <name> [--persist]` | Model selection |
| `/init` | `/init` | Project initialization |
| `!command` | `!command` | Direct shell execution |
| `@path` | `@path` | File/directory injection |
