# Troubleshooting

## Providers and keys

**It asks for the key every connection.** Keys are stored per base URL in
`provider_keys`. If the URL changed even slightly — different host case, added
path, dropped trailing slash — it looks like a new endpoint. Reconnect once and
the new URL is remembered. `/provider disconnect <name>` clears a stale entry.

**The model list is empty.** Models are fetched from `<endpoint>/models`. An
endpoint that needs a different URL there can be pointed at one; the field name
in the config is `models_url`. A list can also be typed by hand: `a` in the model
list adds one.

**An encrypted key will not open.** There is no recovery: the password is the
only key. `/provider disconnect <name>`, then connect again and paste the key.
Choosing `Enter` with an empty password stores it unencrypted instead.

**Anthropic or Gemini behaves oddly.** Both are native protocols newer than the
OpenAI path — streaming and tool calls work, but the edges are less worn. Check
`--base-url` first: a wrong base URL produces a plausible-looking error from the
wrong API.

**The provider rejects `reasoning_effort`.** Some strict endpoints refuse
`xhigh`. The request retries without the hint and yopes remembers the refusal
for that model, so this fixes itself. `/set effort off` stops sending it.

**It answers but never calls tools.** A custom endpoint that rejects tool-call
history gets retried without tools, so the reply still arrives. If tools matter,
check the endpoint's documentation for tool support.

## Tools

**A tool never runs.** In order: is the mode `chat`? is `/set tools` `off`? Is
the provider Ollama, which gets no tools? Then check the approval dialog — a
denied call comes back to the model as a denial, not an error.

**Approval prompts never stop.** That is `on` mode: risky commands, out-of-tree
writes, MCP calls, subagents and `computer_use` always ask. Press `a` to allow a
tool for the session, or `/set tools yolo` for none. `ask` is stricter, not
looser.

**It ran something without asking.** `yolo` and `dangerous` skip approvals, and
workspace-local edits never ask even in `on` mode. `Shift+Tab` returns to `on`.

**`run_command` behaves differently than my shell.** It prefers Git Bash on
Windows and falls back to `cmd /C` when none is found. The background trio
refuses with a message rather than failing the turn when no bash exists.

**`glob`, `grep` or `read_all` miss files.** `.yopesignore` at the workspace root
is filtering them; a `!` line re-includes.

## Images

**`Ctrl+V` pastes nothing for a screenshot.** Windows Terminal only sends text on
`Ctrl+V`. Use `Ctrl+G`, or right-click, to attach the clipboard image.

**An attached image disappeared.** Attachments ride the next message; `/new`
drops them.

## MCP

**A server shows `failed`.** `/mcp` names the state, and the error carries the
server's stderr tail. Usual causes: `command` not on PATH (stdio), a wrong `url`
or a missing `${VAR}` in `headers`. Startup gives up after 20 seconds.

**A project server is ignored.** `.mcp.json` is read from the launch directory,
not from the active tab's directory.

**Edits to the config do nothing.** `/mcp reload` re-reads both files and
restarts every server.

## Hooks

**A hook does not run.** Only `~/.yopes/hooks.json` is read — a hook in a
repository is ignored on purpose. `match` is a tool name or a `|`-separated list;
a typo matches nothing. A malformed file is reported in the next tool result.

**A turn is blocked.** `PreToolUse` exits non-zero on purpose: that blocks the
call and its output becomes the tool's error. Loosen the `match`.

## Interface

**Theme `auto` looks static.** It repaints on the minute, so a fresh session can
sit on one keyframe for up to a minute. `/set weather <city>` adds the sky, and
only while the theme is `auto`.

**The sky never changes.** Weather is opt-in and polls every 15 minutes through
Open-Meteo; with no saved place nothing is requested.

**No Discord card.** Discord has to be running. `/set discord off` and back on
reopens the socket. A custom application id needs `yopes_logo` uploaded under
Rich Presence art assets, or Discord refuses the card entirely.

**A huge directory freezes the first send.** `AGENTS.md` discovery is bounded and
cached; if it is still slow, add `node_modules`, `target` and friends to
`.yopesignore`.

**The changelog popup keeps appearing.** It shows once per build;
`last_seen_version` in the config tracks it.

## Updates

**`yopes update` fails.** It needs network access to GitHub Releases and the
release's `SHA256SUMS`. `yopes update` runs instead of the interface, so use it
from your shell; inside the app `!yopes update` runs the same thing and stops
older instances. The build that is installed starts on the next launch, not in
the current process. Re-run the installer
(`irm https://raw.githubusercontent.com/Jamicaw56/YopesCLI/main/install.ps1 | iex`)
or take the platform build from
[Releases](https://github.com/Jamicaw56/YopesCLI/releases).

## Building from source

`cargo fmt --all --check`, `cargo clippy --all-targets -- -D warnings` and
`cargo test` are the CI gates; Rust 1.85+ is required (edition 2024). CI runs the
same three on Linux and Windows — see
[CONTRIBUTING.md](https://github.com/Jamicaw56/YopesCLI/blob/main/CONTRIBUTING.md#tests).
