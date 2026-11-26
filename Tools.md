# Tools

Tools are offered to OpenAI-compatible, Anthropic and Gemini providers (Ollama
gets none, since it has no tool-call format here). MCP servers add their own.

## The surface

- **Read**: `list_dir`, `read_file`, `multi_read`, `read_all`, `read_image`,
  `glob`, `grep`.
- **Write**: `write_file`, `edit_file`, `multi_edit` (a batch that applies only
  if every edit validates), `apply_patch` (add/delete/update/rename across files
  in one envelope).
- **Move**: `move_to` re-roots relative paths; outside the workspace or the temp
  root it asks first.
- **Run**: `run_command`, plus `bash_background` / `bash_output` / `bash_kill`
  for long or detached work.
- **Web**: `web_search` (Tavily with a key, DuckDuckGo otherwise, both capped at
  10 results), `web_fetch` (tags and scripts stripped, response capped).
- **Plan**: `todo_write` keeps the task list in the saved session and shows it in
  the Progress panel (`Ctrl+P` folds it).
- **Subagents**: `delegate`, `message_subagent`, `stop_subagent`.
- **Desktop**: `computer_use` on Windows.
- **Tabs**: `check_session`, `talk_to` — one tab can read and message another.
- **MCP**: `mcp__<server>__<tool>`, plus `mcp__<server>__list_resources` and
  `mcp__<server>__read_resource` when a server declares resources.

`glob`, `grep`, `list_dir`, `multi_read` and `read_all` honour `.yopesignore` at
the workspace root: one pattern per line, `#` comments, `!` negation, `/` anchor,
trailing `/` for directories, `*`, `?` and `**`. No file, no filtering.

## Permission modes

`/set tools <mode>` or `Shift+Tab` (which cycles `on` → `yolo` → `ask`).

| Mode | Behaviour |
| --- | --- |
| `on` (default) | Workspace edits and reads run automatically; risky commands, desktop control, subagents, MCP and out-of-tree writes ask |
| `yolo` (alias `auto`) | Every call runs without asking |
| `ask` | Every risky, external, MCP, subagent or desktop call asks |
| `off` | Tools are not offered to the model |
| `dangerous` | Everything runs unattended, `computer_use` included |

`dangerous` is deliberately absent from the key cycle and is never saved: it
takes a typed command, and `Shift+Tab` drops it back to a normal mode. Keep it
for a machine you are watching.

## What always asks

Even in `on` mode these ask, because they spend money or reach outside the
workspace:

- `delegate` — a subagent spends tokens on your account.
- `talk_to` — a message wakes another tab's model into a whole new turn.
- `computer_use` — mouse and keyboard reach everything you could touch.
- any `mcp__*` call — a configured server runs its own code.
- `run_command` / `bash_background` calls the model marks `risk: true`.
- writes, patches, edits and `move_to` outside the tab's workspace or the temp
  root.

Pressing `a` on a dialog allows that tool for the rest of the session. Denials
and tool errors are handed back to the model, and the turn continues.

## Approvals and diffs

The dialog shows the arguments and, for file changes, a diff: unified with line
numbers and hunk headers by default, `v` for side-by-side. `Enter` runs, `a`
always allows, `Esc` denies. With an empty composer `v` toggles the diff style
for good, and `diff_sides` remembers it.

## Modes: build, plan, chat

`Tab` cycles the mode, shown in the footer and on the Discord card.

| Mode | Tools |
| --- | --- |
| `build` | Everything, per the permission mode |
| `plan` | Research only: `write_file`, `edit_file`, `multi_edit`, `apply_patch`, `run_command`, `bash_background`, `bash_kill` and `computer_use` are refused |
| `chat` | No tools at all |

## Shell

`run_command` probes for Git Bash (`where git` on Windows) and uses it; without
one it falls back to `cmd /C` on Windows and `sh -c` elsewhere. The background
trio uses the same detection and refuses cleanly instead of failing the turn
when no bash exists. Each call has a timeout; hooks and MCP calls have their own.

## Scratch files

Scratch work — scripts, downloads, logs — belongs in `%USERPROFILE%\Temp` on
Windows, the platform temp directory elsewhere. The model is told this in the
system prompt, so a script it writes lands there instead of your project, and
writes inside the temp root never ask for approval.

## Subagents

`delegate` hands one self-contained task to a subagent with the same tools, its
own empty conversation, and the same workspace. The call returns immediately
with a run id; parallel runs stream in the sidebar and each answer is readable
with `/agents` or by clicking the run.

A run's own "done" does not finish it: yopes checks the files it changed and the
commands it ran, then reports completed, failed, blocked or cancelled with that
evidence. Pass `expect_files` and `verify_command` in the task so the verdict has
something to check. `message_subagent` corrects a run mid-flight;
`stop_subagent` asks it for what it has.

Task phrasing decides whether a run writes anything — see
[DELEGATION.md](https://github.com/Jamicaw56/YopesCLI/blob/main/docs/DELEGATION.md).

## Desktop control

`computer_use` takes a screenshot, runs pointer, keyboard or wait steps, and
screenshots again. It draws its own visible click-through arrow, so your mouse
never moves while it works, and it reports the frame origin so image pixels map
back to screen coordinates. Windows only.
