# Architecture

A single binary, `yopes`. Rust with Tokio for async, Ratatui for the
interface. One focused session, restored between runs.

## Module map

```
src/
├── main.rs          Event loop: terminal setup, input dispatch, redraw pacing.
├── backend.rs       HTTP + streaming against OpenAI-compatible endpoints and Ollama.
├── catalog.rs       models.dev provider and model discovery.
├── config.rs        Saved connections and per-provider keys (config.json).
├── credentials.rs   Credential store: argon2 + chacha20poly1305 sealing.
├── diff.rs          Unified and side-by-side diffs for the approval dialog.
├── logos.rs         models.dev SVG logos, rasterised and cached on disk.
├── session.rs       The one session: messages, titles, task list, persistence.
├── skills.rs        SKILL.md discovery and slash invocation.
├── temp.rs          Scratch file locations and unique temp paths.
├── update.rs        `yopes update` self-update with checksum verification.
├── app/             TUI state, one module per concern:
│   ├── mod.rs       The App struct: fields, command specs, shared helpers.
│   ├── connect.rs   The /connect flow: stages, catalog browsing, key entry.
│   ├── format.rs    Message formatting helpers.
│   ├── images.rs    Image paste: decode, scale, half-block rendering.
│   ├── keys.rs      Key event handling: composer, palette, approval, scrolling.
│   ├── mode.rs      Build / plan / chat modes and their prompts.
│   ├── palette.rs   The popout command palette.
│   ├── pickers.rs   Model, session, and skills pickers (state side).
│   ├── stream.rs    Stream event handling: tokens, tool calls, retries.
│   └── turn.rs      Turn lifecycle: send, run tools, disconnect, safe commands.
├── ui/              One module per panel:
│   ├── mod.rs       Draw dispatch, frames, truncation, padding, mascot.
│   ├── approval.rs  Tool approval dialog with the diff viewer.
│   ├── composer.rs  Input line, hints, retry footer.
│   ├── connect.rs   The /connect panel with the logo band.
│   ├── help.rs      The scrollable help overlay.
│   ├── markdown.rs  Rich Markdown rendering for the transcript.
│   ├── pickers.rs   Popup pickers (view side).
│   └── transcript.rs The conversation view and the click map.
└── tools/           The tool surface:
    ├── mod.rs       Definitions, approval rules, previews, system prompt.
    ├── files.rs     list_dir, read_file, write_file, edit_file, multi_edit.
    ├── search.rs    glob, grep.
    ├── shell.rs     run_command, bash_background, bash_output, bash_kill.
    ├── todo.rs      todo_write.
    └── web.rs       web_search, web_fetch, delegate.
```

## Data flow

1. Input lands in `app/keys.rs`, which maps keys to actions on the `App`
   state.
2. A submitted prompt becomes a request in `app/turn.rs`; `backend.rs` streams
   the response, retrying bounded with `Retry-After`.
3. Stream events flow through `app/stream.rs`: tokens append to the
   transcript, tool calls queue for approval.
4. Approval goes through `tools/mod.rs` (risk rules) and `ui/approval.rs`
   (diff viewer); results go back to the model and the turn continues.
5. Rendering walks the panels in `ui/mod.rs`; the transcript keeps a click map
   so tool frames are clickable.

## Where to add things

- A new tool: the lockstep checklist in
  [ADDING-A-TOOL.md](https://github.com/Jamicow6/YopesCLI/blob/main/docs/ADDING-A-TOOL.md).
- A new slash command: the `COMMANDS` spec list in `src/app/mod.rs`, the
  handler in `src/app/turn.rs`, and a row in the wiki's
  [Commands](Commands) page.
- A new panel: a module under `src/ui/`, dispatched from `ui/mod.rs`.
