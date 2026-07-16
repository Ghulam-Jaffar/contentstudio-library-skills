# ContentStudio CLI — command reference

Shared reference for all skills in this library. Every skill drives these commands (CLI-primary); the API base is the fallback surface.

- **CLI package:** `contentstudio-cli` (`npm i -g contentstudio-cli`)
- **API base URL:** `https://api.contentstudio.io/api/v1`
- **Config:** `~/.config/contentstudio/config.json` (mode `0600`) — API key, base URL, active workspace, user info.

## JSON envelope

Every command supports `--json`:

```jsonc
// success
{ "ok": true,  "data": <payload> }
// error
{ "ok": false, "error": { "type": "ErrorType", "message": "...", "http_status": 0, "hint": "..." } }
```

Skills should **always** pass `--json` and branch on `.ok`.

## Dry-run

Every **mutating** command supports `--dry-run` — returns the endpoint + body that *would* be sent, without calling the API. Mutating commands: `posts:create`, `posts:delete`, `posts:approve`, `posts:reject`, `comments:add`, `media:upload`.

## Global options

| Option | Purpose |
|--------|---------|
| `--json` | Stable JSON envelope output |
| `--dry-run` | Preview payload, no API call (mutating cmds) |
| `--workspace <id>` | Override active workspace for one call |
| `--base-url <url>` | Override API base URL |
| `--version`, `--help` | Version / help |

## Environment variables (override stored config)

- `CONTENTSTUDIO_API_KEY`
- `CONTENTSTUDIO_WORKSPACE_ID`
- `CONTENTSTUDIO_BASE_URL` (default `https://api.contentstudio.io/api/v1`)
- `CONTENTSTUDIO_CONFIG_PATH`

---

## Commands

### Auth
- `auth:login --api-key <key>` — persist key, verify via round-trip
- `auth:status` — show auth status (redacted key prefix)
- `auth:whoami` — validate key against `/me`
- `auth:logout` — remove stored credentials

### Workspaces
- `workspaces:list [--per-page N]`
- `workspaces:use <workspace_id>` — set active workspace
- `workspaces:current`

### Discovery & lookup
- `accounts:list [--platform P] [--search Q] [--per-page N]` — connected social accounts
- `campaigns:list [--page N] [--per-page N] [--search Q]` — content folders
- `categories:list [--page N] [--per-page N] [--search Q]`
- `labels:list [--page N] [--per-page N] [--search Q]`
- `team:list [--page N] [--per-page N] [--search Q]`
- `platforms:list` — supported platforms + connection methods

### Account connection
- `accounts:connect <platform> [--reconnect] [--account-id ID]` — OAuth flow
- `accounts:add-bluesky --handle <h> --app-password <p>`
- `accounts:add-facebook-group --name <n> [--image <url>]`

### Posts
- `posts:list [--status STATUS] [--date-from DATE] [--date-to DATE] [--per-page N]`
  - `STATUS`: `draft | scheduled | published | failed` (filterable)
- `posts:create [OPTIONS]`
  - `-c, --content <text>` — post text
  - `-i, --account <id>` — social account ID (**repeatable** for multi-account)
  - `-t, --publish-type <type>` — `scheduled | draft | queued | content_category`
  - `-s, --scheduled-at "<YYYY-MM-DD HH:MM:SS>"`
  - `-m, --image-url <url>` — external image (**repeatable**)
  - `--video-url <url>` — external video
  - `--media-id <id>` — media library asset (**repeatable**)
  - `--post-type <type>` — `feed | reel | story | feed+reel | feed+story | carousel | video | shorts`
  - `--body <file.json>` — full request body from JSON file
  - `--dry-run`
- `posts:delete <post_id> [--delete-from-social] [--account ID] [--dry-run]`
- `posts:approve <post_id> [--comment TEXT] [--dry-run]`
- `posts:reject <post_id> [--comment TEXT] [--dry-run]`

### Comments & notes
- `comments:list <post_id>` — comments + internal notes
- `comments:add <post_id> <message> [--note] [--mention ID] [--dry-run]`
  - `--note` = internal note (not public); `--mention` tags a team member

### Media library
- `media:list [--type images|videos] [--sort recent|oldest|size|a2z|z2a] [--search Q] [--per-page N]`
- `media:upload --file <path> | --url <url> [--folder-id ID] [--dry-run]`

### Platform-specific
- `facebook:text-backgrounds` — list Facebook text background styles

---

## Supported platforms

Facebook, Instagram, Twitter/X, LinkedIn, Pinterest, YouTube, TikTok, Google Business Profile (plus Bluesky via app password, Facebook Groups manual). Confirm live support with `platforms:list`.

## Fallback: raw API

When a needed endpoint isn't in the installed CLI version, call the REST API directly:

```bash
curl -sS https://api.contentstudio.io/api/v1/<endpoint> \
  -H "X-API-Key: $CONTENTSTUDIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ ... }'
```

Document any fallback used in the skill so it can be swapped back to a CLI command once the CLI catches up.
