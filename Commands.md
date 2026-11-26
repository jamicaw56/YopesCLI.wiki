# Commands

Type `/` to open the palette below the composer; keep typing to filter, `Up` /
`Down` to choose, `Tab` to complete, `Enter` to run. Argument words complete
too, so `/set theme da` offers `dark` without memorising the usage line.

The table stays short on purpose: related actions live under one verb rather
than a dozen one-word entries.

| Command | What it does |
| --- | --- |
| `/help` | Keys, commands, and the version (`F1` does the same) |
| `/session [action]` | Sessions and tabs: `list`, `new`, `tab`, `rename <title>`, `close`, `next`, `prev`, `1-9` |
| `/provider [action]` | `connect`, `disconnect [name]`, `models [name]` |
| `/models [name]` | Pick a model from the endpoint's saved list, or switch by name |
| `/set [key] [value]` | Change a setting — see below; bare `/set` prints them all |
| `/settings` | The same settings in a panel driven by the arrow keys |
| `/generate <prompt>` | Ask the endpoint's image model for a picture |
| `/stats` | Tokens spent by every run on this machine |
| `/run <command>` | Run a shell command in the workspace, outside the model |
| `/cd <path>` | Change the working directory |
| `/agents` | Read the subagent responses from `delegate` calls |
| `/skills` | List installed skills and where each came from |
| `/mcp [list\|reload]` | MCP servers, their state, or re-read the config |
| `/revert` | Pick an earlier prompt, edit it, and run it again |
| `/goal <text>` | The objective the model must reach; `/goal clear` drops it |
| `/compact` | Summarize older turns now |
| `/export [file]` | Copy the transcript as Markdown, or save it to a new file |
| `/fork` | Copy this conversation into a new tab |
| `/init` | Have the model draft `AGENTS.md` for the workspace |
| `/quit` | Save and quit |

## `/set`

| Setting | Values |
| --- | --- |
| `tools` | `on`, `yolo`, `ask`, `off`, `dangerous` — see [Tools](Tools) |
| `theme` | `auto` plus thirteen palettes — see [Themes](Themes) |
| `weather` | `<city>` to make theme `auto` follow the forecast, `off` to stop |
| `system` | `<text>` appends to the built-in prompt; `off` removes it |
| `compact` | `on`, `off`, or `now` for one immediate compaction |
| `effort` | `off`, `none`, `low`, `medium`, `high`, `xhigh` — sent as `reasoning_effort` |
| `discord` | `on`, `off`, or an application id for Rich Presence |

Bare `/set` prints one line with every setting and its current value.

## Behaviour while streaming

Read-only and setting commands work while the model is still answering:
`/help`, `/agents`, `/skills`, `/mcp`, `/settings`, `/goal`, `/export`, `/stats`,
`/generate`, `/quit`, `/session rename`, and `/set` (except `/set compact now`).
The rest swap the session, the provider, or the conversation, and are refused
until the turn ends.

## Notes

- `!<command>` at the start of a message runs a shell command in the workspace,
  exactly like `/run <command>`: the output lands in the transcript and no turn
  is sent to the model. `Esc` interrupts it.
- `/generate` saves `image-<stamp>.png` in the workspace and never overwrites an
  earlier image. `/generate --model <id> <prompt>` picks the image model.
- `/export` goes to the clipboard when the transcript fits (about 20 KB of
  Markdown); otherwise it writes `yopes-export-<id>.md` in the temp root, which
  `@file` can attach elsewhere. A named file is never overwritten.
- `/stats` reads `~/.yopes/usage.json`: totals, request count, active days, a
  13-week heatmap, and the five busiest days. `Esc` closes it.
- `/agents` opens the runs recorded by `delegate`; clicking a run in the sidebar
  opens the same viewer.
- After the first reply of a new session the model gives it a short title, used
  by `/session list`, Alt+H and the header tab. `/session rename <title>` (or
  `Ctrl+R`) sets one by hand and stops the auto-namer.
- `/tools` from older builds is gone; the permission mode lives in `/set tools`
  and in the `Shift+Tab` cycle.
