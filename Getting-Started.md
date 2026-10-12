# Ferese handbook

Ferese combines a window manager and desktop shell with one configuration.
This handbook covers installation, settings and desktop controls.

[Browse screenshots](https://github.com/ferese-wm/ferese/wiki/Screenshots) to see the themes, layouts and desktop controls in
use.

## Get started

1. [Install Ferese](https://github.com/ferese-wm/ferese/wiki/Installation), or try a [nested preview](https://github.com/ferese-wm/ferese/wiki/Installation#preview-and-logs).
2. Choose Light, Dark, or Auto in **Control Center**. Open **Settings** for theme files and presets.
3. Use the [configuration reference](https://github.com/ferese-wm/ferese/wiki/Configuration) for shortcuts, gestures, window rules, and displays.

## Default shortcuts

Use `Super`, usually the Windows key, for the shortcuts below, and make them your own in
**Settings → Keyboard & mouse → Shortcuts**.

| Control | Action |
| --- | --- |
| Super + Enter | Open a terminal |
| Super + H / J / K / L | Focus left / down / up / right |
| Super + F | Maximize the window |
| Super + Shift + F | Toggle fullscreen |
| Super + Tab | Open overview |
| Super + M | Switch scrolling / tree layout |
| Print Screen | Capture the active monitor and open Satty |
| Super + Shift + S | Select a screenshot area |
| Super + Shift + E | Ask to log out |
| Super + left-button drag | Move a floating window |
| Super + right-button drag | Resize a floating window |
| Three-finger swipe up / down | Next / previous workspace |
| Three-finger swipe left / right | Focus the window to the right / left |
| Login shortcut guide | Appears at login; disable in Settings → Keyboard & mouse → Shortcuts |

The [shortcuts and mouse actions guide](https://github.com/ferese-wm/ferese/wiki/Shortcuts-and-Gestures) covers the rest, including how to
group windows, resize them and move between workspaces.

## Desktop guides

- [Panel configuration](https://github.com/ferese-wm/ferese/wiki/Panel-Configuration): choose a style, arrange controls, and configure Morph.
- [Lock screen](https://github.com/ferese-wm/ferese/wiki/Lock-Screen): appearance, automatic locking, and display sleep.
- [Screen sharing and recording](https://github.com/ferese-wm/ferese/wiki/Screen-Sharing-and-Recording): share an app or display, or save a video.
- [Desktop portals](https://github.com/ferese-wm/ferese/wiki/Desktop-Portals): integration with applications.
- [Animation model](https://github.com/ferese-wm/ferese/wiki/Animation-Model): spring motion, geometry ownership, and resize presentation.

Configure the desktop in Settings or edit `~/.config/ferese/config.kdl` directly;
changes apply live, and an invalid edit leaves the last working configuration in
place.

## Troubleshooting

If you need to end a session, `feresectl request-logout` asks for confirmation and
`feresectl exit` exits immediately, so save your work first. The [logs and recovery
guide](https://github.com/ferese-wm/ferese/wiki/Installation#logout-and-recovery) helps when something stops responding.

To [report a problem](https://github.com/ferese-wm/ferese/issues), include the steps to
reproduce it, relevant logs and whether you were using a nested preview or a direct
session. See [Development](https://github.com/ferese-wm/ferese/wiki/Development) to contribute.

---

This page is published from [site/content/index.md](https://github.com/ferese-wm/ferese/blob/16ae93711cac99861bac28b519daa56738067f08/site/content/index.md). Submit documentation changes to the main repository.
