# YopesCLI wiki

A fast, session-first AI harness for the terminal, built with Rust, Ratatui and
Tokio. One `App` owns the state, one event loop owns the I/O, and the render is a
pure function of that state.

This wiki holds the detail behind the README: every command, key, tool, MCP
server, hook, and configuration knob.

## Pages

- **[Commands](Commands)** — the twenty slash commands, their arguments, and what
  runs while a reply streams.
- **[Keys](Keys)** — the full keyboard and mouse map.
- **[Sessions](Sessions)** — saved sessions, tabs, `/goal`, `/revert`,
  `/export`, `/fork`, compaction, `--resume`.
- **[Connect](Connect)** — custom API endpoints, auth kinds, per-endpoint key
  storage and encryption, Anthropic and Gemini.
- **[Tools](Tools)** — the tool surface, permission modes, approvals, plan mode,
  `.yopesignore`, scratch files.
- **[MCP](MCP)** — `mcp.json` servers: stdio, HTTP, SSE, resources.
- **[Hooks](Hooks)** — `~/.yopes/hooks.json` around tool calls.
- **[Skills](Skills)** — `SKILL.md` procedure packs and how they load.
- **[Themes](Themes)** — the thirteen palettes, `auto`, the clock and the weather.
- **[Configuration](Configuration)** — CLI flags, environment variables, and the
  `~/.yopes/config.json` schema.
- **[Troubleshooting](Troubleshooting)** — common problems and fixes.
- **[Architecture](Architecture)** — the module map and where to add things.

## Install

`npm install -g yopes` (Node 16+): the package downloads the release binary for
your platform, verifies its SHA256, and installs the `yopes` command.

Or take the build for your platform from
[Releases](https://github.com/Jamicaw56/YopesCLI/releases) —
`yopes-Windows-X64.zip` or `yopes-Linux-X64.tar.gz` — and run the installer on
Windows:

```powershell
irm https://raw.githubusercontent.com/Jamicaw56/YopesCLI/main/install.ps1 | iex
```

The script picks the latest release, verifies `SHA256SUMS`, installs
`yopes.exe` to `%LOCALAPPDATA%\Programs\yopes`, and adds it to your user PATH.
`yopes update` does the same thing later, from inside the app.

To build from a checkout you need Rust 1.85+ (edition 2024): `cargo build
--release`, then run `target/release/yopes`. See
[CONTRIBUTING.md](https://github.com/Jamicaw56/YopesCLI/blob/main/CONTRIBUTING.md).

## First run

There is no built-in provider directory. YopesCLI talks to an OpenAI-compatible
endpoint you connect yourself.

1. `/provider connect` → **Add custom API**. Name it, paste the completion URL,
   paste the token; the model is picked from the endpoint's own list.
2. Type a message. Tools that need permission show their arguments and a diff;
   `Enter` allows one call, `a` allows that tool for the session, `Esc` denies.
3. `/` opens the command palette, `F1` shows every key and command, `/settings`
   changes settings with the arrow keys.

## Files

Everything user-level lives under `~/.yopes/`:

| Path | What it holds |
| --- | --- |
| `~/.yopes/config.json` | Connection, saved providers, keys, theme, permission mode, effort |
| `~/.yopes/sessions/` | One JSON file per session |
| `~/.yopes/skills/` | Personal `SKILL.md` packs |
| `~/.yopes/mcp.json` | MCP servers (global) |
| `~/.yopes/hooks.json` | Tool-call hooks |
| `~/.yopes/usage.json` | Token ledger behind `/stats` |

A cloned repository can add `.yopes/skills/`, `.mcp.json`, `AGENTS.md` and
`.yopesignore`, but it cannot add hooks: those are read from the global file
only.
