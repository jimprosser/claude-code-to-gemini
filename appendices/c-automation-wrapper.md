[← Back to README](../README.md)

## Appendix C: Automation Wrapper Script Template

This script replaces Claude Code's `claude -p` + launchd pattern with `gemini -p` + launchd.

```bash
#!/bin/bash
# =============================================================================
# Gemini CLI Automation Wrapper Template
# Equivalent of: claude -p "prompt" --model sonnet --max-budget-usd 1.00 \
#   --allowedTools tool1,tool2 --dangerously-skip-permissions
# =============================================================================

set -euo pipefail

# --- Configuration ---
SCRIPT_NAME="daily-inbox-scan"                          # Name of this automation
MODEL="gemini-2.5-flash"                                # Fast model (≈ Sonnet)
# MODEL="gemini-2.5-pro"                               # Use for complex tasks (≈ Opus)
TIMEOUT=600                                              # Max runtime in seconds
LOG_DIR="${HOME}/.local/log"                              # Log directory
STATE_DIR="${HOME}/.local/state/${SCRIPT_NAME}"           # State directory
PROJECT_DIR="${HOME}/Obsidian/My Mind Palace"             # Working directory

# --- Derived ---
DATE=$(date +%F)
LOG_FILE="${LOG_DIR}/${SCRIPT_NAME}-${DATE}.log"
LAST_RUN_FILE="${STATE_DIR}/last-run"

# --- Setup ---
mkdir -p "${LOG_DIR}" "${STATE_DIR}"

# --- Logging ---
exec > >(tee -a "${LOG_FILE}") 2>&1
echo "=== ${SCRIPT_NAME} started at $(date) ==="

# --- State: last run timestamp ---
LAST_RUN=""
if [[ -f "${LAST_RUN_FILE}" ]]; then
    LAST_RUN=$(cat "${LAST_RUN_FILE}")
fi

# --- Build prompt ---
PROMPT="You are running the ${SCRIPT_NAME} automation.

Today's date: ${DATE}
Last run: ${LAST_RUN:-never}
State directory: ${STATE_DIR}

[YOUR AUTOMATION INSTRUCTIONS HERE]

When finished, write the current ISO timestamp to ${LAST_RUN_FILE}."

# --- Execute ---
cd "${PROJECT_DIR}"
timeout "${TIMEOUT}" gemini -p "${PROMPT}" \
    -m "${MODEL}" \
    --yolo \
    --output-format text \
    2>&1 || {
        EXIT_CODE=$?
        if [[ ${EXIT_CODE} -eq 124 ]]; then
            echo "ERROR: Automation timed out after ${TIMEOUT}s"
        elif [[ ${EXIT_CODE} -eq 42 ]]; then
            echo "ERROR: Input error (invalid prompt/args)"
        elif [[ ${EXIT_CODE} -eq 53 ]]; then
            echo "ERROR: Turn limit exceeded"
        else
            echo "ERROR: Automation failed with exit code ${EXIT_CODE}"
        fi
        exit ${EXIT_CODE}
    }

echo "=== ${SCRIPT_NAME} completed at $(date) ==="
```

**Key differences from Claude Code wrapper:**

| Claude Code | Gemini CLI | Notes |
|---|---|---|
| `claude -p "prompt"` | `gemini -p "prompt"` | Direct equivalent |
| `--model sonnet` | `-m gemini-2.5-flash` | See Appendix F for model mapping |
| `--max-budget-usd 1.00` | `timeout 600` | No budget cap — use time-based proxy |
| `--dangerously-skip-permissions` | `--yolo` | Auto-approve all tool calls |
| `--allowedTools tool1,tool2` | Policy TOML rules | No per-invocation tool scoping flag |
| Exit code: 0/non-zero | 0/1/42/53 | More specific exit codes |

**launchd plist:** Identical structure — just change `ProgramArguments` to point to the new script.

---
