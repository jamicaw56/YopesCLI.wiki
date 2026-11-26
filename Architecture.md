# Architecture

YopesCLI is a single-binary terminal UI. One `App` owns all state, one event
loop owns all I/O, and rendering is a pure function of `App`.

## Module map

| Module | Responsibility |
| --- | --- |
| `main.rs` | CLI subcommand dispatch (`update`, `run`), the `tokio::select!` event loop, and `dispatch` (turns an `Action` into a spawned task). Also the only place that drives a subagent's stream, because it owns the backend. |
| `terminal.rs` | `TerminalGuard` (raw mode, alternate screen, RAII restore) and the Ctrl+C interrupt future. |
| `clipboard.rs` | Platform-gated clipboard reads: image first, then text. |
| `app/` | The state machine. `mod.rs` holds `App` and the live-request state; `action.rs` the `Action` and report types; `commands.rs` the slash-command table and argument completions; `keys.rs` key routing; `turn.rs` the turn lifecycle and command handling; `stream.rs` streaming events; `tabs.rs` parked tab state; `mode.rs` the `build`/`plan`/`chat` modes and the `ToolsMode` permission modes; `settings.rs`, `pickers.rs`, `palette.rs`, `stats.rs`, `generate.rs`, `images.rs`, `mentions.rs`, `format.rs`; `connect/` the `/provider connect` wizard (`state.rs` stage machine, `keys.rs`/`text.rs`/`finish.rs` handlers); `delegate.rs` subagent run records and `/agents`; `talk.rs` cross-tab messages. |
| `ui/` | Rendering only: reads `&App`, writes ratatui frames. `mod.rs` holds `draw`, the mascot, the backdrop and text helpers; `transcript.rs`, `composer.rs`, `approval.rs`, `agents.rs` (sidebar, `/agents` picker, run viewer), `pickers.rs`, `connect.rs`, `settings.rs`, `stats.rs`, `help.rs`, `changelog.rs`, and `markdown/` (blocks, inline spans, tables). |
| `theme.rs` | Thirteen palettes plus `auto`: atomic index for the fixed ones, clock-blended keyframes for `auto`, and `daylight()` for the backdrop. |
| `backend/` | HTTP and SSE client for OpenAI-compatible, Anthropic, Gemini and Ollama endpoints: `mod.rs`, `messages.rs` request bodies, `retry.rs` backoff and refusal memory, `sse.rs` stream parsing. |
| `config/` | CLI arguments (`cli.rs`), the resolved `Config` and provider types (`mod.rs`), the on-disk JSON and persistence (`saved.rs`), including `~/.yopes` migration. |
| `credentials.rs` | Sealing and opening API keys (Argon2id + XChaCha20-Poly1305) and the password prompt. |
| `session.rs` | `Session`, `Message`, `ToolCall`, save/load with `.tmp`/`.bak` recovery, token estimation, compaction, Markdown export, `interrupted` flag for `--resume`. |
| `tools/` | The tool surface: `definitions.rs` schemas, `policy.rs` approval rules and the system prompt, `preview.rs` change previews, `mod.rs` registry and execution, `ignore.rs` the `.yopesignore` filter, one module per family (`files`, `search`, `shell`, `web`, `todo`, `patch`, `subagents`, `talk`, `computer`). |
| `mcp.rs` | MCP client and server registry: config files, transports, background startup, reconnects, resource tools. |
| `hooks.rs` | `~/.yopes/hooks.json` (`PreToolUse`, `PostToolUse`, `Stop`), run through the shell runner with a timeout. |
| `skills.rs` | `SKILL.md` discovery, frontmatter parsing, `/name` expansion. |
| `delegation.rs` | The run lifecycle and verdicts behind `delegate`. |
| `discord.rs` | Rich Presence: named-pipe IPC, handshake, `SET_ACTIVITY` on a worker thread, inert after `/set discord off`. |
| `changelog.rs` | The once-per-build changelog popup. |
| `notify.rs` | Done and needs-approval pings: terminal bell, plus a Windows toast. |
| `usage.rs` | The machine-wide token ledger in `~/.yopes/usage.json`, read by `/stats`. |
| `image_api.rs` | `/generate`: an OpenAI-compatible `/images/generations` call and the `image-<stamp>.png` name. |
| `model_api.rs` | Fetching model IDs from user-configured endpoints. |
| `temp.rs` | Where scratch files go: `%USERPROFILE%\Temp` on Windows, the platform temp dir elsewhere, unique per process and moment. |
| `weather.rs` | Open-Meteo polling for theme `auto`; weather codes mapped to the sky. |
| `diff.rs` | Line diffing, hunks, side-by-side rows. |
| `update.rs` | `yopes update`: release check, download, checksum, restart. |

## Data flow

```
terminal event ──► App::handle_key ──► Action
                                        │
                                   dispatch()  (main.rs)
                                        │
                        ┌───────────────┼───────────────┐
                        ▼               ▼               ▼
                   Backend::stream   tools::execute   model_api::fetch_models
                        │               │               │
                        ▼               ▼               ▼
                   StreamEvent      ToolEvent        model list
                        └───────────────┼───────────────┘
                                        ▼
                              App::on_stream_event
                              App::on_tool_result
                                        │
                                        ▼
                                     Action ──► dispatch() again
```

`App` never performs I/O. It returns an `Action`; `main` performs the work on a
task and feeds the result back through a channel. That keeps the UI thread free
and makes every state transition testable without a terminal.

Long-lived workers follow the same rule: Discord presence, weather, MCP startup
and the token ledger are threads or tasks that report through state, never
through a blocking call on the draw path.

## Redraw policy

Redrawing re-lays-out the whole transcript, so streaming text redraws at a fixed
cadence (`STREAM_REDRAW_MILLIS`) while input and lifecycle events get an
immediate frame. The clock-driven `auto` theme repaints on the minute even when
idle. See the loop in `main.rs`.

## Where to add things

- **A tool** — see [ADDING-A-TOOL.md](https://github.com/Jamicaw56/YopesCLI/blob/main/docs/ADDING-A-TOOL.md):
  schema in `tools/definitions.rs`, execution in the family module, approval
  rule in `tools/policy.rs`, and the system-prompt paragraph.
- **A slash command** — a `CommandSpec` in `app/commands.rs` (plus its argument
  words), then a branch in `App::command` in `app/turn.rs`.
- **A provider** — `ProviderKind` in `config/mod.rs`, then the request and parse
  branch in `backend/`.
- **A UI panel** — a `draw_*` function in the matching `ui/` module, called from
  `ui::draw`. Shared helpers live in `ui/mod.rs`, reached with `use super::*`.
- **A setting** — a field on `SavedConfig` in `config/saved.rs`, a loader
  function, and a `/set` branch plus an entry in `SET_KEYS`/`argument_words`.

`app/`, `ui/`, `backend/`, `config/` and `tools/` all follow one rule: shared
types, constants and imports stay in the folder's `mod.rs`, and submodules import
them with `use super::*`. New `App` methods are `pub(crate)`; submodule free
functions are `pub(super)` unless nothing outside calls them.

## Testing

Unit tests sit next to their module (`#[cfg(test)] mod tests`) and drive `App`
through keys and commands without a terminal; `diff_tests.rs` and
`weather_tests.rs` are the split-out suites. CI runs `cargo fmt --all --check`,
`cargo clippy --all-targets -- -D warnings` and `cargo test` on Linux and
Windows.
