# Keys

`F1` (or `/help`) shows this map inside the app, scrollable with `↑↓`, `PgUp` /
`PgDn` and the wheel.

## Composer

| Key | Action |
| --- | --- |
| `Enter` | Send the message, run the selected palette row, or run the pending tool |
| `Alt+Enter` / `Shift+Enter` | Insert a newline |
| `Ctrl+U` | Clear the composer |
| `Ctrl+W` | Delete the previous word |
| `Ctrl+A` / `Ctrl+E` | Move to the start / end of the line |
| `Ctrl+V` | Paste: an image attaches to the next message, text inserts |
| `Ctrl+G` | Grab an image from the clipboard |
| Right-click | Paste an image or text |
| `@path` | Complete a workspace path and attach the file to the message |
| `v` on an empty composer | Toggle unified / side-by-side diffs |
| `Esc` while a selection exists | Clear the selection |

## Modes

| Key | Action |
| --- | --- |
| `Tab` | Cycle mode: `build` → `plan` → `chat` (also completes a palette row) |
| `Shift+Tab` | Cycle permission: `on` → `yolo` → `ask` |
| `/set tools dangerous` | Drops every approval prompt, `computer_use` included — typed on purpose, never in the key cycle |

## Palette and scrolling

| Key | Action |
| --- | --- |
| `/` | Open the command palette |
| `Tab` | Complete the selected palette row; otherwise cycle mode |
| `Shift+Tab` | Move up in an open palette; otherwise cycle permission |
| `↑ ↓` | Move through the palette, scroll the conversation or a diff |
| `PgUp` / `PgDn` | Scroll one page |
| `End` | Jump to the newest message |
| Wheel | Scroll anywhere, the help overlay included |
| `F1` | Toggle help |

## Approval dialogs

| Key | Action |
| --- | --- |
| `Enter` | Run the pending tool |
| `a` | Always allow that tool for this session |
| `v` | Toggle unified / side-by-side diff |
| `Esc` | Deny the tool |

## Sessions and tabs

| Key | Action |
| --- | --- |
| `Ctrl+N` | New session |
| `Ctrl+R` | Rename this session |
| `Alt+H` | Browse saved sessions |
| `Ctrl+T` | New tab |
| `Alt+W` | Close tab |
| `Alt+←` / `Alt+→` | Previous / next tab |
| `Alt+1` … `Alt+9` | Jump to a tab |
| `Ctrl+P` | Fold / unfold the Progress panel |
| `Ctrl+C` | Copies the selection or the composer text; with nothing in the composer it stops the reply, then saves and quits |
| `Ctrl+Q` | Save and quit at once |

## Panels

| Key | Action |
| --- | --- |
| `Esc` | Close the palette, help, a picker or a stats panel |
| `Esc` while streaming | Stop the reply |
| `Esc` while a tool runs | Interrupt the tool, the `/run` command, and this session's subagents |
| Click / run in the sidebar | Open a subagent's response in the viewer |
| `q` / `Esc` in a viewer | Close it |
| `Enter` on a picker row | Choose it |
