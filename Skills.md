# Skills

Skills are `SKILL.md` procedure packs the model loads on demand, in the Agent
Skills format Claude Code uses.

## Where they live

- `.yopes/skills/<name>/` in the workspace — committed, shared with the team.
- `~/.yopes/skills/` — personal, every project.
- `~/.claude/skills/`, `.claude/commands/`, and project `.claude/skills/` are
  read too, so existing Claude Code skills work unchanged.
- `~/.yopes/skills` and `~/.claude/skills` win over workspace copies of the
  same name; builtins keep their `/name` regardless.

## Format

Each file holds YAML frontmatter followed by instructions:

```markdown
---
name: deploy
description: Deploy the app. Use when the user asks to ship or release.
disable-model-invocation: true
---

## Steps
1. Commit the work.
2. Push the tag.
```

## How they load

- The builtin system prompt lists every installed skill's name and
  `description`; the model reads the file with `read_file` and applies it
  whenever the situation matches, so a skill costs nothing until it is used.
- Type `/<name>` (for example `/deploy`) to invoke a skill directly; the
  content is injected into the turn with your arguments, even when tools are
  off.

## Fields

| Field | Effect |
| --- | --- |
| `name` | The `/name` used to invoke it |
| `description` | Shown to the model and in `/skills` |
| `when_to_use` | Extends the description shown to the model |
| `disable-model-invocation` | `true` keeps the model from auto-loading it (you still can) |
| `user-invocable` | `false` hides it from `/name` (the model still may use it) |

Only these fields are known; others are ignored.
