# User Workflow and Shortcuts

Canonical, always-current reference: [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md), with the full shortcut tables, command mode, running-apps switcher, multi-pick, AI answers, and settings. Hosted version: https://noah-code.com/docs/look. This page is a quick orientation; the user guide is the source of truth.

## Workflow in three steps

1. Open with `Cmd+Space` (macOS) or `Alt+Space` (Windows/Linux).
2. Type to search apps, files, folders, and settings; navigate with arrows or `Tab` / `Shift+Tab`.
3. Press `Enter` to open.

<<<<<<< Updated upstream
## Query prefixes
=======
- **Find and open anything** - apps, files, folders indexed locally. Type, `Enter`, done.
- **Calc inline** - type `2^10`, `4!`, `200*15%`, `sqrt(2)`, `2*pi`, `10%3`. Constants `pi`/`e`, functions `sqrt`/`abs`/`round`/`floor`/`ceil`.
- **Kill a process by port** - `Cmd+/` then `kill :3000` (or `port 3000`). Confirms before killing.
- **Track daily tasks** - `:todo` groups tasks by day with overdue badges, a done-today stat, and a Stats page (streak, 30-day trend, year heatmap). Tasks share the local `look.db` across macOS and Windows/Linux.
- **Browse recent files/folders** - `rc"` lists what you recently opened and what recently landed on disk, newest first; `rc"word` filters.
- **Ask a question** *(optional web answers)* - a question or an entity that isn't indexed locally shows an inline answer card (DuckDuckGo/Wikipedia, currency like `100 usd to eur`, weather, crypto). Prefix queries never hit the network; turn off with `ai_enabled=false`.
- **Search clipboard history** - `c"meeting` finds the snippet you copied an hour ago.
- **Translate or look up a word** - `t"hello` for quick translation (EN/VI/JA), `tw"word` for a definition panel.
- **Regex, path, and kind-scoped search** - `r"^Visual.*`, `git/project/readme`, `a"safari`, `f"note`, `d"documents`.
- **Delete without leaving the launcher** - `Cmd/Ctrl+D` moves the selected (or picked) files/folders to trash; on the Trash quick-folder it offers to empty the trash.
- **Switch running apps from the launcher** - running-app icons in the right half of the search bar; the modifier + the badge digit on each icon jumps to that app (`Cmd+1`..`Cmd+9` on macOS, `Alt+1`..`Alt+9` on Linux and Windows). Toggle on/off in Settings → Appearance → Running Apps.
>>>>>>> Stashed changes

Type a single `"` to browse every prefix in an interactive menu, then pick one to drop it into the search field.

| Prefix | Scope |
|---|---|
<<<<<<< Updated upstream
| `a"word` | Apps only |
| `f"word` | Files only |
| `d"word` | Folders only |
| `rc"word` | Recent files/folders, newest first (macOS for now) |
| `r"pattern` | Regex search (case-insensitive) |
| `c"word` | Clipboard history search |
| `t"word` | Web translate (VI/EN/JA) |
| `tw"word` | Dictionary lookup panel |
=======
| `Cmd+Space` | Toggle launcher |
| `Enter` | Open / run |
| `Cmd+Enter` | Web search |
| `Cmd+F` | Reveal in Finder |
| `Cmd+C` | Copy selected file/folder |
| `Cmd+P` | Toggle pick on selected file/folder (multi-select copy) |
| `Cmd+Shift+P` | Clear all picked items |
| `Shift+Enter` | Open all picked items at once |
| `Cmd+D` | Move selected (or picked) files/folders to trash; empties trash on the Trash quick-folder |
| `Delete` | Remove the selected clipboard entry (in `c"` mode) |
| `Cmd+/` | Command mode (`calc`, `pomo`, `todo`, `kill`, `shell`, `sys`) |
| `:cmd` (e.g. `:calc 2+2`, `:todo`, `:kill chrome`) | Jump to a command directly from the home screen |
| `Cmd+1` … `Cmd+6` | In command mode: switch directly to `calc` / `pomo` / `todo` / `kill` / `shell` / `sys` |
| `Cmd+1` … `Cmd+9` (macOS) / `Alt+1` … `Alt+9` (Linux, Windows) | On the home screen: activate the running-app icon whose badge shows that digit. See [Running apps switcher](#running-apps-switcher) |
| `Cmd+Shift+,` | Open/close settings |
| `Cmd+Shift+;` | Reload config |
| `Escape` | Back / hide (context-aware) |
| `Shift+Escape` | Hide launcher |
>>>>>>> Stashed changes

Path-like queries (for example `git/project/readme`) also work and bias path matches.

<<<<<<< Updated upstream
## Common actions
=======
- `Tab` / `Shift+Tab`: next/previous result or command
- `Up` / `Down`: selection movement (and `kill` process navigation)
- `Cmd+1` .. `Cmd+6`: jump directly to a command (calc, pomo, todo, kill, shell, sys)
- `Cmd+-`, `Cmd+=`, `Cmd+0`: temporary UI zoom out/in/reset
>>>>>>> Stashed changes

- `Enter` open, `Cmd/Ctrl+F` reveal in file manager, `Cmd/Ctrl+Enter` web search
- `Cmd/Ctrl+C` copy, `Cmd/Ctrl+P` multi-pick toggle, `Cmd/Ctrl+Shift+P` clear picks
- `Cmd+D` move to Trash; on the Trash folder, empty it (macOS for now)
- `Cmd/Ctrl+/` command mode (`calc`, `shell`, `kill`, `sys`, `pomo`), or `:cmd` from the home screen
- Running-apps switcher: modifier + the badge digit on each icon (`Cmd+1`..`Cmd+9` on macOS, `Alt+1`..`Alt+9` on Linux and Windows)

<<<<<<< Updated upstream
Full shortcut tables, command-mode details, the pomodoro timer, multi-pick, the running-apps badge-key layout, AI answers, and the settings panel are all documented in [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md).
=======
Two ways in:

- `Cmd+/` opens command mode at the last command panel you visited (defaults to `calc`); use `Tab` or `Cmd+1` .. `Cmd+6` to switch.
- From the home screen, type `:` followed by a known command id:
  - `:calc 2+2` - the space after the command id is the trigger; you switch live with `2+2` already typed and can keep typing without pressing Enter.
  - `:calc` then `Enter` - switch with empty input.
  - The `:` shortcut only triggers when the word right after it is an exact known command id (`calc`, `pomo`, `todo`, `kill`, `shell`, `sys`); anything else (`:foo`, `:Users/me/...`) stays in normal search.
  - `:kill chrome` and `:shell ...` switch into command mode but never auto-execute - the existing kill confirmation and shell input gate still apply.

Built-ins:

- **`calc`** - expressions with `^`, `!`, `%`, constants, functions. Useful examples:
  - `2^10` -> `1024`
  - `4!` -> `24`
  - `200*15%` -> `30` (percent shorthand)
  - `10%3` -> `1` (modulo when used between operands)
- **`shell`** - run a shell command; `sudo` in the input shows an orange warning cue
- **`kill`** - force-kill a process, including port-based (`:3000`, `port 3000`), with explicit confirmation
- **`sys`** - show system information
- **`pomo`** - pomodoro focus timer. Editable session list (focus + break blocks, custom names + durations) auto-advances. Three timer styles (Modern Ring, Vintage Dial, Minimal Text - switchable via the gear). Optional shuffled background-music folder (top-level audio files: mp3/m4a/wav/aac/flac/ogg/aiff/alac). Menu-bar mini-timer stays visible when the launcher is hidden. After 5s of inactivity the panel fades to clock-only standby; any key/mouse input restores it. An "ending soon" alert (system notification + menu-bar popover + chime) fires 10s before each block completes.
  - `Space` start/pause the active session
  - `R` reset
  - `P` toggle music play/pause
  - Click the menu-bar timer icon → jump straight back into `/pomo`
- **`todo`** - daily task tracker. Tasks group under their date with overdue badges and a done-today footer stat; a Stats page shows streak, 30-day trend, and a year heatmap. `Ctrl+N` adds a task, `Ctrl+S` saves, double-click edits. When today has tasks, the home-screen hint bar shows a clickable **Todo done/total** stat with an "Unfinished today" hover bubble. Tasks persist in the local `look.db`, shared between the macOS and Windows/Linux apps.

## Running apps switcher

When enabled, running-app icons fill the right half of the search bar (the search field takes the left half), right-aligned and growing leftward as more apps open. Each icon has a corner number badge; press the modifier + that digit on the home screen to activate the app - `Cmd+1`..`Cmd+9` on macOS, `Alt+1`..`Alt+9` on Linux and Windows. The launcher window stays the same size whether the row is shown or hidden.

- **Stable order** - icons sit in alphabetical order and don't shuffle when you switch apps. The modifier+digit for "Discord" stays the same until you launch or quit something.
- **Ergonomic badge keys** - easy-to-reach keys are assigned first. With N running apps the order we pull from is `1, 2, 3, 9, 8, 4, 7, 6, 5` (badges then sorted ascending for the visual strip):
  | Running apps | Badges shown (left → right) |
  |---|---|
  | 4 | `1, 2, 3, 9` |
  | 5 | `1, 2, 3, 8, 9` (no `4`/`5`/`6`/`7`) |
  | 6 | `1, 2, 3, 4, 8, 9` |
  | 7 | `1, 2, 3, 4, 7, 8, 9` |
  | 8 | `1, 2, 3, 4, 6, 7, 8, 9` |
  | 9 | `1, 2, 3, 4, 5, 6, 7, 8, 9` |

  So digits `5`/`6`/`7` only do anything when you have 7+ apps open.
- **Per-OS sources and focus paths**:
  - macOS - apps from `NSWorkspace.shared.runningApplications`; activation via `NSRunningApplication.activate()` with a Dock-style reopen for windowless apps.
  - Linux - apps from `/proc`, filtered by what GNOME Shell considers a windowed app (Look's GNOME extension on Wayland) or by `wlr-foreign-toplevel` / X11 client-list / desktop-hints on other compositors. Focus goes through the GNOME extension D-Bus on GNOME Wayland, `wlr-foreign-toplevel-management` on sway/Hyprland, `i3-msg` on i3, or `_NET_ACTIVE_WINDOW` (x11rb) on other X11 WMs.
  - Windows - running-window enumeration via Win32; focus via `SetForegroundWindow`.
- **Windowless apps** (Finder with no Finder windows, App Store, etc.) get a fresh window via a Dock-style "reopen" instead of an empty flash. Hidden apps (`Cmd+H`) are unhidden first.
- **Show/hide** via Settings → Appearance → Running Apps (on/off toggle). Turning it off hides the row and disables the activation shortcut; the search bar then spans the full width.
- **In command mode**, `Cmd+1`..`Cmd+6` / `Ctrl+1`..`Ctrl+6` keep their existing command-catalog semantics (calc / pomo / todo / kill / shell / sys); the running-apps switcher only fires on the home screen.

Persisted as `running_apps_placement=<value>` in `~/.look.config` - see [Configuration Reference](Configuration-Reference).

## Multi-pick (`Cmd+P`)

- `Cmd+P` on a focused file or folder adds it to the picked set; pressing again removes it. Each toggle rewrites the system pasteboard with all picked items, so you can paste them anywhere in Finder.
- The right panel switches to a **Picked (N)** list while the set is non-empty: each row has an `X` to remove a single item, plus a **Clear all** button.
- `Shift+Enter` (or the **Open all** button) opens every picked item at once.
- `Cmd+Shift+P` clears the entire set and the pasteboard.
- File/folder copies (both `Cmd+C` and `Cmd+P`) are excluded from the in-memory clipboard history.

## Clipboard mode (`c"`)

- prefix: `c"<word>`
- `Enter` on a clipboard row copies that content back to the pasteboard
- `Delete` removes the selected entry from history
- session-scoped in-memory history (text only - file/folder copies are not recorded)

## Aliases

Define query aliases in `~/.look.config` with `alias_<keyword>=Term1|Term2|...` (for example `alias_note`, `alias_code`). Aliases boost existing indexed app and System Settings entries - they do not create synthetic results.

Defaults ship in fresh configs (`alias_note`, `alias_code`, `alias_term`, `alias_chat`, `alias_music`, `alias_brow`). See [Configuration Reference](Configuration-Reference) for the full list.

## Settings panel

Open with `Cmd+Shift+,`.

### Appearance

- **Theme**: 7 built-in presets (Catppuccin, Tokyo Night, Rose Pine, Gruvbox, Dracula, Kanagawa, Custom)
- **Running Apps**: on/off toggle for the running-apps switcher in the search bar. See [Running apps switcher](#running-apps-switcher).
- **Inner Gap**: 0-24 px slider. 0 keeps the classic framed panel; above 0 the home screen splits into floating tiles, i3-style, each with its own theme border. Disabled on environments that can't composite the look (bare X11 WMs, VMs with software rendering, blur-disabled stacks); the saved value applies again on a capable setup.
- **Tint Color**: accent (RGB + opacity)
- **Blur**: material and opacity
- **Font**: name and size
- **Font Color**: RGB + opacity
- **Border**: thickness and color

### Advanced

- Background image (path, layout mode, opacity, blur)
- Indexing settings (File Scan Depth: 1-12, File Scan Limit: 500-50000)
- AI / Web answers on/off (`ai_enabled`)
- Backend log level
- Launch at login
- `Create Fresh Config` with confirmation popup

### Shortcuts

- In-app keyboard shortcut documentation
>>>>>>> Stashed changes
