# Google Workspace links (gws)

Markdown is the source of truth for thinking and context. Google Calendar and Tasks hold actionable items with links back to notes.

## Workspace resources

| Resource | ID / link |
|----------|-----------|
| Tasks list **Workspace** | `<YOUR_TASKLIST_ID>` |
| Tasks web UI | https://tasks.google.com/ |
| Weekly review event | [Calendar event](https://calendar.google.com/) · id: `<YOUR_EVENT_ID>` |
| Primary calendar | `<YOUR_EMAIL>` |

## Link pattern in any note

```markdown
## Google
- Task: [Fix auth flow](https://tasks.google.com/) · list: `<YOUR_TASKLIST_ID>` · id: `<taskId>`
- Event: 2026-06-06 16:00 focus block · id: `<YOUR_EVENT_ID>`
```

## Common gws commands

### Tasks

```bash
# List task lists
gws tasks tasklists list --format json

# List tasks in Workspace list
gws tasks tasks list --params '{"tasklist": "<YOUR_TASKLIST_ID>"}' --format json

# Create a task
gws tasks tasks insert \
  --params '{"tasklist": "<YOUR_TASKLIST_ID>"}' \
  --json '{"title": "Process inbox", "notes": "See workspace/planning/inbox.md"}' \
  --format json
```

### Calendar

```bash
# List calendars
gws calendar calendarList list --format json

# Today's events on primary calendar
gws calendar events list \
  --params '{"calendarId": "primary", "timeMin": "2026-06-05T00:00:00+09:00", "timeMax": "2026-06-06T00:00:00+09:00", "singleEvents": true, "orderBy": "startTime"}' \
  --format json

# Create a focus block (single event)
gws calendar events insert \
  --params '{"calendarId": "primary"}' \
  --json '{
    "summary": "Focus: <theme>",
    "start": {"dateTime": "2026-06-05T09:00:00", "timeZone": "Asia/Tokyo"},
    "end": {"dateTime": "2026-06-05T10:00:00", "timeZone": "Asia/Tokyo"}
  }' \
  --format json
```

## Mapping rules

| Markdown | Google Workspace |
|----------|------------------|
| `today.md` outcomes | Calendar time blocks |
| `planning/inbox.md` action items | Google Tasks (Workspace list) |
| `week.md` | Recurring weekly review event |
| `planning/projects/*.md` | Optional Drive backup monthly |
