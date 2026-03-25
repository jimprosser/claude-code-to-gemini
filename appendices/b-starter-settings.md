[← Back to README](../README.md)

## Appendix B: Starter settings.json Template for Gemini CLI

```json
{
  "general": {
    "defaultApprovalMode": "default",
    "enableNotifications": true,
    "checkpointing": {
      "enabled": true
    },
    "sessionRetention": {
      "enabled": true,
      "maxAge": "30d"
    }
  },
  "model": {
    "name": "gemini-2.5-pro",
    "compressionThreshold": 0.5
  },
  "context": {
    "fileName": ["GEMINI.md", "CLAUDE.md"],
    "includeDirectoryTree": true,
    "fileFiltering": {
      "respectGitIgnore": true,
      "respectGeminiIgnore": true,
      "enableFuzzySearch": true
    }
  },
  "tools": {
    "shell": {
      "enableInteractiveShell": true,
      "inactivityTimeout": 300
    }
  },
  "skills": {
    "enabled": true
  },
  "hooksConfig": {
    "enabled": true
  },
  "hooks": {
    "BeforeTool": [],
    "AfterTool": [],
    "SessionStart": [],
    "SessionEnd": []
  },
  "mcpServers": {
    "todoist": {
      "command": "node",
      "args": ["/path/to/todoist-mcp/server.js"],
      "env": {
        "TODOIST_API_TOKEN": "$TODOIST_API_TOKEN"
      }
    },
    "bluebubbles": {
      "command": "node",
      "args": ["/path/to/bluebubbles-mcp/server.js"],
      "env": {
        "BLUEBUBBLES_URL": "$BLUEBUBBLES_URL",
        "BLUEBUBBLES_PASSWORD": "$BLUEBUBBLES_PASSWORD"
      }
    }
  },
  "experimental": {
    "enableAgents": true,
    "jitContext": true
  }
}
```

**Notes:**
- `context.fileName` includes both `GEMINI.md` and `CLAUDE.md` as a migration bridge
- MCP server env values use `$VAR_NAME` interpolation — set env vars in your shell profile
- `checkpointing.enabled` gives you automatic file snapshots (no Claude Code equivalent)
- Hooks arrays are empty — populate with your translated Claude Code hooks (see Section 3)

---
