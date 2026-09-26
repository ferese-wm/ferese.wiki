# Configuration

Edit `~/.config/ferese/config.toml` (or `$XDG_CONFIG_HOME/ferese/config.toml`),
or open **Control Center → Settings**. Start with the [example](https://github.com/borngraced/ferese/blob/main/packaging/config.toml).
All supported configuration sections are listed below; [desktop widgets](Desktop-Widgets)
covers the complete clock and sticky-note fields separately.

## Saving and validation

Settings saves automatically: text on Enter/focus loss, sliders when released.
Undo restores the previous save; Reload picks up external edits without merging
unfinished drafts. Wallpaper browsing needs `zenity`; a path can also be entered.
Settings keeps `config.toml.settings-backup` before saving.

File edits reload automatically, including atomic editor saves. Invalid changes
keep the last working configuration. Appearance, wallpaper, motion, input,
bindings, rules, layouts, displays, widgets and login items update live.

```sh
feresectl reload-config          # reload with error feedback
ferese --check-config PATH       # validate without applying
ferese-settings --config PATH   # edit a separate preview config
```

Defaults below are built-in defaults, not your personal or packaged overrides.
Dimensions are logical pixels unless noted; numbers must be finite. Optional
values are omitted, not `null`. Colors use `#RRGGBB` or `#RRGGBBAA`.
Live config is limited to 60 KiB.


## Reference

- [Layout and Motion](Layout-and-Motion)
- [Appearance](Appearance)
- [Input and Bindings](Input-and-Bindings)
- [Window Rules](Window-Rules)
- [Displays](Displays)
- [Services and Locking](Services-and-Locking)
- [Desktop widgets](Desktop-Widgets)
