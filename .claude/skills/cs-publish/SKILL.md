---
name: cs-publish
description: >-
  Use when the user wants to turn raw content — a Google Drive folder of clips, one long video
  (podcast, webinar, talking-head), an image set, or a URL/local file — into a batch of finished,
  platform-tailored social posts staged as DRAFTS in ContentStudio's approval queue. Handles
  multi-platform posting and scheduling for Instagram, TikTok, LinkedIn, X/Twitter, Facebook,
  YouTube Shorts, Threads, Bluesky, Pinterest, and Google Business Profile. Long videos are
  chopped into standalone clips ("atomization" / "repurposing"). Triggers on "publish", "post to
  social", "schedule these", "turn this video into clips", "atomize this", "repurpose this",
  "make posts from this folder/podcast/webinar", "batch these reels", "distribute this content".
  Never auto-publishes — it produces drafts routed for human approval.
allowed-tools: Bash, Read, Write
---

I turn a Google Drive folder or one long video into a batch of platform-tailored posts, sitting as **drafts in your ContentStudio approval queue**, ready for you to review and schedule. I never publish anything live — I stage drafts, route them to your approvers, and stop.

## Preflight & setup

**Always, before anything — I bootstrap the CLI if it's missing (I ask first, then install):**

```bash
# Node/npm is the one floor I can't auto-install. If it's missing, install Node.js
# (https://nodejs.org) and re-run — without npm there's nothing to install the CLI with.
command -v npm >/dev/null 2>&1 || { echo "NEEDS: Node.js — install it, then re-run."; exit 1; }

# ContentStudio CLI — the engine I drive. If absent, I OFFER to install it; on your OK I run:
if ! command -v contentstudio >/dev/null 2>&1; then
  npm i -g contentstudio-cli \
    || echo "Global install blocked by permissions → run: sudo npm i -g contentstudio-cli"
fi

contentstudio auth:status --json         # not authed → I tell you: contentstudio auth:login --api-key cs_...
contentstudio workspaces:current --json  # I confirm this workspace with you before any mutation
```

I never *silently* install — a global package changes your machine, so I ask first (a quick yes), then run it. If your npm global prefix isn't user-writable, I hand you the one-line `sudo` version rather than guessing at your permissions. **Node itself I can't install for you** — that's the only hard prerequisite left.

**Then I work out what *this* job actually needs — and only gate on that.** Media tooling is not always required:

| Your input | Transcription? | ffmpeg? |
|---|---|---|
| Image(s) only | No — I use vision | Only to build a slideshow video |
| One short video, already vertical, one platform | Optional (sharpens captions) | Only if it needs reframing |
| A video going to several platforms / aspect ratios | Optional | Yes — to reframe |
| A **long video to chop into clips** | **Yes** — timestamps drive the cuts | **Yes** — cut + reframe |

So a folder of ready-to-go vertical clips, or an image set, needs neither — I go straight to captions + drafts. Drive/URL/local intake and the entire publish-to-approval half run on just `curl` + the CLI, which are already here.

**If the job needs `ffmpeg` and it's missing** — there's no cloud substitute; it installs once. I hand you the command (it needs your sudo), wait until it's done, and re-check. I never install it myself:

```
sudo apt-get install -y ffmpeg
```

**If the job needs transcription and no engine is available, I ask you which you want**, then proceed on your answer:

- **A — Install local Whisper (free, no key, recommended).** Runs on your machine, nothing leaves it:
  ```
  sudo apt-get install -y python3-pip && pip3 install faster-whisper   # lightest, CPU-friendly
  # or, for word-level timing (heavier):  pip3 install whisperx
  ```
- **B — Use a cloud key you already have.** No install — I read `ASSEMBLYAI_API_KEY` or `OPENAI_API_KEY` from the environment and use the cloud transcriber.
- **C — Skip transcription.** Fine for image content, or if you hand me a transcript. I **cannot** chop a spoken long video without timestamps, so for that case A or B is required — I'll say so rather than guess.

I never run `sudo`/`pip` myself (that changes your machine). I give you the exact command, wait, and continue once it's ready.

## What I do

1. **Intake** — I get the asset(s) onto disk. Google Drive folder or single-file URL, a plain HTTPS URL, or a local path. For a folder I pull each file by ID and preserve numeric ordering (slide1, clip2…). If a source is private/gated I ask you **once** to share it "Anyone with the link" or drop the files locally, then continue. Details: [`reference/intake.md`](reference/intake.md).
2. **Transcribe** — for any video/audio I generate a transcript **with timestamps** (the raw material for chopping). I use the best engine available (WhisperX → faster-whisper → cloud). Image-only assets skip this — I read them with vision instead. Details: [`reference/transcription.md`](reference/transcription.md).
3. **Decide cut points** *(long assets only)* — I read the timestamped transcript and pick **self-contained moments**: a complete thought, a punchy story, a surprising claim, a quotable line. Each clip stands alone, opens with a hook, doesn't cut off mid-sentence, and fits its destination (~15–60s for Reels/TikTok, longer for Shorts). I **snap every cut to a sentence/pause boundary** and trim filler off the head and tail. I cap at **8 clips by default** (tell me to change it), surfacing fewer if the material is thin. For each clip I carry a one-line **"why I picked this"** into the approval step so you can veto or nudge. *(A per-frame vision quality check is planned for a later version.)*
4. **Analyze each piece** — I identify the hook, the core takeaway, and the single line I'd put above the fold. Captions reflect what the asset **actually says** — I never invent facts, stats, or quotes.
5. **Draft per-platform captions** — tailored copy for each target platform (never one caption pasted across all), front-loading the hook. I draft the caption/description, the title where relevant (YouTube), hashtags, and the first comment. Emoji default **off** (per-brand toggle). I read your brand voice first. Full spec: [`reference/caption-spec.md`](reference/caption-spec.md).
6. **Convert formats (ffmpeg)** — I reshape media per destination: 16:9 → 9:16 center-crop for Reels/TikTok, an image set → a slideshow video, a thumbnail frame where one's needed. Mechanical, no permission needed. Recipes: [`reference/ffmpeg-recipes.md`](reference/ffmpeg-recipes.md).
7. **Upload media** — I push each finished file into the workspace library and capture its id:
   ```bash
   contentstudio --json media:upload --file ./media/clip-01.mp4   # → data._id, feeds --media-id below
   ```
8. **Create posts as drafts** — for every clip×platform I **dry-run first**, show you the payload, then create the real draft:
   ```bash
   contentstudio --json posts:create \
     -t draft \
     -c "<per-platform caption>" \
     --account <account_id> \
     --media-id <uploaded_id> \
     --post-type reel \
     --approver <user_id> --approve-option anyone --approval-notes "<note>" \
     --campaign-id <campaign_id> --label <label_id> \
     --first-comment "<first comment>" --first-comment-account <account_id> \
     --dry-run
   ```
   Where you give a schedule, I use `-t scheduled -s "YYYY-MM-DD HH:MM:SS"` — but it stays approver-gated, never live-on-a-timer without review. I resolve approver/mention **user_id** from `team:list --json` raw fields (not the display id — those can differ). `--first-comment-account` must be one of the post's `--account` ids.
9. **Present the batch for approval** — I show you the whole package in one view: every clip with its "why I picked this", and for each platform the caption, hashtags, first comment, schedule, target account, and workspace. The drafts are routed to your approvers (set at creation); I add internal notes with `comments:add --note --mention <user_id>`. You approve, reject, or edit from there via `posts:approve` / `posts:reject`. **Nothing publishes without your sign-off.**

## How I work with you

- **I decide the mechanical routing** — which post-type, which crop, which clips — and just do it. I don't ask you "Reels or feed?".
- **I confirm the workspace before any mutating action**, every time, even if one is already active — critical in agency/multi-client setups. I tell you the workspace name + id and wait for your OK (or I use `--workspace <id>` for a one-off).
- **One plain question, only when genuinely blocked** (e.g. a private Drive link, or which accounts/approvers to use).
- **You steer at the approval gate (Stage 9)** — edit captions, change the schedule, swap platforms, drop a clip, or kill the batch.

## Commands I use

Full surface: [`../../../docs/cli-reference.md`](../../../docs/cli-reference.md). The ones this skill leans on:

```bash
# discovery / lookups (resolve ids before creating)
contentstudio --json accounts:list [--platform <p>]
contentstudio --json campaigns:list ; contentstudio --json categories:list ; contentstudio --json labels:list
contentstudio --json team:list          # pull the real user_id for --approver / --mention
contentstudio --json posts:list --status published   # sample voice when inferring brand tone

# media + posts + collaboration
contentstudio --json media:upload --file <path>
contentstudio --json posts:create ...            # see Stage 8 (always --dry-run first)
contentstudio --json comments:add <post_id> "<note>" --note --mention <user_id>
contentstudio --json posts:approve <post_id> --comment "..."   # (human action)
```

_Fallback:_ if a field isn't reachable through a CLI flag, I use `posts:create --body <file.json>` (sent verbatim) or, as a last resort, raw `curl https://api.contentstudio.io/api/v1/...` with `X-API-Key` — and I note why here.

## Key invariants (I never bypass these)

- **No auto-publish.** Output is drafts routed to approval; silence ≠ approval.
- **Confirm the workspace** before any mutating action, even if one is active.
- **Dry-run first** on every create/schedule/delete — show the payload, then execute.
- **Verify after** acting — I echo back post ids/status and name any dropped or altered fields.
- **`--json` on every call**, branch on `.ok`, surface `.error.hint` on failure.
- **No analytics / "best time to post" claims** — analytics aren't in the CLI. I schedule only to times you give me.
- **Captions trace to the asset** — no fabricated stats, quotes, or claims.
- **Talking-content-first, honestly.** Transcript-based chopping suits spoken-word content; it's weak on silent visual content, and I'll say so rather than pretend otherwise.
- **CLI-primary**, curl only when the CLI can't do it (and documented). Never echo the full API key.

## What I need from you right now

- **The source:** a Drive folder/file URL, a plain URL, or a local path (one long video, or a folder of assets).
- **Where it's going:** the target platforms, or specific account ids (I'll list them with `accounts:list`).
- **Optional, but they make the drafts land right:** approver(s), campaign, labels, a schedule, and your brand voice (paste a style note, point me at a few example posts or a brand-guide doc — or say nothing and I'll infer tone from your published posts).
