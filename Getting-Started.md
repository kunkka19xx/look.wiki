# Getting Started

## Requirements

- macOS 15.0+

## Install

```bash
brew tap kunkka19xx/tap
brew install --cask look
```

Other install options (curl installer, pinned version): see the [README install section](https://github.com/kunkka19xx/look/blob/main/README.md#installation-details).

## Bind Cmd+Space

If `Cmd+Space` is still opening Spotlight, disable or rebind Spotlight's shortcut:

- `System Settings` -> `Keyboard` -> `Keyboard Shortcuts...` -> `Spotlight`

## First launch

Release builds are Developer ID signed and notarized — first launch should open without Gatekeeper bypass. On first launch, Look will index your apps, files, and folders in the background; results appear as indexing completes.

## Permissions

Look is designed to need as few macOS permissions as possible:

- **No Accessibility permission** required
- **No Full Disk Access** required — Look indexes standard user directories (`~`, `/Applications`, `~/Documents`, `~/Downloads`). Add extras via `file_scan_extra_roots` in `~/.look.config`.
- **No Screen Recording** required
- **Network access** is used only for explicit actions: `t"` translation, `tw"` dictionary lookup, and `Cmd+Enter` web search

If macOS prompts for a permission during an action you did not trigger, that is a bug — please file an issue.

## Basic usage

- open launcher with `Cmd+Space`
- type query and press `Enter` to open selection
- `Cmd+F` reveal selected item in Finder
- `Cmd+C` copy the selected file/folder
- `Cmd+P` toggle pick on selected file/folder (multi-select copy); `Cmd+Shift+P` clears the picked set
- `Cmd+Enter` web search current query
- `Cmd+/` enter command mode (calc, shell, kill, sys, pomo)
- `:cmd` from home jumps straight to a command (e.g. `:calc 2+2`, `:kill chrome`, `:sys`, `:pomo`)
- `pomo` is a focus timer with editable session list, three timer styles, optional shuffled music folder, menu-bar mini-timer, and an "ending soon" alert at 10s remaining

## Query prefixes

- `a"term` apps only
- `f"term` files only
- `d"term` folders only
- `r"pattern` regex mode
- `c"term` clipboard history mode
- `t"text` translate panel
- `tw"text` dictionary lookup panel

Path-like queries (for example `git/project/readme`) are also supported and bias path matches.

## Uninstall

Homebrew:

```bash
brew uninstall --cask look
brew untap kunkka19xx/tap   # optional
```

Remove local state (optional — config, index, and usage history):

```bash
rm -f "$HOME/.look.config"
rm -rf "$HOME/Library/Application Support/look"
```
