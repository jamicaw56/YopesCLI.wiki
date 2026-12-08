# Configuration

CLI flags override environment variables, and both override the saved
`/provider connect` connection. Nothing is required: a saved connection alone is
enough to start.

## Flags

| Flag | Environment | Default |
| --- | --- | --- |
| `--provider openai\|ollama\|anthropic\|gemini` | `YOPES_PROVIDER` | Saved connection; inferred from an API key when one is set; otherwise unconfigured (run `/provider connect`) |
| `--model <name>` | `YOPES_MODEL` | The endpoint's saved model |
| `--base-url <url>` | `YOPES_BASE_URL`, then `OPENAI_BASE_URL` / `OLLAMA_BASE_URL` / `ANTHROPIC_BASE_URL` / `GEMINI_BASE_URL` | The endpoint saved by `/provider connect` |
| `--session <path>` | `YOPES_SESSION` | A new file in `~/.yopes/sessions/` per start |
| `--resume`, `-r` | — | Continue the most recent session, including a turn cut off mid-stream |
| `--no-save` | — | Load nothing, save nothing |
| `--system-prompt <text>` | `YOPES_SYSTEM_PROMPT` | Nothing, unless `/set system` set one |

`YOPES_PROVIDER` also accepts `none` / `unconfigured`, `openai-compatible`,
`claude` and `google`.

## Subcommands

| Command | Effect |
| --- | --- |
| `yopes update` | Check for a newer release, install it, and restart |
| `yopes run "<task>"` | Run one task with no interface, then exit when the agent is idle. Exit code 0 on success, non-zero when the provider fails. Global flags apply (`--no-save`, `--model`, …) |

## Other environment variables

| Variable | Used for |
| --- | --- |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `GOOGLE_API_KEY` | The key for `--provider`, without `/provider connect` |
| `TAVILY_API_KEY` | Upgrades `web_search` from DuckDuckGo to Tavily |
| `TMPDIR` | Where scratch files go off Windows (`%USERPROFILE%\Temp` on Windows) |

## `~/.yopes/config.json`

One file. Never contains session history; keys live here or in nothing.

```json
{
  "version": 1,
  "provider": "custom",
  "provider_name": "Example",
  "model": "model-a",
  "base_url": "https://api.example.com/v1",
  "auth": "bearer",
  "models": [
    { "id": "model-a", "name": "Model A", "context_window": 128000 }
  ],
  "system_prompt": null,
  "auto_compact": true,
  "theme": "auto",
  "permission": "on",
  "diff_sides": false,
  "reasoning_effort": "medium",
  "discord_off": false,
  "tavily_api_key": null,
  "weather": { "name": "Lisbon", "lat": 38.72, "lon": -9.14 },
  "provider_keys": {
    "https://api.example.com/v1": {
      "provider_kind": "custom",
      "provider_name": "Example",
      "models": [{ "id": "model-a", "name": "Model A" }],
      "secret": { "encrypted": false, "api_key": "sk-…" }
    }
  },
  "custom_providers": []
}
```

| Field | Meaning |
| --- | --- |
| `version` | Schema version, currently `1` |
| `provider`, `provider_name`, `model`, `base_url`, `auth` | The active connection |
| `auth` | `bearer`, `jwt`, `x-api-key` or `none` |
| `models` | The endpoint's model list, with optional `name`, `input_cost`, `output_cost`, `context_window` |
| `provider_keys` | Every connected endpoint, keyed by base URL, with its own sealed secret and model list — this is what makes reconnecting never ask again |
| `custom_providers` | Saved custom endpoints, each with `id`, `name`, `base_url`, `auth`, `models`, `models_url`, `secret` |
| `secret` | Legacy single-key field, still read when `provider_keys` has no entry for the endpoint |
| `system_prompt` | Text appended to the built-in prompt |
| `auto_compact` | Summarize older turns when the context fills (default `true`) |
| `theme` | A palette name, `auto`, or `rgb` |
| `motion` | `auto`, `full`, `calm` or `still`: the pinned animation level |
| `border` | `rounded`, `square`, `double` or `thick`: the frame every panel draws |
| `permission` | `on`, `yolo` or `ask`; `dangerous` is never saved |
| `diff_sides` | Side-by-side diffs when `true` |
| `reasoning_effort` | `low`, `medium`, `high`, `xhigh`, or absent for the provider default |
| `discord_client_id`, `discord_off` | Rich Presence application id, and the off switch |
| `tavily_api_key` | Overridden by `TAVILY_API_KEY` |
| `weather` | The place `/set weather` saved; absent means off |
| `last_seen_version` | The build whose changelog popup was already shown |
| `api_key_env` | Legacy field naming an environment variable instead of a stored key |

A `secret` is either plaintext (`api_key`) or encrypted (`encrypted: true` with
the Argon2 `salt`, the XChaCha20-Poly1305 `nonce`, and the `ciphertext`);
an encrypted key prompts for its password when yopes starts. Configs from older
builds in the per-OS application directory are copied into `~/.yopes/` once.

## Project context

- `AGENTS.md` in the workspace is sent as project instructions with every
  message; other Markdown is not.
- `.yopesignore` filters the file walkers — see [Tools](Tools).
- `.yopes/skills/` and `.mcp.json` are read from the workspace.

Handy when a config needs surgery: `/provider disconnect <name>` removes a
provider cleanly, and editing `permission` back to `on` restores approval
prompts after `dangerous`.
