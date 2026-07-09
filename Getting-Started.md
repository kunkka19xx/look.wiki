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

<<<<<<< Updated upstream
- First launch indexes your apps, files, and folders in the background; results appear as indexing completes.
- Permissions, basic usage, and query prefixes: [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md).
- Configuration keys: [Configuration Reference](Configuration-Reference).
- Problems on first launch: [Troubleshooting](Troubleshooting).
=======
Release builds are Developer ID signed and notarized - first launch should open without Gatekeeper bypass.

### Linux

**Arch Linux (AUR):**

```bash
yay -S look-bin
# or
paru -S look-bin
```

Or without an AUR helper:

```bash
git clone https://aur.archlinux.org/look-bin.git
cd look-bin
makepkg -si
```

**Ubuntu/Debian:**

```bash
curl -fsSL https://raw.githubusercontent.com/kunkka19xx/look/main/scripts/linux/install-look.sh | bash
```

Or download the `.deb` manually from [Releases](https://github.com/kunkka19xx/look/releases) and run `sudo dpkg -i Look_*.deb`.

**Any distro (AppImage):**

```bash
chmod +x Look_*.AppImage
./Look_*.AppImage
```

**NixOS (flake):**

```bash
nix run github:kunkka19xx/look?dir=apps/linows
# or install to profile
nix profile install github:kunkka19xx/look?dir=apps/linows
```

For declarative NixOS install with Cachix, see the [README](https://github.com/kunkka19xx/look#linux).

### Windows

```powershell
iex "& { $(irm https://raw.githubusercontent.com/kunkka19xx/look/main/scripts/windows/install-look.ps1) }"
```

SmartScreen may warn on first run - click "More info → Run anyway".

## First launch

After installing, launch with `lookapp` from a terminal, or search "Look" in your app launcher / Start menu. On first launch, Look indexes your apps, files, and folders in the background; results appear as indexing completes.

| Platform        | Toggle hotkey | Notes                                                              |
| --------------- | ------------- | ------------------------------------------------------------------ |
| macOS           | `Cmd+Space`   | Disable Spotlight's shortcut first                                 |
| Windows / Linux | `Alt+Space`   | Autostarts on login (on full DEs like GNOME/KDE)                   |

**Window manager users (i3, sway, Hyprland):** Autostart via `.desktop` files only works on full DEs. Add Look to your WM config manually:

```bash
# i3:       exec --no-startup-id lookapp
# sway:     exec lookapp
# Hyprland: exec-once = lookapp
```

The `Alt+Space` hotkey and window rules (float, no border) are registered automatically at runtime.

> **GNOME desktops:** Log out and log back in after the first install so the GNOME Shell extension (used for window focusing on Wayland) can load.

## Permissions

Look is designed to need as few permissions as possible:

- **No Accessibility permission** required (macOS)
- **No Full Disk Access** required - Look indexes standard user directories. Add extras via `file_scan_extra_roots` in `~/.look.config`.
- **No Screen Recording** required (macOS)
- **Network access** is used only for explicit actions (`t"` translation, `tw"` dictionary lookup, `Cmd/Ctrl+Enter` web search) and the optional web answers feature, which you can turn off with `ai_enabled=false`

## Basic usage

- Open launcher with `Cmd+Space` (macOS) or `Alt+Space` (Windows/Linux)
- Type query and press `Enter` to open selection
- `Cmd/Ctrl+F` reveal selected item in file manager
- `Cmd/Ctrl+C` copy the selected file/folder
- `Cmd/Ctrl+P` toggle pick on selected file/folder (multi-select copy); `Cmd/Ctrl+Shift+P` clears the picked set
- `Cmd/Ctrl+Enter` web search current query
- `Cmd/Ctrl+/` enter command mode (calc, pomo, todo, kill, shell, sys)
- `:cmd` from home jumps straight to a command (e.g. `:calc 2+2`, `:todo`, `:kill chrome`)
- `pomo` is a focus timer with editable session list, three timer styles, optional shuffled music folder, menu-bar mini-timer, and an "ending soon" alert at 10s remaining
- `todo` is a daily task tracker with day grouping, overdue badges, and a Stats page; tasks are shared between the macOS and Windows/Linux apps

## Query prefixes

- `a"term` apps only
- `f"term` files only
- `d"term` folders only
- `r"pattern` regex mode
- `rc"term` recent files/folders browser
- `c"term` clipboard history mode
- `t"text` translate panel
- `tw"text` dictionary lookup panel

Path-like queries (for example `git/project/readme`) are also supported and bias path matches.

## Uninstall

**macOS:**

```bash
brew uninstall --cask look
brew untap kunkka19xx/tap   # optional
```

**Linux:**

```bash
# Arch
yay -R look-bin

# Ubuntu/Debian
sudo dpkg -r lookapp

# NixOS - remove from your flake config and rebuild
```

**Windows:**

```powershell
iex "& { $(irm https://raw.githubusercontent.com/kunkka19xx/look/main/scripts/windows/install-look.ps1) } -Uninstall"
```

**Remove local state** (optional - config, index, and usage history):

```bash
# macOS
rm -f "$HOME/.look.config"
rm -rf "$HOME/Library/Application Support/look"

# Linux
rm -f "$HOME/.look.config"
rm -rf "$HOME/.local/share/look"
```
>>>>>>> Stashed changes
