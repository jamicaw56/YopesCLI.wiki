# Commands

Type `/` to open the command palette below the conversation; keep typing to
filter, `Up`/`Down` to choose, `Tab` to complete, `Enter` to run. All commands:

| Command | What it does |
| --- | --- |
| `/help` | Show keyboard help |
| `/new` | Start a fresh session; the earlier one stays saved |
| `/sessions` | Switch between saved sessions: type to filter, `↑↓` to move, `Enter` to load |
| `/connect` | Browse models.dev providers or configure a custom OpenAI-compatible endpoint |
| `/model <name>` | Switch model for subsequent messages; the choice is saved with the connection |
| `/model` | A popup over the endpoint's saved models: type to filter, `↑↓` to move, `Enter` to switch |
| `/tools on\|off\|auto\|ask` | **Deprecated** — change how tool calls are approved (see [Tools](Tools)) |
| `/tools` | Show the current tool mode |
| `/system <text>` | Set a custom system prompt, appended to the built-in one |
| `/system` | Show the current custom system prompt; `/system off` removes it |
| `/compact` | Summarize older turns in place when the history grows long |
| `/compact on\|off` | Turn automatic compaction on or off; `/compact now` compacts without waiting |
| `/effort` | Show the current reasoning effort, or the backend default |
| `/effort off\|none\|low\|medium\|high\|xhigh` | Set the reasoning effort sent with each request; saved with the connection |
| `/skills` | List installed skills, with where each one came from |
| `/version` | Show the version the app is running |
| `/disconnect [name]` | Forget a provider's stored key and model list; resets the active connection when it matches |
| `/quit` | Save and quit |

## Notes

- Read-only commands (`/help`, `/model`, `/tools`, `/system`, `/effort`,
  `/skills`, `/version`, `/quit`) work while a response is streaming.
- After the first reply of a new session, the model gives it a short title for
  easy recall in `/sessions`.
- `/tools` is deprecated: tool modes are managed on the Tools page of the help
  overlay and the setting still works, but it is no longer advertised in the
  palette.
