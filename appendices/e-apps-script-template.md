[← Back to README](../README.md)

## Appendix E: Apps Script Automation Template

Complete runnable project for a cloud-based version of an automation that would normally run via `gemini -p` locally.

### `appsscript.json` (manifest)

```json
{
  "timeZone": "America/Los_Angeles",
  "dependencies": {},
  "exceptionLogging": "STACKDRIVER",
  "runtimeVersion": "V8"
}
```

### `Code.gs` (main)

```javascript
/**
 * Daily automation — cloud equivalent of gemini -p + launchd
 * Runs via time-driven trigger, calls Gemini API for AI processing.
 */

// --- Configuration ---
var CONFIG = {
  GEMINI_MODEL: 'gemini-2.5-flash',
  MAX_OUTPUT_TOKENS: 4096,
  TEMPERATURE: 0.7,
  LOG_SHEET_ID: 'YOUR_GOOGLE_SHEET_ID', // For audit logging
  STATE_KEY: 'daily_automation_state'
};

/**
 * Main entry point — called by time-driven trigger.
 */
function runDailyAutomation() {
  var state = getState();
  var today = Utilities.formatDate(new Date(), 'America/Los_Angeles', 'yyyy-MM-dd');

  // Skip if already run today
  if (state.lastRun === today) {
    Logger.log('Already ran today, skipping.');
    return;
  }

  try {
    // 1. Gather context from Google services
    var context = gatherContext();

    // 2. Call Gemini for AI processing
    var prompt = buildPrompt(context, today, state);
    var result = callGemini(prompt);

    // 3. Act on results (send drafts, update sheets, etc.)
    processResults(result);

    // 4. Update state
    state.lastRun = today;
    state.lastResult = result.substring(0, 500); // Truncate for storage
    saveState(state);

    // 5. Log success
    logToSheet(today, 'SUCCESS', result.substring(0, 200));

  } catch (error) {
    logToSheet(today, 'ERROR', error.toString());
    throw error; // Re-throw so trigger error notification fires
  }
}

/**
 * Gather context from Google services.
 */
function gatherContext() {
  var context = {};

  // Calendar events for today
  var now = new Date();
  var endOfDay = new Date(now);
  endOfDay.setHours(23, 59, 59);
  context.events = CalendarApp.getDefaultCalendar()
    .getEvents(now, endOfDay)
    .map(function(e) {
      return {
        title: e.getTitle(),
        start: e.getStartTime(),
        end: e.getEndTime(),
        guests: e.getGuestList().map(function(g) { return g.getEmail(); })
      };
    });

  // Recent emails
  var threads = GmailApp.search('is:inbox newer_than:1d', 0, 20);
  context.emails = threads.map(function(t) {
    var msg = t.getMessages()[t.getMessageCount() - 1];
    return {
      subject: t.getFirstMessageSubject(),
      from: msg.getFrom(),
      snippet: msg.getPlainBody().substring(0, 200),
      date: msg.getDate()
    };
  });

  return context;
}

/**
 * Build prompt for Gemini API.
 */
function buildPrompt(context, today, state) {
  return 'You are running a daily automation.\n\n'
    + 'Today: ' + today + '\n'
    + 'Last run: ' + (state.lastRun || 'never') + '\n\n'
    + 'Calendar events today:\n'
    + JSON.stringify(context.events, null, 2) + '\n\n'
    + 'Recent emails:\n'
    + JSON.stringify(context.emails, null, 2) + '\n\n'
    + '[YOUR INSTRUCTIONS HERE]\n\n'
    + 'Return your analysis as JSON with keys: summary, actions, alerts.';
}

/**
 * Call Gemini API.
 */
function callGemini(prompt) {
  var apiKey = PropertiesService.getScriptProperties()
    .getProperty('GEMINI_API_KEY');
  var url = 'https://generativelanguage.googleapis.com/v1beta/models/'
    + CONFIG.GEMINI_MODEL + ':generateContent?key=' + apiKey;

  var response = UrlFetchApp.fetch(url, {
    method: 'post',
    contentType: 'application/json',
    payload: JSON.stringify({
      contents: [{ parts: [{ text: prompt }] }],
      generationConfig: {
        temperature: CONFIG.TEMPERATURE,
        maxOutputTokens: CONFIG.MAX_OUTPUT_TOKENS
      }
    }),
    muteHttpExceptions: true
  });

  var json = JSON.parse(response.getContentText());
  if (json.error) throw new Error('Gemini API error: ' + json.error.message);
  return json.candidates[0].content.parts[0].text;
}

/**
 * Process results from Gemini.
 */
function processResults(resultText) {
  // Parse JSON from Gemini response
  // Create drafts, update sheets, etc.
  Logger.log('Result: ' + resultText);
}

// --- State Management ---
function getState() {
  var raw = PropertiesService.getScriptProperties()
    .getProperty(CONFIG.STATE_KEY);
  return raw ? JSON.parse(raw) : {};
}

function saveState(state) {
  PropertiesService.getScriptProperties()
    .setProperty(CONFIG.STATE_KEY, JSON.stringify(state));
}

// --- Logging ---
function logToSheet(date, status, message) {
  try {
    var sheet = SpreadsheetApp.openById(CONFIG.LOG_SHEET_ID)
      .getSheetByName('Log');
    if (sheet) {
      sheet.appendRow([date, new Date(), status, message]);
    }
  } catch (e) {
    Logger.log('Failed to log to sheet: ' + e);
  }
}

// --- Trigger Setup (run once manually) ---
function setupTrigger() {
  // Delete existing triggers for this function
  ScriptApp.getProjectTriggers().forEach(function(trigger) {
    if (trigger.getHandlerFunction() === 'runDailyAutomation') {
      ScriptApp.deleteTrigger(trigger);
    }
  });

  // Create daily trigger at ~8 AM Pacific
  ScriptApp.newTrigger('runDailyAutomation')
    .timeBased()
    .everyDays(1)
    .atHour(8)
    .nearMinute(0)
    .inTimezone('America/Los_Angeles')
    .create();
}
```

**Key equivalences to Claude Code automation:**

| Claude Code Pattern | Apps Script Equivalent |
|---|---|
| `claude -p "prompt"` | `callGemini(prompt)` via `UrlFetchApp` |
| `~/.local/state/<name>/last-run` | `PropertiesService.getScriptProperties()` |
| `~/.local/log/<name>.log` | Google Sheets log + `Logger.log()` |
| launchd `StartCalendarInterval` | `ScriptApp.newTrigger().timeBased()` |
| `--allowedTools` | N/A — Apps Script controls actions directly in code |
| Shell tools (td, obsidian) | `UrlFetchApp` to external APIs, or Google service classes |

---
