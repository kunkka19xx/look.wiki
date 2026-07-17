# Getting Started

Install and setup commands change with each release, so the README and the docs site are the source of truth. This page is a quick orientation; follow the canonical sources for exact commands.

- Install (macOS / Linux / Windows, with update and uninstall): [README install section](https://github.com/kunkka19xx/look#install)
- Full user guide (usage, permissions, prefixes, uninstall): [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md)
- Hosted docs: https://noah-code.com/docs/look

## Toggle hotkey

| Platform        | Toggle hotkey | Notes                                        |
| --------------- | ------------- | -------------------------------------------- |
| macOS           | `Cmd+Space`   | Disable Spotlight's shortcut first           |
| Windows / Linux | `Alt+Space`   | Autostarts on login on full DEs (GNOME, KDE) |

On standalone window managers (i3, sway, Hyprland), autostart is manual: add `lookapp` to your WM config (`exec` / `exec-once`). The hotkey and window rules register automatically at runtime. See the [README Linux notes](https://github.com/kunkka19xx/look#linux).

## After install

- First launch indexes your apps, files, and folders in the background; results appear as indexing completes.
- Permissions, basic usage, and query prefixes: [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md).
- Configuration keys: [Configuration Reference](Configuration-Reference).
- Problems on first launch: [Troubleshooting](Troubleshooting).
