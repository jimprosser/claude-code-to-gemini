[← Back to README](../README.md)

## Section 11: Apps Script Deep Dive

Apps Script is Google's cloud automation platform. For Claude Code operations patterns that need to run in the cloud (not on a local Mac), Apps Script is the primary target.

### Trigger Types

| Trigger | Method | Precision | Use Case |
|---|---|---|---|
| Every N minutes | `everyMinutes(1\|5\|10\|15\|30)` | ±15 minutes | Polling-based monitoring |
| Every N hours | `everyHours(1\|2\|4\|6\|8\|12)` | ±15 minutes | Periodic batch processing |
| Daily at specific time | `atHour(h).nearMinute(m)` | ±15 minutes | Morning sweep equivalent |
| Weekly | `everyWeeks(n).onWeekDay(day)` | ±15 minutes | Weekly reports |
| Spreadsheet edit | `onEdit(e)` installable trigger | Near-instant | Data-driven workflows |
| Form submission | `onFormSubmit(e)` | Near-instant | Intake processing |
| Calendar event update | Calendar trigger | Minutes | Schedule-driven actions |

**Critical gotcha:** Time-based triggers fire within a **±15 minute window**. An "8:00 AM" trigger might fire at 7:45 or 8:15. For the morning sweep pattern, this is acceptable — but don't use it for time-sensitive automations.

### Quotas Table

| Resource | Consumer (free Gmail) | Google Workspace |
|---|---|---|
| Script runtime per execution | **6 minutes** | **6 min** (30 min on Business Standard+) |
| Custom function runtime | 30 seconds | 30 seconds |
| Triggers per user per script | **20** | **20** |
| Total trigger runtime per day | **90 minutes** | **6 hours** |
| UrlFetch calls per day | **20,000** | **100,000** |
| Email recipients per day | **100** | **1,500** |
| Document/Sheet/Slide creation per day | **250** | **1,500** |
| Calendar events created per day | **5,000** | **10,000** |
| Properties value size | **9 KB** per value | **9 KB** per value |
| Properties total storage | **500 KB** per store | **500 KB** per store |
| Cache value size | **100 KB** per value | **100 KB** per value |
| Cache max TTL | **6 hours** | **6 hours** |

### Calling Gemini API from Apps Script

```javascript
function callGemini(prompt) {
  var apiKey = PropertiesService.getScriptProperties()
    .getProperty('GEMINI_API_KEY');
  var url = 'https://generativelanguage.googleapis.com/v1beta/models/'
    + 'gemini-2.5-flash:generateContent?key=' + apiKey;

  var payload = {
    contents: [{ parts: [{ text: prompt }] }],
    generationConfig: { temperature: 0.7, maxOutputTokens: 2048 }
  };

  var response = UrlFetchApp.fetch(url, {
    method: 'post',
    contentType: 'application/json',
    payload: JSON.stringify(payload),
    muteHttpExceptions: true
  });

  var json = JSON.parse(response.getContentText());
  if (json.candidates && json.candidates.length > 0) {
    return json.candidates[0].content.parts[0].text;
  }
  return null;
}
```

### Function Calling Round-Trip from Apps Script

```javascript
function callGeminiWithTools(prompt, tools) {
  var apiKey = PropertiesService.getScriptProperties()
    .getProperty('GEMINI_API_KEY');
  var url = 'https://generativelanguage.googleapis.com/v1beta/models/'
    + 'gemini-2.5-flash:generateContent?key=' + apiKey;

  var payload = {
    contents: [{ role: 'user', parts: [{ text: prompt }] }],
    tools: [{ function_declarations: tools }]
  };

  var response = UrlFetchApp.fetch(url, {
    method: 'post',
    contentType: 'application/json',
    payload: JSON.stringify(payload),
    muteHttpExceptions: true
  });

  var json = JSON.parse(response.getContentText());
  var candidate = json.candidates[0];

  // Check if model wants to call a function
  if (candidate.content.parts[0].functionCall) {
    var fc = candidate.content.parts[0].functionCall;
    // Execute the function locally
    var result = executeTool(fc.name, fc.args);

    // Send result back for final response
    payload.contents.push(candidate.content);
    payload.contents.push({
      role: 'user',
      parts: [{ functionResponse: { name: fc.name, response: result } }]
    });

    response = UrlFetchApp.fetch(url, {
      method: 'post',
      contentType: 'application/json',
      payload: JSON.stringify(payload),
      muteHttpExceptions: true
    });
    json = JSON.parse(response.getContentText());
  }

  return json.candidates[0].content.parts[0].text;
}
```

### State Persistence in Apps Script

| Method | Scope | Limit | Use Case |
|---|---|---|---|
| `PropertiesService.getScriptProperties()` | All users of script | 500 KB total, 9 KB per key | Shared state (API keys, config) |
| `PropertiesService.getUserProperties()` | Per user, per script | 500 KB total, 9 KB per key | Per-user preferences |
| `CacheService.getScriptCache()` | All users, volatile | 100 KB per value, 6 hr TTL | Temporary computation results |
| Google Sheets | Unlimited (practical ~10M cells) | Quota-limited writes | Structured data, audit logs |

---
