# Troubleshooting

<<<<<<< Updated upstream
Full troubleshooting guide (high CPU, focus handoff, translation, signing, database inspection, and more): [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#troubleshooting). Hosted: https://noah-code.com/docs/look.
=======
## Look shows a warning banner

Look surfaces setup problems in a sticky banner inside the launcher instead of failing silently:

- **Global hotkey could not be registered** - another app owns the shortcut. On GNOME Wayland, Look frees the default `Alt+Space` window-menu binding automatically; otherwise rebind or close the conflicting app.
- **GNOME extension needs a re-login** (Linux) - the bundled GNOME Shell extension loads only after logging out and back in once after install.

Dismissing a banner is remembered, so the same issue won't reappear on every launch.

## `Cmd+Space` does not open Look
>>>>>>> Stashed changes

Most common fixes:

- **`Cmd+Space` opens Spotlight, not Look** - disable or rebind Spotlight's shortcut in `System Settings > Keyboard > Keyboard Shortcuts > Spotlight`, then relaunch Look.
- **Results stale, or a newly installed app is missing** - reload with `Cmd+Shift+;`. With `lazy_indexing_enabled=true` this forces a refresh; also check `file_scan_roots` / `file_scan_depth` / `file_scan_limit` and the exclude rules in `~/.look.config`.
- **A config change was ignored** - Look reads `~/.look.config` at launch; reload with `Cmd+Shift+;` or restart. If `LOOK_CONFIG_PATH` is set, confirm you edited that file.
- **Reset to defaults** - `Settings > Advanced > Create Fresh Config` rewrites the active config from the latest defaults (with confirmation).

<<<<<<< Updated upstream
For everything else, see the user guide section linked above.
=======
- reload config with `Cmd+Shift+;`
- if `lazy_indexing_enabled` is off, Look reindexes on every launcher open; if on, it reindexes only when filesystem changes are detected
- verify `file_scan_roots`, `file_scan_depth`, `file_scan_limit` in `~/.look.config`
- verify exclude rules (`app_exclude_paths`, `file_exclude_paths`, `skip_dir_names`) are not too broad
- add user-specific directories via `file_scan_extra_roots`

## A newly installed app is missing

- trigger a reindex with `Cmd+Shift+;`, or toggle lazy indexing off briefly to force a full refresh
- confirm the app lives under an indexed root (usually `/Applications`, `~/Applications`)

## Launcher opens behind another window

- this is usually a focus-handoff timing issue; hide (`Escape`) and reopen
- if it reproduces consistently, please file an issue with your macOS version

## High CPU or slow first launch

- the initial index scan is a one-time cost; subsequent launches use the cached SQLite index
- lower `file_scan_depth` and `file_scan_limit` in `~/.look.config` if you have very large user directories

## A config change was ignored

- Look reads `~/.look.config` at launch; after editing manually, reload with `Cmd+Shift+;` or restart Look
- confirm you edited the active config path (`LOOK_CONFIG_PATH` overrides `~/.look.config` when set)

## Translation (`t"` / `tw"`) returns nothing

- translation requires network - check connectivity and retry
- corporate proxies or VPNs may block the translation endpoint

## No answer card for questions

- web answers may be off - check Settings > Advanced, or `ai_enabled` in `~/.look.config`
- prefix queries (`a"`, `f"`, `:cmd`, ...) intentionally never trigger web lookups

## Visual glitches on Linux (overlapping content, slider trails)

Some WebKitGTK + GPU stacks ghost-render. VMs with virtual GPUs are detected automatically (hardware acceleration and blur are disabled at startup). On real hardware (seen on Arch GNOME), two opt-in keys in `~/.look.config`:

- `arch_disable_gpu=true` - disables webview hardware acceleration (requires restart)
- `arch_disable_blur=true` - drops backdrop blur, forces an opaque tint

## App crashed (Windows/Linux)

Crashes show a native dialog and append to a crash log - attach the last lines when filing an issue:

- Linux: `~/.local/state/look/crash.log`
- Windows: `%LOCALAPPDATA%\look\crash.log`

## macOS blocks first launch

- current releases are signed and notarized; first launch should open normally
- if you still hit this, confirm you installed a recent release artifact (not an older unsigned build)
- fallback (legacy/old build): right-click the app -> `Open` -> confirm, or `Privacy & Security` -> `Open Anyway`

## Reset everything to defaults

- `Settings > Advanced > Create Fresh Config` rewrites `~/.look.config` from the latest defaults (with a confirmation prompt)

## Inspect the local database

```bash
sqlite3 "$HOME/Library/Application Support/look/look.db" \
  "SELECT id,title,use_count FROM candidates ORDER BY use_count DESC LIMIT 20;"
```
>>>>>>> Stashed changes
