[← Back to README](../README.md)

## Section 12: iOS/Mobile Integration

| Claude Code | Gemini Equivalent | Notes |
|---|---|---|
| **Claude iOS app:** Chat interface. No automation hooks. No Shortcuts integration. | **Gemini iOS app:** Chat, voice (Gemini Live), image understanding, Extensions (Search, Maps, YouTube). Gemini Advanced required for Live. | Gemini app is more feature-rich on mobile. |
| **Siri Shortcuts → Claude:** No official integration. | **Siri Shortcuts → Gemini:** No direct integration. **Workaround:** Shortcuts → Apps Script web app → Gemini API. | Both lack native Shortcuts integration. The Apps Script bridge works. |
| **Voice interaction:** None in Claude Code (CLI). | **Gemini Live:** Real-time voice conversation. Interrupt mid-response. Multiple voice options. Requires Gemini Advanced ($20/mo). | Gemini Live is a net-new capability with no Claude equivalent. |
| **Mobile automation:** Not applicable (CLI tool). | **Gemini app Extensions:** Can access Google Search, Maps, Flights, Hotels, YouTube from mobile. Cannot trigger file operations or vault writes. | Mobile Gemini is for consumption and conversation, not vault operations. |

### Shortcuts → Apps Script → Gemini Pattern

```
iPhone Shortcut:
  Action: "Get Contents of URL"
  URL: https://script.google.com/macros/s/{deployment-id}/exec
  Method: POST
  Body: {"prompt": "What's on my calendar today?"}

Apps Script (doPost):
  1. Parse request body
  2. Call Gemini API with prompt
  3. Optionally: check Calendar, query Sheets, etc.
  4. Return JSON response

Shortcut continues:
  Parse JSON response → Show result / Speak result / Create reminder
```

**Latency:** Apps Script cold starts add 2-5 seconds. Subsequent calls are faster. Total round-trip: 3-10 seconds depending on Gemini response time.

---
