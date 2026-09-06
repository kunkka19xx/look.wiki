# User Workflow and Shortcuts

Canonical, always-current reference: [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md), with the full shortcut tables, command mode, running-apps switcher, multi-pick, AI answers, and settings. Hosted version: https://noah-code.com/docs/look. This page is a quick orientation; the user guide is the source of truth.

## Workflow in three steps

1. Open with `Cmd+Space` (macOS) or `Alt+Space` (Windows/Linux).
2. Type to search apps, files, folders, and settings; navigate with arrows or `Tab` / `Shift+Tab`.
3. Press `Enter` to open.

## Query prefixes

Type a single `"` to browse every prefix in an interactive menu, then pick one to drop it into the search field.

| Prefix | Scope |
|---|---|
| `a"word` | Apps only |
| `f"word` | Files only |
| `d"word` | Folders only |
| `rc"word` | Recent files/folders, newest first (macOS for now) |
| `r"pattern` | Regex search (case-insensitive) |
| `c"word` | Clipboard history search |
| `t"word` | Web translate (VI/EN/JA) |
| `tw"word` | Dictionary lookup panel |

Path-like queries (for example `git/project/readme`) also work and bias path matches.

## Common actions

- `Enter` open, `Cmd/Ctrl+F` reveal in file manager, `Cmd/Ctrl+Enter` web search
- `Cmd/Ctrl+E` edit the selected file or folder, `Cmd/Ctrl+T` open a terminal there; both act through the tools you named in `~/.look/config` (see [Configuration Reference](Configuration-Reference#preferred-tools))
- `Cmd/Ctrl+K` action menu for the selected row: every verb it accepts, each with its chord and the declared tool's name
- `Cmd/Ctrl+C` copy, `Cmd/Ctrl+P` multi-pick toggle, `Cmd/Ctrl+Shift+P` clear picks
- `Cmd+D` move to Trash; on the Trash folder, empty it (macOS for now)
- `Cmd/Ctrl+/` command mode (`calc`, `shell`, `kill`, `sys`, `pomo`), or `:cmd` from the home screen
- Running-apps switcher: modifier + the badge digit on each icon (`Cmd+1`..`Cmd+9` on macOS, `Alt+1`..`Alt+9` on Linux and Windows)
- Super actions: on the empty home screen, modifier + a tile's highlighted letter (`Cmd` on macOS, `Alt` on Linux and Windows). A letter belongs to its tile, so one you have taken off the strip does nothing

Rows of your own, declared in `~/.look/sources/*.toml`, are indexed and ranked next to apps and files, and can carry their own verbs and drill-downs; a block declaring `applies` puts one of your verbs on the `Cmd/Ctrl+K` menu of rows it did not produce: see [docs/user-sources.md](https://github.com/kunkka19xx/look/blob/main/docs/user-sources.md).

The Super Actions strip is a drawing in `~/.look/super-actions.toml` - which tiles, where, how big, plus tiles of your own: see [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#super-actions). Both files reload on `Cmd+Shift+;` (macOS) / `Ctrl+Shift+;` (Linux, Windows), the same chord that reloads the config.

Full shortcut tables, command-mode details, the pomodoro timer, multi-pick, the running-apps badge-key layout, AI answers, and the settings panel are all documented in [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md).
