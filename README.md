# contentstudio-library-skills

A growing library of **Claude Code skills** for [ContentStudio](https://contentstudio.io) — social media publishing, scheduling, moderation, and workspace ops driven by natural-language requests.

This is an **unofficial, third-party** library. It is **not** the official ContentStudio agent — instead it is built *on top of* ContentStudio's official CLI.

---

## How it works

Each skill is a task-focused workflow. When you describe what you want ("schedule this reel to IG + TikTok for Friday 9am", "reply to new comments on post X"), Claude Code loads the matching skill and drives the operation end-to-end.

### Architecture: CLI-primary, curl fallback

- **Primary:** every skill orchestrates the official [`contentstudio-cli`](https://github.com/contentstudioio/contentstudio-agent). The CLI gives us a stable `--json` envelope, `--dry-run` on every mutating command, and centralized auth — so skills stay thin and safe.
- **Fallback:** raw `curl` against `https://api.contentstudio.io/api/v1` is used **only** when an endpoint isn't yet wrapped in the installed CLI version, or needs a payload the CLI can't express. See [`docs/cli-reference.md`](docs/cli-reference.md).

**Why not curl-only?** The CLI is the interface ContentStudio built *for agents* — `--dry-run` previews and a typed JSON envelope are exactly the safety rails a publishing workflow needs, and when ContentStudio ships new endpoints we inherit them via `npm update` instead of hand-writing curl for each one.

---

## Prerequisites

1. **Node.js** (for the CLI) and the CLI itself:
   ```bash
   npm install -g contentstudio-cli
   ```
2. **A ContentStudio API key** — Dashboard → profile picture → *API Key* → *Generate API Key*.
3. **Authenticate & pick a workspace** (one time):
   ```bash
   contentstudio auth:login --api-key cs_...
   contentstudio workspaces:list
   contentstudio workspaces:use <workspace_id>
   ```
   Credentials are stored at `~/.config/contentstudio/config.json` (mode `0600`). They are **never** written into this repo.

Every skill runs a **preflight check** (CLI present? authenticated? workspace selected?) before doing anything, and tells you the exact command to run if something's missing.

---

## Installing a skill into Claude Code

Copy the skill folder into your skills directory:

```bash
# Project-scoped (this repo / a specific project):
cp -r .claude/skills/<skill-name>  <your-project>/.claude/skills/

# User-scoped (available everywhere):
cp -r .claude/skills/<skill-name>  ~/.claude/skills/
```

Then just describe the task — Claude Code matches it to the skill's `description` triggers.

---

## Skills catalog

| Skill | What it does | Status |
|-------|--------------|--------|
| [`cs-publish`](.claude/skills/cs-publish/) | Turn a Drive folder or one long video into a batch of platform-tailored posts, staged as **drafts routed for approval**. Long videos are chopped into standalone clips (transcribe → cut on pauses → per-platform captions → ffmpeg reframe → upload → approval queue). Never auto-publishes. | ✅ built |

### Candidate skills (buildable against the CLI today)

These map cleanly to ContentStudio's command surface — good next workflows to request:

- **`cs-content-calendar`** — list/inspect scheduled & draft posts by date/status; spot gaps.
- **`cs-approval-flow`** — walk pending posts, approve/reject with comments, leave internal notes.
- **`cs-comment-responder`** — pull comments on a post and draft/post replies.
- **`cs-media-manager`** — upload, convert (ffmpeg), and organize the media library.
- **`cs-workspace-audit`** — snapshot connected accounts, campaigns, categories, labels, team.

> ⚠️ Every skill maps to what ContentStudio's CLI/API actually supports — capabilities the API doesn't expose are out of scope.

---

## Authoring a new skill

The workflow: **you describe a workflow → a new skill gets authored into `.claude/skills/`** following the shared convention.

- Convention & checklist: [`docs/skill-authoring.md`](docs/skill-authoring.md)
- Starting template: [`_template/SKILL.md`](_template/SKILL.md)
- Command reference: [`docs/cli-reference.md`](docs/cli-reference.md)

---

## Safety invariants (every skill honors these)

- **No auto-publish.** Explicit approval before anything ships; silence ≠ approval.
- **Dry-run first** on mutating actions — show the exact payload, then execute.
- **Verify after** publishing (echo back IDs/status, name any dropped fields).
- **Secrets stay out of the repo** — auth lives only in the CLI's `~/.config` store.

---

## License

MIT — see [`LICENSE`](LICENSE). (Update the copyright holder to your name/org.)
