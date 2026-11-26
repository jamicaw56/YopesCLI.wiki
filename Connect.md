# Connect

`/provider connect` opens the only provider list YopesCLI has: **Add custom
API** plus every endpoint you saved earlier. There is no bundled provider
catalog — you connect the endpoint you already pay for.

## Add custom API

Three fields, one line each; `Tab` / `↑` / `↓` move between them.

1. **name** — what the list calls it (any label you like).
2. **completion URL** — the full `/chat/completions` URL or the base URL, e.g.
   `https://api.example.com/v1`. The models list is fetched from
   `<endpoint>/models` unless you later set a different models URL.
3. **token** — the secret. On this field `←` / `→` cycles the authorization
   kind: `bearer` (default), `jwt`, `x-api-key`, `none`.

`Enter` on **Done** saves the provider, fetches its models, and drops you into
the model list. Pick one; `Tab` on a model opens its context window presets. The
list also carries action rows: add a model (`a` jumps straight there), edit the
endpoint, rename the provider, change the token, set a separate models URL,
refetch the list, remove the provider. `d` or `Del` deletes the highlighted
model.

In the provider list, `F2` renames a saved provider and `Ctrl+D` (or `Del`)
disconnects it.

Reconnecting a saved endpoint pre-fills its name, URL, auth and models. Re-enter
the token to change it; choosing `none` removes the stored secret.

## Providers without a token

`--provider openai|ollama|anthropic|gemini` plus an environment key (where one is
needed) is enough to start without `/provider connect`:

| Backend | Default base URL | Key variable |
| --- | --- | --- |
| `openai` | `https://api.openai.com/v1` | `OPENAI_API_KEY` |
| `ollama` | `http://localhost:11434` | none |
| `anthropic` | `https://api.anthropic.com/v1` | `ANTHROPIC_API_KEY` |
| `gemini` | `https://generativelanguage.googleapis.com/v1beta` | `GEMINI_API_KEY` or `GOOGLE_API_KEY` |

Anthropic (`/v1/messages`, `x-api-key`) and Gemini
(`:streamGenerateContent`, `x-goog-api-key`) speak their native protocols:
streaming deltas, thinking where `/set effort` applies, and tool calls. Both are
newer than the OpenAI path — file bugs rather than assuming the difference is
your endpoint.

Ollama keeps the tools off, because tools need an OpenAI, Anthropic or Gemini
provider; `/set tools` says so when you try.

## Key storage

- Keys are stored **per endpoint**, keyed by base URL, in
  `~/.yopes/config.json` under `provider_keys`. A second connection to the same
  endpoint never asks for the key again.
- After a token you are offered an encryption password. With one, the secret is
  sealed with Argon2id + XChaCha20-Poly1305 (16-byte salt, 24-byte nonce) before
  it touches disk, and yopes asks for the password when it starts. `Enter`
  stores it unencrypted instead.
- Keys never appear in session files, and `/export` never includes them.
- Configs from older builds in the per-OS application directory are copied into
  `~/.yopes/` once, so an upgrade keeps the connection.

## Switching and forgetting

- `/models [name]` opens the picker over every model of every connected
  endpoint, or switches straight to a named one. The choice is saved with the
  connection.
- `/provider disconnect [name]` forgets a provider's key and model list. With no
  name it disconnects the active endpoint, so the next start asks for a
  connection again.

## Discord and other keys

`/set discord <application id>` also lives in `config.json`, not in the
credential store. `TAVILY_API_KEY` (environment or `tavily_api_key` in the file)
upgrades `web_search` from DuckDuckGo to Tavily.
