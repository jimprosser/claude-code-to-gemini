[← Back to README](../README.md)

## Section 5: Automation and Scheduling

| Claude Code | Gemini CLI Equivalent | Google Cloud Equivalent | Differences & Gotchas |
|---|---|---|---|
| **`claude -p "prompt"`** — headless print mode. Wrapped in shell scripts, scheduled via launchd. Requires `--dangerously-skip-permissions`. | **`gemini -p "prompt"`** — headless mode. Same trigger: non-TTY or `-p` flag. Supports `--output-format json\|stream-json\|text`. `ask_user` decisions treated as `deny`. | **Apps Script** time-driven triggers or **Cloud Scheduler** + Cloud Functions. | **Gemini CLI is the direct equivalent.** Same `launchd + headless CLI` pattern. For cloud automation, use Apps Script (simpler) or Cloud Functions (more flexible). |
| `--model sonnet` / `--model opus` | `-m gemini-2.5-flash` / `-m gemini-2.5-pro` | Model specified in API call | **Model mapping:** Haiku → `gemini-2.5-flash-lite`; Sonnet → `gemini-2.5-flash` or `gemini-3-flash-preview`; Opus → `gemini-2.5-pro` or `gemini-3-pro-preview`. See Appendix F for full table. |
| `--max-budget-usd 1.00` | **No equivalent.** Use `model.maxSessionTurns` or `timeout`. | Cloud Functions have built-in timeout and billing alerts. | **Gap.** Gemini CLI has no per-run budget cap. Use `timeout 300 gemini -p "prompt"` as a proxy. Free tier (1,000 req/day with OAuth) may eliminate cost concern for most automations. |
| `--allowedTools tool1,tool2` | **Policy engine** TOML rules with `decision = "allow"` or `decision = "deny"` per tool. | N/A | **More granular.** Instead of a flat allowlist, write policy rules that match specific tools and argument patterns. For headless: `--yolo` auto-approves all. |
| `--dangerously-skip-permissions` | `--yolo` or `--approval-mode=yolo` | N/A | **Direct equivalent.** `--yolo` is CLI-only (cannot be set in settings.json for safety). |
| **State files** at `~/.local/state/<name>/` | Same pattern works. | Apps Script uses `PropertiesService` (500 KB per store, 9 KB per value). | **Local automations:** Identical file-based state pattern. **Cloud automations:** Apps Script's `PropertiesService` replaces state files. |
| **Logging** via shell redirect to `~/.local/log/` | Same pattern: `gemini -p "prompt" > log.txt 2>&1` | Cloud Logging (automatic for Cloud Functions). | **Local:** Identical. **Cloud:** Automatic structured logging in Google Cloud. |
| **Exit codes:** 0 success, non-zero failure | 0 success, 1 general error, 42 input error, 53 turn limit exceeded | Cloud Functions return HTTP status codes. | **More specific exit codes** in Gemini CLI — useful for automation error handling. |

### Three-Tier Automation Decision Framework

```
What kind of automation?
│
├── Runs on Jim's Mac, needs local tools (filesystem, local MCP servers)
│   └── gemini -p + launchd (SAME PATTERN as Claude Code)
│       Template: Appendix C
│
├── Runs in the cloud, triggered by time or Google Workspace events
│   └── Apps Script + Gemini API
│       ├── Time triggers: ClockTriggerBuilder (±15 min precision)
│       ├── Event triggers: onEdit, onFormSubmit, calendar update
│       ├── Quota: 6 min execution (consumer), 30 min (Workspace)
│       └── Template: Appendix E
│
└── Runs in the cloud, needs full container/runtime control
    └── Cloud Functions (2nd gen) + Cloud Scheduler
        ├── Cron syntax triggers
        ├── No execution time limit (configurable timeout up to 60 min)
        ├── Full Node.js/Python runtime
        └── Pricing: pay-per-invocation
```

---
