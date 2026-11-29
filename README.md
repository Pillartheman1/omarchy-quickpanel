# Quickpanel

[![Built for Omarchy: Plugin](https://raw.githubusercontent.com/tcballard/omarchy-badges/75975e5b5bf75e7ede3764bcd2950046f7abfe2c/badges/v1/omarchy-plugin.svg)](https://github.com/tcballard/omarchy-badges)

Hot-edge quick panel for [Omarchy](https://omarchy.org). Dwell on the right, left, or bottom edge of the screen, or press **Super+Shift+Z**, and a panel slides out with quick controls, pinned apps, and widgets.

![Quickpanel open on Omarchy](docs/screenshot.png)

Version **1.0.0**. Plugin ID: `daniel.quickpanel`. [MIT](LICENSE) licensed.

Unofficial. Not affiliated with Omarchy. Plugins run unsandboxed inside `omarchy-shell`; only add this repo if you trust it.

## Install

Quickpanel is not in the Omarchy plugin marketplace yet. The [submission](https://github.com/omacom/omarchy-plugin-marketplace/issues/15883) is approved and verified, and it should appear in the catalog once it is listed. Until then, install it from this repository:

```bash
omarchy plugin add https://github.com/Pillartheman1/omarchy-quickpanel.git --enable
```

`omarchy plugin add` does not install keybinds. Add one in `~/.config/hypr/bindings.lua`:

```lua
o.bind("SUPER + SHIFT + Z", "Quickpanel", "omarchy-shell daniel.quickpanel toggle")
```

Then run `hyprctl reload` and check `hyprctl configerrors`. After plugin updates, run `omarchy restart shell` so the overlay is not left on stale QML.

For local development, from a clone:

```bash
ln -sfn "$(pwd)" ~/.config/omarchy/plugins/daniel.quickpanel
omarchy plugin validate ~/.config/omarchy/plugins/daniel.quickpanel
omarchy plugin enable daniel.quickpanel
omarchy restart shell
```

This is a `keepLoaded` overlay (not a bar widget). The hot edge stays mapped. Pinned apps are resolved with DesktopEntries and launched with `uwsm-app -- gtk-launch`.

## Use

- Move the pointer to the panel's edge and hold briefly (~200ms). The panel slides in. Right is the default. **Edit → Placement** switches to left or bottom. Right and bottom use the rightmost monitor, left uses the leftmost. Side edges start below the top bar.
- Leave the panel, or press Escape, to tuck it away again.
- **Super+Shift+Z** opens or closes it, once the keybind above is installed.
- The **Controls** strip toggles Wi-Fi, Bluetooth, Sound (mute), Mic (mute), Night light, and Focus (Do Not Disturb).
- Left-click a pinned app to launch it. Right-click one to unpin it.
- Use **Add apps**, search, and click a result to pin it. Clicking a pinned result (marked ●) unpins it. The picker stays open until you press **Done**.

Pinned apps sit in a **2-row** band. On side edges, a scrollable one-column widget grid fills the rest of the panel. On the bottom edge the layout is one strip: controls, then apps, then widgets in a horizontal row.

## Customize

Press **Edit** (top of the panel on side edges, under the apps on the bottom strip).

- Drag apps or widgets to rearrange them. Dragging only works in Edit mode; there is no long-press. A drag starts once you move the pointer a few pixels.
- **✕** on an app or widget removes it.
- **Placement** (Left / Right / Bottom) picks the edge.
- **Done** saves. **Undo** goes back to how things were when you pressed Edit. Escape or closing the panel cancels the edit and reverts it.

Rearranging widgets in Edit mode:

- **Side edges:** drop a widget on an empty slot to place it there, or on another widget to swap the two.
- **Bottom strip:** widgets are a packed list. Drop a card on another card's position to move it there (the rest shift over), or on the empty slot at the end to move it last.

Pins, widget layout, and the chosen edge are stored in `~/.config/omarchy/extensions/daniel.quickpanel.json`. Nothing is written until you change something, and nothing is saved during Edit mode until you press **Done**.

```json
{
  "edge": "right",
  "pins": ["foot"],
  "widgets": [
    { "id": "Weather", "span": 1, "slot": 0 },
    { "id": "AnalogueClock", "span": 2, "slot": 1 },
    { "id": "SystemGauges", "span": 1, "slot": 3 },
    { "id": "SpcxStock", "span": 2, "slot": 4 }
  ]
}
```

### Widgets

A new install shows **Weather** and **AnalogueClock** by default (in memory only, until you change something). Also shipped, but off by default, are **SystemGauges** (CPU and RAM) and **SpcxStock** (the SPCX quote). There is no in-panel button to add widgets. To add one of the shipped extras, or to restore a widget you removed, add its `id` to the `widgets` list in the config file. The ids are `Weather`, `AnalogueClock`, `SystemGauges`, and `SpcxStock`.

To build a new widget, use the agent skill that ships with the plugin:

```
/quickpanel
```

The skill lives at `.grok/skills/quickpanel/SKILL.md` (also present after `omarchy plugin add` under `~/.config/omarchy/plugins/daniel.quickpanel/.grok/skills/quickpanel/`). Agents do not load it globally just because the overlay is enabled. For install options (Grok project session, user symlink, other agents), see **[AGENTS.md](AGENTS.md)**.

## Config, network, and dependencies

The plugin writes one file: `~/.config/omarchy/extensions/daniel.quickpanel.json`. If that file exists but is not valid JSON (for example, a mid-edit by hand), the panel keeps what it has, logs a warning, and does not save until the file parses again, so your pins are never overwritten.

It reads, but never writes, Omarchy's weather location (`~/.local/state/omarchy/settings/weather.json`), `/proc/stat` and `/proc/meminfo` (System gauges), and the cursor position from Hyprland's local socket (edge dwell).

Network use, only while the panel is open:

- **Weather** (on by default): `api.open-meteo.com` with your Omarchy weather location's coordinates. With no location set, `geo.omarchy.org` is asked for an IP-based location, the same way Omarchy's own weather does it. At most once a minute, refreshed every 15 minutes.
- **SPCX** (off by default; add it in the config): `quote.cnbc.com` (quote, every 60s) and `api.nasdaq.com` (chart, every 5 min). No account or API key.

No telemetry and no API keys.

Commands it runs, all shipped with Omarchy: `curl` (widgets above), `uwsm-app` + `gtk-launch` (launch pinned apps), `omarchy-bluetooth-power`, `omarchy-toggle-nightlight`, and `omarchy-shell notifications` (Controls strip toggles and status).

## Requirements

Omarchy with `omarchy-shell` (Hyprland). This is an overlay plugin, not a standalone app.

## Develop

```bash
scripts/check.sh   # node tests + QML syntax check (qmllint if installed)
```

Tests need Node.js 20+ and cover the config parser, widget move/place/pack logic, the widget data parsers, and repo guards (single root manifest, no symlinks, only the plugin's own config is written, argv-only commands, plain-text rendering).

## Troubleshooting

- **Super+Shift+Z does nothing.** The keybind is not installed automatically. Add the `bindings.lua` line in [Install](#install), then run `hyprctl reload` and check `hyprctl configerrors`.
- **The panel looks wrong or outdated after an update.** Run `omarchy restart shell`. If it still looks stale, clear `~/.cache/quickshell/qmlcache` and restart the shell again.
- **You cannot find it in the Omarchy plugin marketplace.** It is not listed yet. Use the `omarchy plugin add` command above until the [marketplace issue](https://github.com/omacom/omarchy-plugin-marketplace/issues/15883) is closed as listed.

## Remove

```bash
omarchy plugin remove daniel.quickpanel
```

Remove the Super+Shift+Z bind from `bindings.lua` if you added it. Your pins and layout stay in `~/.config/omarchy/extensions/daniel.quickpanel.json`; delete that file if you do not want them kept.

## License

[MIT](LICENSE). Copyright (c) 2026 Daniel Klabunde.
