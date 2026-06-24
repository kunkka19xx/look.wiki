# Getting Started

## Install

### macOS

**Requirements:** macOS 15.0+

```bash
brew tap kunkka19xx/tap
brew install --cask look
```

Other install options (curl installer, pinned version): see the [README install section](https://github.com/kunkka19xx/look#macos).

**Bind Cmd+Space:** If `Cmd+Space` is still opening Spotlight, disable or rebind Spotlight's shortcut: `System Settings` → `Keyboard` → `Keyboard Shortcuts...` → `Spotlight`.

Release builds are Developer ID signed and notarized — first launch should open without Gatekeeper bypass.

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

SmartScreen may warn on first run — click "More info → Run anyway".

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
- **No Full Disk Access** required — Look indexes standard user directories. Add extras via `file_scan_extra_roots` in `~/.look.config`.
- **No Screen Recording** required (macOS)
- **Network access** is used for explicit actions — `t"` translation, `tw"` dictionary lookup, `Cmd/Ctrl+Enter` web search — and, when **AI features** are enabled (macOS, on by default), for live Google search suggestions and the DuckDuckGo/Wikipedia answer card as you type. The on-device Apple Intelligence model runs locally. Disable it with `ai_enabled = false` in `~/.look.config` or in Settings. Local search and indexing never make network calls.

## Basic usage

- Open launcher with `Cmd+Space` (macOS) or `Alt+Space` (Windows/Linux)
- Type query and press `Enter` to open selection
- `Cmd/Ctrl+F` reveal selected item in file manager
- `Cmd/Ctrl+C` copy the selected file/folder
- `Cmd/Ctrl+P` toggle pick on selected file/folder (multi-select copy); `Cmd/Ctrl+Shift+P` clears the picked set
- `Cmd/Ctrl+Enter` web search current query
- `Cmd/Ctrl+/` enter command mode (calc, shell, kill, sys, pomo)
- `:cmd` from home jumps straight to a command (e.g. `:calc 2+2`, `:kill chrome`, `:sys`, `:pomo`)
- `pomo` is a focus timer with editable session list, three timer styles, optional shuffled music folder, menu-bar mini-timer, and an "ending soon" alert at 10s remaining

## Query prefixes

Type a single `"` to browse all prefixes in an interactive menu, then pick one to drop it into the search field.

- `a"term` apps only
- `f"term` files only
- `d"term` folders only
- `rc"term` recent files/folders, newest activity first (`rc"` alone lists all) *(macOS for now)*
- `r"pattern` regex mode
- `c"term` clipboard history mode
- `t"text` translate panel
- `tw"text` dictionary lookup panel

Path-like queries (for example `git/project/readme`) are also supported and bias path matches. See [User Workflow and Shortcuts](User-Workflow-and-Shortcuts#query-prefixes) for the full reference.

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

# NixOS — remove from your flake config and rebuild
```

**Windows:**

```powershell
iex "& { $(irm https://raw.githubusercontent.com/kunkka19xx/look/main/scripts/windows/install-look.ps1) } -Uninstall"
```

**Remove local state** (optional — config, index, and usage history):

```bash
# macOS
rm -f "$HOME/.look.config"
rm -rf "$HOME/Library/Application Support/look"

# Linux
rm -f "$HOME/.look.config"
rm -rf "$HOME/.local/share/look"
```
