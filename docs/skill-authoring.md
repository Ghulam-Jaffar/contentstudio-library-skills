# Authoring a skill

Every skill in this library follows the same shape so they feel like one product. Copy [`_template/SKILL.template.md`](../_template/SKILL.template.md) into `.claude/skills/<skill-name>/SKILL.md` and fill it in.

## Folder layout

```
.claude/skills/<skill-name>/
├── SKILL.md          # required — the manifest + workflow
├── reference.md      # optional — long API/payload detail kept out of SKILL.md
└── templates/        # optional — JSON body templates, ffmpeg presets, etc.
```

Keep `SKILL.md` focused; push long payload specs into `reference.md` and link to it.

## Frontmatter (required)

```yaml
---
name: cs-<verb-or-noun>          # kebab-case, unique, prefix with cs-
description: >-                   # THIS is what triggers the skill — pack it with
  Use when the user wants to <task>. Triggers on "<phrase>", "<phrase>", "<phrase>".
allowed-tools: Bash, Read, Write  # optional — restrict to what the skill needs
---
```

The `description` is the router. Lead with *when to use*, then list concrete trigger phrases a user would actually type.

## Body structure (in order)

1. **Voice** — first person, present tense ("I schedule your posts…").
2. **Preflight** — the check that runs before anything else (see snippet below).
3. **What I do** — numbered workflow stages, end to end.
4. **How I work with you** — what I decide vs. what you steer; one-question-when-blocked.
5. **Commands I use** — the specific CLI commands, linking to `docs/cli-reference.md`.
6. **Key invariants (I never bypass these)** — the safety rules.
7. **What I need from you right now** — the minimal inputs to start.

## Preflight snippet (paste into every skill)

```bash
# 1) CLI present?
command -v contentstudio >/dev/null 2>&1 || {
  echo '{"ok":false,"error":{"type":"MissingCLI","hint":"npm i -g contentstudio-cli"}}'; exit 1; }
# 2) Authenticated?
contentstudio auth:status --json
# 3) Workspace selected?
contentstudio workspaces:current --json
```

Branch on `.ok`; if auth/workspace is missing, tell the user the exact fix command and stop.

## The invariants (non-negotiable, from the library README)

- **No auto-publish** — explicit approval before shipping; silence ≠ approval.
- **Dry-run first** — run the mutating command with `--dry-run`, show the payload, *then* execute for real.
- **Verify after** — echo back post IDs / status; name any dropped or altered fields.
- **`--json` always** — parse the envelope, branch on `.ok`, surface `.error.hint` on failure.
- **CLI-primary** — only drop to raw `curl` when the CLI can't do it, and document why.
- **No secrets in the repo** — rely on the CLI's `~/.config` store; never echo the full API key.

## Checklist before a skill is "done"

- [ ] `name` is `cs-`-prefixed and unique; `description` has real trigger phrases
- [ ] Preflight check included
- [ ] Every mutating step has a `--dry-run` preview + approval gate
- [ ] Post-action verification step present
- [ ] All CLI calls use `--json` and handle `.ok == false`
- [ ] Any curl fallback is documented with the CLI command it replaces
- [ ] Added to the catalog table in the root `README.md`
