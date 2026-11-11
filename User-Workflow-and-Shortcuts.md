# User Workflow and Shortcuts

Canonical, always-current reference: [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md), with the full shortcut tables, command mode, running-apps switcher, multi-pick, AI answers, and settings. Hosted version: https://noah-code.com/docs/look. This page is a quick orientation; the user guide is the source of truth.

## Workflow in three steps

1. Open with `Cmd+Space` (macOS) or `Alt+Space` (Windows/Linux); rebind it in Settings > Shortcuts or with `launcher_hotkey` (see [Configuration Reference](Configuration-Reference)).
2. Type to search apps, files, folders, and settings; navigate with arrows or `Tab` / `Shift+Tab`.
3. Press `Enter` to open.

In the Split layout, the preview pane beside the results shows text and images, lists a folder's children, and draws markdown as headings, lists and code rather than source.

Every modifier chord below is a default. Rebind any of them in Settings > Shortcuts on macOS, Windows and Linux (click the key capsule, press the new chord, Save Config); only what you changed is written, as `shortcut_<group>_<action>` in `~/.look/config` (see [Configuration Reference](Configuration-Reference)). `Enter`, `Tab`, `Escape`, the arrows and the `Y`/`N` confirmations stay fixed.

## Query prefixes

Type a single `"` to browse every prefix in an interactive menu, then pick one to drop it into the search field.

| Prefix | Scope |
|---|---|
| `a"word` | Apps only |
| `f"word` | Files only |
| `d"word` | Folders only |
| `rc"word` | Recent files/folders, newest first (macOS for now) |
| `r"pattern` | Regex search (case-insensitive) |
| `ps"word` | Running processes: `Enter` measures CPU, `Cmd/Ctrl+D` kills, `Cmd/Ctrl+C` copies the PID. Rows show `Port:` for any listening port, and typing a port number finds the process holding it |
| `c"word` | Clipboard history search |
| `ci"word` | Copied images, newest first |
| `t"word` | Web translate (VI/EN/JA by default, set with `translate_languages`) |
| `tw"word` | Dictionary lookup panel |

Path-like queries (for example `git/project/readme`) also work and bias path matches.

## Launch modes

`lookapp <mode> [term]` opens Look already in a mode, so a key bound in your desktop or WM becomes "open my clipboard history" rather than just "open Look":

```bash
lookapp clipboard      # opens with c" in the field
lookapp calc 2+2       # opens /calc with 2+2 typed
lookapp files report   # files-only search for "report"
```

Names are case-insensitive and most carry aliases (`clip`, `cb`, `ci`, `ps`, `tr`). `lookapp --list-modes` prints the full table as your build sees it. Also `--toggle` (what you bind when `launcher_hotkey=none`), `--mode`/`--query`, and `reload-config`, which re-reads the config in the running Look without opening a window. Full table in [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#launch-modes-command-line).

## Common actions

- `Enter` open, `Cmd/Ctrl+F` reveal in file manager, `Cmd/Ctrl+Enter` web search
- `Cmd/Ctrl+E` edit the selected file or folder, `Cmd/Ctrl+T` open a terminal there; both act through the tools you named in `~/.look/config` (see [Configuration Reference](Configuration-Reference#preferred-tools))
- `Cmd/Ctrl+K` action menu for the selected row: every verb it accepts, each with its chord and the declared tool's name
- `Cmd/Ctrl+C` copy, `Cmd/Ctrl+P` multi-pick toggle, `Cmd/Ctrl+Shift+P` clear picks. Picks show as pills above the results, each with its own remove button, then **Open all** (`Shift+Enter`) and **Clear**
- `Cmd/Ctrl+I` on a file or folder pastes it, or every pick, straight into the app you came from: a file manager or chat app gets the items, a text field gets the paths
- In `c"` and `ci"`: `Enter` puts the clip back on the clipboard, `Cmd/Ctrl+I` pastes it straight into the app you came from, `Cmd/Ctrl+D` drops it from history
- `Cmd+D` move to Trash; on the Trash folder, empty it (macOS for now)
- `Cmd/Ctrl+/` command mode (`calc`, `shell`, `kill`, `sys`, `pomo`), or `:cmd` from the home screen
- Running-apps switcher: modifier + the badge digit on each icon (`Cmd+1`..`Cmd+9` on macOS, `Alt+1`..`Alt+9` on Linux and Windows)
- `Cmd/Ctrl+Shift+C` flips between the Split and Compact window layouts for the rest of the session, without touching the saved `layout` value
- Super actions: on the empty home screen, modifier + a tile's highlighted letter (`Cmd` on macOS, `Alt` on Linux and Windows). A letter belongs to its tile, so one you have taken off the strip does nothing

Rows of your own, declared in `~/.look/sources/*.toml`, are indexed and ranked next to apps and files, and can carry their own verbs, previews and drill-downs. `Enter` on a block that lists goes into it and filters as you type; a block using `{arg}` takes what you type after its name (`newnote Meeting with Bob`); a block declaring `applies` puts one of your verbs on the `Cmd/Ctrl+K` menu of rows it did not produce. See [docs/user-sources.md](https://github.com/kunkka19xx/look/blob/main/docs/user-sources.md).

Apps can put rows in Look too, through a connector manifest in `~/.look/connectors/`: the app keeps pushing rows, so they change without a reload (see [docs/integrating.md](https://github.com/kunkka19xx/look/blob/main/docs/integrating.md)).

`Settings > Extend` lists every declaration from both directories, says under each block what cannot work on this machine (a missing folder, an uninstalled command) and a connector's recent errors, and turns a declaration off or moves one of your own files to the Trash. Below that it browses the [lookbook](https://github.com/kunkka19xx/lookbook) catalog: each card links its README, and Install shows the declaration and asks for the values it needs (a folder, an app name) before writing it into `~/.look/sources/`.

The Super Actions strip is a drawing in `~/.look/super-actions.toml` - which tiles, where, how big, plus tiles of your own: see [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#super-actions). A tile can also host a switch a connector supplies (`control = "<block>#<control>"`). The sources and connectors directories and this file all reload on `Cmd+Shift+;` (macOS) / `Ctrl+Shift+;` (Linux, Windows), the same chord that reloads the config.

Full shortcut tables, command-mode details, the pomodoro timer, multi-pick, the running-apps badge-key layout, AI answers, and the settings panel are all documented in [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md).
