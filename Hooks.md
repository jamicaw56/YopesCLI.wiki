# Hooks

`~/.yopes/hooks.json` runs your own shell commands around tool calls. Only the
global file is read: a cloned repository must not be able to run anything just
because you opened it.

```json
{
  "hooks": {
    "PreToolUse":  [{ "match": "run_command", "command": "echo about to run {tool}" }],
    "PostToolUse": [{ "match": "write_file|edit_file", "command": "cargo fmt --quiet" }],
    "Stop":        [{ "command": "echo turn finished" }]
  }
}
```

| Field | Meaning |
| --- | --- |
| `match` | One tool name, a `|`-separated list, or absent for every tool. Case-insensitive. |
| `command` | A shell command; `{tool}` expands to the tool's name |

## Events

| Event | When | What its output does |
| --- | --- | --- |
| `PreToolUse` | Before a tool runs | A non-zero exit **blocks** the call, and the hook's output becomes the tool's error |
| `PostToolUse` | After a tool returns | Output is appended to the tool result |
| `Stop` | When a turn chain finishes | Runs detached; output is not shown, which suits notifications and formatting |

Each hook gets 60 seconds; one that overruns is reported as timed out instead of
hanging the turn. Hooks run in the workspace, so `cargo fmt`, `prettier` and
linters see the project. A malformed `hooks.json` is reported in the next tool
result rather than silently skipped.

Hooks are separate from MCP servers and from the tool approval rules: a hook
does not need approval, which is exactly why the file is global-only.
