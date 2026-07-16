---
name: cs-example
description: >-
  TEMPLATE — copy me. Use when the user wants to <do the thing>.
  Triggers on "<phrase the user would type>", "<another phrase>", "<another>".
allowed-tools: Bash, Read, Write
---

I <one-line, first-person statement of what this skill does> using the ContentStudio CLI.

## Preflight (before anything)

```bash
command -v contentstudio >/dev/null 2>&1 || {
  echo '{"ok":false,"error":{"type":"MissingCLI","hint":"npm i -g contentstudio-cli"}}'; exit 1; }
contentstudio auth:status --json
contentstudio workspaces:current --json
```

If auth or workspace is missing, I stop and tell you the exact command to fix it
(`contentstudio auth:login --api-key cs_...` / `contentstudio workspaces:use <id>`).

## What I do

1. **<Gather input>** — <what I collect from you / disk / a URL>.
2. **<Analyze / prepare>** — <transcripts, vision, ffmpeg conversion, lookups>.
3. **<Look up IDs>** — resolve accounts/campaigns/etc. via `accounts:list --json`, `campaigns:list --json`.
4. **<Build the action>** — assemble the CLI command or `--body` JSON.
5. **<Dry-run preview>** — run with `--dry-run`, show you the exact payload.
6. **<Approval gate>** — you confirm, edit, or cancel. Silence ≠ yes.
7. **<Execute>** — run the real command, capture the JSON envelope.
8. **<Verify>** — echo back IDs/status; name any dropped or altered fields.

## How I work with you

- I decide the mechanical routing (which flags, which post-type) and just do it.
- I ask **one** plain question only when genuinely blocked.
- You steer at the approval gate (step 6): edit content, reschedule, swap accounts, or kill it.

## Commands I use

See [`docs/cli-reference.md`](../../docs/cli-reference.md). Core ones for this skill:

```bash
contentstudio accounts:list --json
contentstudio posts:create -c "..." -i <account_id> -t scheduled -s "YYYY-MM-DD HH:MM:SS" --json --dry-run
```

_Fallback:_ if <endpoint> isn't in the installed CLI, I curl `api.contentstudio.io/api/v1/<endpoint>`
with `X-API-Key` and note it here so it can be swapped back later.

## Key invariants (I never bypass these)

- No auto-publish — explicit approval before shipping.
- Dry-run first on every mutating call, then execute.
- Verify after acting; report failures with `.error.hint`.
- `--json` on every call; branch on `.ok`.
- Never echo the full API key; secrets live only in `~/.config/contentstudio`.

## What I need from you right now

<The minimal inputs to begin — e.g. the content/asset, the target platforms/accounts, and the schedule.>
