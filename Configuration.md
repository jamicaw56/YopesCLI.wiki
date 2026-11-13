# Configuration

CLI flags override environment variables. Nothing else is required: without
either, yopes uses the saved `/connect` connection.

## CLI and environment

| CLI | Environment | Default |
| --- | --- | --- |
| `--provider openai\|ollama\|anthropic\|gemini` | `YOPES_PROVIDER` | Saved `/connect` connection, inferred when an API key is set, otherwise unconfigured (run `/connect`) |
| `--model <name>` | `YOPES_MODEL` | Provider-specific |
| `--base-url <url>` | `YOPES_BASE_URL`, then provider-specific (`OPENAI_BASE_URL`, `OLLAMA_BASE_URL`, `ANTHROPIC_BASE_URL`, `GEMINI_BASE_URL`) | Provider-specific, or the endpoint saved by `/connect` |
| `--session <path>` | `YOPES_SESSION` | Platform-local application data directory |
| `--system-prompt <text>` | `YOPES_SYSTEM_PROMPT` | Nothing, unless set with `/system` |

> **Note**: Anthropic and Google Gemini native endpoints are newly supported and not yet fully field-tested.

Use `--no-save` for an ephemeral session. Session writes happen after
submitted prompts and completed, stopped, or failed responses — not for every
streamed token.

## Configuration file

The saved connection lives in the platform configuration directory:
`%APPDATA%\Yopes\Yopes\config\config.json` on Windows. Schema (version 1):

```json
{
  "version": 1,
  "provider": "custom",
  "provider_name": "Example",
  "model": "model-a",
  "base_url": "https://api.example.com/v1",
  "api_key_env": null,
  "auth": "bearer",
  "models": [{ "id": "model-a", "name": "Model A" }],
  "system_prompt": null,
  "custom_providers": [],
  "provider_keys": {
    "https://api.example.com/v1": {
      "provider_id": "openai",
      "provider_name": "OpenAI",
      "secret": {
        "encrypted": false,
        "api_key": "sk-…"
      }
    }
  }
}
```

- `provider_keys` maps a base URL to the provider's saved state: the models.dev
  provider id and name, plus the sealed key. This is what makes a second
  connection never ask for the key again.
- `secret` is a `StoredSecret`: plaintext (`api_key`), or encrypted (`encrypted:
  true` with the Argon2 `salt`, the XChaCha20-Poly1305 `nonce`, and the
  `ciphertext`). Encrypted secrets prompt for the password when yopes starts.
- The legacy top-level `secret` field is still read as a fallback when there is
  no `provider_keys` entry for the endpoint, so existing configurations keep
  working; no version bump was needed.
- `auth` is one of `bearer`, `x-api-key`, `none`.
- Keys are never written to the session file.

## Skills and project context

- `AGENTS.md` files in the workspace feed the project instructions sent with
  every message; other Markdown files are not sent.
- Skills are discovered from `.yopes/skills`, `~/.yopes/skills`, and the
  Claude Code skill directories — see [Skills](Skills).
