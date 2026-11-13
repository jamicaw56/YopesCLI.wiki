# Connect

Run `/connect` to pick a provider and model.

## Fasfas AI (preferred)

**Fasfas AI** sits above everything under a `preferred` divider — a temporary
promotion that may be removed in a future release. Choosing it shows the notice
to get a key: join the [Discord](https://discord.gg/vvndVbBZRe), then press
`Enter`, paste your Fasfas key, and yopes fetches the available models from
`https://ai.coffeevps.com/v1/models` with OpenAI-compatible bearer auth.

## Custom endpoints

**Custom** sits below it, separated by a divider. Choose it to connect any
OpenAI-compatible endpoint:

1. Enter the completion endpoint — a base URL or the full `/chat/completions`
   URL, for example `https://api.example.com/v1`.
2. Choose the authorization type: `Bearer token`, `x-api-key`, or `No auth`.
3. Enter the token when the authorization type requires one.
4. Enter a model ID and an optional display name. On the model list press `a`
   to add another model, then choose the model to use and save.

Custom setup remains available when models.dev cannot be reached.

## models.dev providers

Pick a provider, then a model. Keep typing to search; use `Up` / `Down` and
`Enter` to choose. When prompted for an API key, press `Enter` to use the
provider's environment variable (for example `OPENROUTER_API_KEY`) or skip the
key. Provider logos from models.dev are rasterised, cached on disk, and drawn
above the connect list.

## Anthropic and Google Gemini (New / Not Field-Tested)

Native protocol support is now included for Anthropic and Google Gemini via models.dev
catalog discovery or CLI configuration:

> **Notice**: Anthropic and Gemini endpoints are newly supported and currently **not fully field-tested**.

- **Anthropic**: Uses `/v1/messages` format with `x-api-key` auth. Supports streaming deltas,
  thinking/reasoning (`/effort`), and tool calling. Defaults to `https://api.anthropic.com/v1`.
  Environment key: `ANTHROPIC_API_KEY`.
- **Google Gemini**: Uses native `:streamGenerateContent` format with `x-goog-api-key` auth.
  Supports streaming deltas, thoughts, and function calling. Defaults to
  `https://generativelanguage.googleapis.com/v1beta`. Environment key: `GEMINI_API_KEY` or `GOOGLE_API_KEY`.

## Key storage

- API keys are stored **per endpoint** and reused across connections, so
  connecting a second time never asks for the key again. This covers models.dev
  providers, custom endpoints, and Fasfas.
- After entering a key or token you can set an encryption password: the secret
  is sealed with Argon2id + XChaCha20-Poly1305 before it is written to disk.
  Press `Enter` to store it without encryption. Encrypted secrets prompt for
  the password when yopes starts.
- Reconnecting a custom endpoint pre-fills its endpoint, authorization, and
  models. Re-enter the token to update it; choosing `No auth` removes the
  saved secret.
- Keys are never written to the session file. Secrets live in the platform
  configuration directory (`%APPDATA%\Yopes\Yopes\config\config.json` on
  Windows), sealed in the credential store.
- A "Change API key" row in the catalog model list re-enters a stored key.

## Disconnecting

`/disconnect [name]` forgets a provider's stored key and model list. When it
matches the active connection, the active connection is reset too.
