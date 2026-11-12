# Troubleshooting

## Provider and keys

- **It asks for my key every time I connect.** Keys are stored per endpoint
  and reused; if it still asks, the entry for that base URL may be missing —
  check `provider_keys` in the configuration file (see
  [Configuration](Configuration)), or reconnect and let it save.
- **I want to start over with a provider.** `/disconnect [name]` forgets the
  stored key and model list.
- **models.dev will not load.** Custom setup stays available offline — choose
  **Custom** under the divider and enter the endpoint by hand.
- **Wrong model after a restart.** `/model` switches persist with the
  connection; if the endpoint has no saved model list, `/model` shows an info
  notice instead of a popup.

## Tools

- **The tool did not run.** Check the tool mode (`on`/`off`/`auto`/`ask`); in
  `on` mode reads run automatically but writes and commands ask. Commands
  marked risky always ask, in every mode.
- **The background tools refuse.** They need bash. On Windows, install Git
  Bash so `where git` finds it.
- **Plan mode denies writes.** That is by design: plans stay plans —
  `write_file`, `edit_file`, `multi_edit`, `run_command`, and
  `bash_background` are denied before they can change anything.

## Sessions and display

- **The history grew long.** `/compact` summarizes older turns in place;
  `/compact now` does it without waiting for the context to fill.
- **Everything looks slow when the terminal is unfocused.** The tick rate is
  throttled while the terminal does not have focus, on purpose.
- **Scrollback stops at 65535 lines.** The render offset is a 16-bit value;
  very long sessions are capped. `/compact` or a new session (`Ctrl+N`)
  avoids it.

## Updates

- **`yopes update` failed.** It verifies the release checksum before replacing
  the binary; check that the download finished. When behind a proxy, download
  the archive from [Releases](https://github.com/Jamicow6/YopesCLI/releases)
  by hand.

## Reporting bugs

Open an issue, or report security problems privately — see
[SECURITY.md](https://github.com/Jamicow6/YopesCLI/blob/main/SECURITY.md).
