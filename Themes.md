# Themes

`/set theme <name>` picks one of thirteen palettes, `auto`, or `rgb`. The choice is
saved in `~/.yopes/config.json` and applies everywhere, tabs and panels included.

| Names |
| --- |
| `dark` (default), `auto`, `rgb`, `midnight`, `nord`, `gruvbox`, `dracula`, `tokyo`, `rose`, `catppuccin`, `one-dark`, `solarized`, `everforest`, `kanagawa`, `light` |

Each palette defines `muted`, `dim`, `accent`, `accent2`, `error`, `added`,
`removed`, `warning`, `text` and `code`, so diffs, badges and the composer all
follow the theme. `dark` keeps `text` as the terminal default.


## `rgb`

`/set theme rgb` is the rainbow: every UI role takes its own point on the hue
wheel and the wheel turns one step per frame, so the accents, rules, diffs,
badges and the composer all glow and cycle instead of holding a color. Text and
`dim` keep a low saturation, so a rainbow screen is still a readable one, and a
color you painted in `/settings` → Customize still wins over the role it was set
on. The walk needs frames, so it keeps the idle ticker running; at animation
level `still` the palette holds the hue it is on. Any other theme name leaves
the mode.

## `auto`

`/set theme auto` moves the background with the clock: nine local-hour keyframes
(midnight, pre-dawn, dawn, morning, noon, afternoon, sunset, evening) blend into
one palette, the backdrop gets a soft vertical wash and a sparse dot grid, and
stars fade in at night. It repaints on the minute even while the session is idle.

## Weather in `auto`

`/set weather <city>` is opt-in and only does anything while the theme is
`auto`. The city's coordinates are looked up once and its forecast is checked
every 15 minutes through Open-Meteo; nothing but the coordinates is sent.

| Forecast | Sky |
| --- | --- |
| Clear | A sun that rises and sets |
| Cloud, fog | Grayed daylight, sun behind the overcast |
| Rain, snow | Falling particles |
| Storm | A darker sky |

`/set weather off` stops the polling. With no saved place, the sky stays clear
and no request is made.

## Discord presence

On by default through one shared Discord application, so the card appears when
you start yopes with Discord open. The first line shows the workspace and the
mode, the second the mode and model, with the pixel-Y icon as the large image.

- `/set discord off` stops it: no socket opens and nothing is sent.
- `/set discord on` brings back the shared application.
- `/set discord <application id>` uses your own app — upload
  [`assets/icon-512.png`](https://github.com/Jamicaw56/YopesCLI/blob/main/assets/icon-512.png)
  as the art asset named `yopes_logo` first, or Discord refuses the whole card.

`/settings` toggles the same switch with the arrow keys.

## Frame style

`/set border rounded|square|double|thick` changes the frame every panel is drawn
with — the prompt band, the modals, the pickers, the pickers' lists — so the
window shapes match the rest of your setup. `rounded` is the default.

## Animation level

The decoration governor drops animation on its own when frames get expensive: a
slow terminal keeps the wash and loses the moving parts, and the level comes back
once frames are cheap again. `/set motion` pins it instead:

| Value | What moves |
| --- | --- |
| `auto` | The governor decides (default) |
| `full` | Everything animates |
| `calm` | The wash stays, the moving parts hold still |
| `still` | A flat backdrop and no per-frame color work |
