# Sessions

Every conversation is a saved session file; every tab holds one. Nothing is
lost by closing the terminal.

## Where they live

`~/.yopes/sessions/session-<millis>.json`, one per session, named by timestamp so
a new session never reuses a file.

| Flag | Effect |
| --- | --- |
| `--session <path>` | Read and write that file instead of a new one |
| `--resume` / `-r` | Continue the most recent session, including a turn that was cut off mid-stream |
| `--no-save` | Ephemeral: nothing is loaded and nothing is written |

A plain `yopes` start begins a new session file; old ones are opened from the
browser (`Alt+H`) or the `/session` picker. Writes happen after a submitted
prompt and after a reply finishes, stops, or fails — not for every streamed
token.

## Finding and naming

- `Alt+H` browses saved sessions; `/session list` opens the same picker (type to
  filter, `↑↓`, `Enter`).
- `Ctrl+N` starts a fresh session; the old one stays saved.
- After the first reply the model gives the session a short title.
- `Ctrl+R` or `/session rename <title>` names it by hand — a manual name stops
  the auto-namer.

## Tabs

Up to nine sessions side by side, each with its own streaming request, tool
queue and history: `Ctrl+T` opens one, `Alt+W` closes it, `Alt+←` / `Alt+→`
switch, `Alt+1`…`Alt+9` jump. `/session tab`, `/session close`,
`/session next`, `/session prev` do the same from the composer.

`/fork` copies the current conversation into a new tab so you can try a second
direction without losing the first; the fork keeps the permission mode and the
mode.

## `/goal`

`/goal <what to achieve>` pins the objective into every request's system note, so
compaction cannot drop it. `/goal clear` removes it. The footer shows
`goal 3/7 · 43%` from the `todo_write` checklist — no checklist, no invented
number.

## `/revert`

Opens a picker over past prompts. Choose one, edit the text, and it runs again in
place of the original exchange.

## Compaction

`/compact` summarizes older turns immediately. Automatic compaction is on by
default (`auto_compact` in the config, `/set compact on|off`) and fires when the
context fills; `/set compact now` forces one.

## Leaving and reporting

`/export [file]` turns the transcript into Markdown — the clipboard when it fits
under ~20 KB, otherwise `yopes-export-<id>.md` in the temp root. A named file is
written into the workspace and never over an existing one. `@file` attaches the
result to another session.

`/stats` is the machine-wide ledger: `~/.yopes/usage.json` has a row per local
day, and the panel shows totals, request count, active days, a 13-week heatmap
and the five busiest days.

Done and needs-approval pings fire a terminal bell and a Windows toast: one when
a turn finishes, one when an approval panel opens.
