# Tools

Yopes offers tools to OpenAI-compatible providers (`openai` and `custom`):

- **Read**: `list_dir`, `read_file`, `glob`, `grep` (`grep` narrows matches to
  a file type like `*.rs`).
- **Write**: `write_file`, `edit_file`, `multi_edit` — a batch of edits applied
  to one or more files only after every replay validates; the approval dialog
  previews a combined diff across all touched files.
- **Run**: `run_command`, plus the background trio `bash_background` /
  `bash_output` / `bash_kill`.
- **Web**: `web_search`, `web_fetch` (HTML is stripped to text, response
  capped).
- **Other**: `todo_write` (task list in the saved session, shown in a Progress
  panel), and `delegate` — hands a self-contained subtask to a subagent on the
  same provider and model; it has no tools and returns its final answer as the
  tool result, with an approval prompt before it runs.

## Tool modes

| Mode | Behaviour |
| --- | --- |
| `on` (default) | Reads run automatically; writes and commands ask for approval |
| `off` | Tools are not offered to the model |
| `auto` | Every tool call runs automatically |
| `ask` | Every tool call asks for approval |

## Approval

When a tool needs approval, yopes shows its arguments and, for `write_file`,
`edit_file`, and `multi_edit`, a diff of the change. The default view is a
unified diff with line numbers, hunk headers, red deletions, and green
insertions; press `v` for side-by-side. Press `Enter` to run the tool, `a` to
always allow that tool for the current session, or `Esc` to deny it. Denials
and errors are returned to the model, and the turn continues after each tool
result.

## Shell behaviour

`run_command` prefers Git Bash (found by probing `where git` on Windows) and
otherwise falls back to `cmd /C` on Windows or `sh -c` elsewhere. The
background trio uses the same detection; when no bash is found it refuses
gracefully and reports that to the model instead of failing the turn.

Commands marked `risk: true` by the model always ask, in every mode.

## Plan mode

In plan mode plans stay plans — `write_file`, `edit_file`, `multi_edit`,
`run_command`, and `bash_background` are denied before they can change
anything.

## Scratch files

The system prompt tells the model that scratch files (scripts, downloads,
logs) belong in `%USERPROFILE%\Temp` on Windows (the platform temporary
directory elsewhere). The model's `run_command` scripts and downloads land
there, not in your project.
