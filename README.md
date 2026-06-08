# Google Workspace CLI Lab

A hands-on study guide for the `gws` CLI — a command-line tool for interacting
with Google Workspace APIs (Drive, Calendar, Tasks, Gmail, Docs, Sheets, etc.).

## Prerequisites

- Python 3.14+
- A Google Cloud project with OAuth 2.0 credentials (Desktop app type)
- The `gws` CLI installed (see below)

## Setup

### 1. Create a Google Cloud OAuth App

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (e.g. `gws-cli-lab`)
3. Enable the APIs you need:
   - Google Calendar API
   - Google Tasks API
   - Google Drive API
   - Gmail API
4. Create OAuth 2.0 credentials → **Desktop application**
5. Download the JSON and save it as `client_secret.json` in this directory

### 2. Create a Python Virtual Environment

```bash
cd googleworkspace-cli-lab
python3 -m venv venv
source venv/bin/activate
```

### 3. Install the gws CLI

```bash
pip install google-workspace-cli
```

Or if pre-installed system-wide, verify with:

```bash
gws --help
```

### 4. Authenticate

```bash
export GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE="./client_secret.json"
gws auth login
```

This opens a browser for OAuth consent. Tokens are stored in `~/.config/gws/`.

## CLI Usage Pattern

```
gws <service> <resource> [sub-resource] <method> [flags]
```

### Common Flags

| Flag | Purpose |
|------|---------|
| `--params '<JSON>'` | URL/query parameters |
| `--json '<JSON>'` | Request body (POST/PATCH/PUT) |
| `--format <FMT>` | Output: `json`, `table`, `yaml`, `csv` |
| `--page-all` | Auto-paginate (NDJSON output) |
| `--page-limit <N>` | Max pages to fetch (default: 10) |

### Discover API Schemas

```bash
gws schema calendar.events.list
gws schema tasks.tasks.insert --resolve-refs
gws schema drive.files.list
```

## Commands by Service

### Tasks

```bash
# List all task lists
gws tasks tasklists list --format json

# List tasks in a specific list
gws tasks tasks list \
  --params '{"tasklist": "<TASKLIST_ID>"}' \
  --format json

# Create a task
gws tasks tasks insert \
  --params '{"tasklist": "<TASKLIST_ID>"}' \
  --json '{"title": "Process inbox", "notes": "See workspace/planning/inbox.md"}' \
  --format json

# Complete a task
gws tasks tasks patch \
  --params '{"tasklist": "<TASKLIST_ID>", "task": "<TASK_ID>"}' \
  --json '{"status": "completed"}' \
  --format json
```

### Calendar

```bash
# List all calendars
gws calendar calendarList list --format json

# List today's events
gws calendar events list \
  --params '{
    "calendarId": "primary",
    "timeMin": "2026-06-05T00:00:00+09:00",
    "timeMax": "2026-06-06T00:00:00+09:00",
    "singleEvents": true,
    "orderBy": "startTime"
  }' \
  --format json

# Create a focus block
gws calendar events insert \
  --params '{"calendarId": "primary"}' \
  --json '{
    "summary": "Focus: Deep Work",
    "start": {"dateTime": "2026-06-05T09:00:00", "timeZone": "Asia/Tokyo"},
    "end": {"dateTime": "2026-06-05T10:00:00", "timeZone": "Asia/Tokyo"}
  }' \
  --format json
```

### Drive

```bash
# List files (first 10)
gws drive files list --params '{"pageSize": 10}' --format json

# Search for a file by name
gws drive files list \
  --params '{"q": "name contains '\''report'\''", "pageSize": 5}' \
  --format json

# Download a file
gws drive files get \
  --params '{"fileId": "<FILE_ID>", "alt": "media"}' \
  --output ./downloaded-file.pdf
```

### Gmail

```bash
# List recent messages
gws gmail users messages list \
  --params '{"userId": "me", "maxResults": 5}' \
  --format json

# Read a specific message
gws gmail users messages get \
  --params '{"userId": "me", "id": "<MESSAGE_ID>"}' \
  --format json
```

### Sheets

```bash
# Read a spreadsheet
gws sheets spreadsheets get \
  --params '{"spreadsheetId": "<SPREADSHEET_ID>"}' \
  --format json

# Read specific range
gws sheets spreadsheets values get \
  --params '{"spreadsheetId": "<SPREADSHEET_ID>", "range": "Sheet1!A1:D10"}' \
  --format json
```

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE` | Path to OAuth client secret JSON |
| `GOOGLE_WORKSPACE_CLI_TOKEN` | Pre-obtained access token (skips login) |
| `GOOGLE_WORKSPACE_CLI_CONFIG_DIR` | Override config directory |
| `GOOGLE_WORKSPACE_CLI_KEYRING_BACKEND` | `keyring` (default) or `file` |

## Available Services

| Service | Description |
|---------|-------------|
| `drive` | Files, folders, shared drives |
| `sheets` | Read/write spreadsheets |
| `gmail` | Send, read, manage email |
| `calendar` | Calendars and events |
| `tasks` | Task lists and tasks |
| `docs` | Read/write Google Docs |
| `slides` | Read/write presentations |
| `people` | Contacts and profiles |
| `chat` | Chat spaces and messages |
| `forms` | Google Forms |
| `keep` | Google Keep notes |
| `meet` | Google Meet conferences |
| `admin-reports` | Audit logs and usage reports |
| `workflow` | Cross-service productivity workflows |

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | API error (Google returned an error) |
| 2 | Auth error (credentials missing/invalid) |
| 3 | Validation (bad arguments or input) |
| 4 | Discovery (could not fetch API schema) |
| 5 | Internal (unexpected failure) |

## File Structure

```
googleworkspace-cli-lab/
├── README.md                  ← This file
├── .gitignore                 ← Excludes venv, secrets, tokens
├── gws-commands-reference.md  ← Quick-reference with placeholder patterns
├── docs/
│   └── cursor-agents-skills-evals.md  ← Theory: agents, skills, and evals
├── skills/
│   ├── friendly-greeter/SKILL.md      ← Simple greeting skill example
│   ├── clean-notes/SKILL.md           ← Instruction-based note cleanup skill
│   └── person-lookup/SKILL.md         ← MCP-powered data warehouse skill
└── venv/                      ← Python virtual environment (git-ignored)
```

## Tips

- Use `--format table` for human-readable output during exploration
- Use `gws schema <service.resource.method>` to discover available parameters
- Pipe JSON output through `jq` for filtering: `gws tasks tasklists list --format json | jq '.items[].title'`
- Use `--page-all` for resources with many items (auto-paginates)

## Workshop Theory

For the theory behind Cursor agents, skills, and skill evals, see:

- [Cursor Agents, Skills & Skill Evals](docs/cursor-agents-skills-evals.md) — Covers agent modes, skill structure, the eval loop, and practical examples

## References

- [gws CLI GitHub](https://github.com/googleworkspace/cli)
- [Google Workspace API docs](https://developers.google.com/workspace)
- [Google Cloud Console](https://console.cloud.google.com/)
- [agentskills.io](https://agentskills.io) — Open standard for AI agent skills
