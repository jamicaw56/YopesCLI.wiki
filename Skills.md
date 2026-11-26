# Skills

Skills are `SKILL.md` procedure packs the model loads on demand, in the Agent
Skills format Claude Code uses. They cost nothing until they are used.

## Where they live

Scanned in this order, first name wins:

1. `~/.yopes/skills/` — personal, every project.
2. `~/.claude/skills/`
3. `~/.claude/commands/` — the older one-file-per-command format.
4. `.yopes/skills/` in the workspace — committed, shared with the team.
5. `.claude/skills/` and `.claude/commands/` in the workspace.

A skill is a directory holding `SKILL.md`; a bare `.md` file is read as the
older command format. So existing Claude Code skills work unchanged, and a
personal skill of the same name overrides the project's.

## Format

YAML frontmatter, then instructions:

```markdown
---
name: deploy
description: Deploy the app. Use when the user asks to ship or release.
when_to_use: after the tests pass and the changelog entry exists
disable-model-invocation: false
---

## Steps
1. Commit the work.
2. Push the tag.
3. Watch the release workflow.
```

Frontmatter is hand-parsed, so unknown keys are ignored rather than fatal; a
malformed header leaves the file unloaded as a skill.

| Field | Effect |
| --- | --- |
| `name` | The `/name` used to invoke it |
| `description` | Shown to the model and in `/skills`; with `when_to_use` it is capped at 1536 characters |
| `when_to_use` | Extends the description the model sees |
| `disable-model-invocation` | `true` keeps the model from auto-loading it; you still can |
| `user-invocable` | `false` hides it from `/name`; the model still may use it |

## How they load

- The system prompt lists every installed skill's name and description. When the
  situation matches, the model reads the file with `read_file` and follows it.
- Type `/<name>` (for example `/deploy`) to invoke one yourself: the body is
  injected into the turn with your arguments, which works even with tools off.
- `/skills` lists what is installed and where each one came from, so a shadowed
  copy is easy to spot.

## Project context

`AGENTS.md` files in the workspace feed the project instructions sent with every
message; other Markdown files are not sent. `/init` has the model draft one —
it inspects build files, CI, the source layout, and an existing `AGENTS.md` or
`CLAUDE.md`, then writes under 60 lines of verified facts through the normal
tool approvals. Discovery of those files is bounded and cached, so a huge
directory does not stall the first send.
