# MCP

YopesCLI is an MCP client. Servers speak **stdio**, **streamable HTTP** or
**SSE**, and their tools join the tool list as `mcp__<server>__<tool>`
(names trimmed to the 64-character function-name limit).

## Config files

| File | Scope |
| --- | --- |
| `~/.yopes/mcp.json` | Global, every project |
| `.mcp.json` in the launch directory | Project |

Both are read at startup, global first, so a project server of the same name
replaces the global one. The launch directory, not the active tab's: one set of
servers serves the process.

```json
{
  "mcpServers": {
    "files": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "${HOME}/work"],
      "env": { "TOKEN": "${MCP_TOKEN}" },
      "cwd": "${HOME}",
      "timeout": 120
    },
    "remote": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "headers": { "Authorization": "Bearer ${MCP_TOKEN}" }
    },
    "legacy": {
      "url": "https://mcp.example.com/sse",
      "type": "sse",
      "disabled": true
    }
  }
}
```

- **stdio** needs `command` (plus optional `args`, `env`, `cwd`).
- **http** / **sse** need `url` (plus optional `headers`). `transport` is
  accepted as a spelling of `type`; with a `url` and no `type` the transport is
  HTTP.
- `timeout` is seconds per `tools/call` (default 60).
- `disabled: true` keeps a spec in the file without starting it.
- `${VAR}` and `${VAR:-default}` expand in any string, so tokens stay in your
  environment instead of the file.

## Lifecycle

Servers start on a background thread at launch, so a slow one never stalls the
first frame; the landing page lists each server, its tool count, and why it
failed if it did — connecting and listing tools times out after 20 seconds.

A call that hits a dead process or a dropped connection reconnects once and
retries. A server that answers with its own failure is reported to the model as
that failure rather than restarted. The stderr tail of a server that died is
part of the error.

A server that declares resources also gets `mcp__<server>__list_resources` and
`mcp__<server>__read_resource`, and its tool list follows `nextCursor` and
`notifications/tools/list_changed`. Prompts are not exposed yet.

## Using it

- `/mcp` (or `/mcp list`) shows every server: state, transport, scope.
- `/mcp reload` re-reads both files and restarts everything.
- Every `mcp__*` call asks for approval, in every mode except `yolo` and
  `dangerous`, because a configured server runs its own code.
- In plan mode MCP calls are still allowed: they are not a workspace write.
  Review what a server does before you rely on that.
