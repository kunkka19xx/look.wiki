# Troubleshooting

## `Cmd+Space` does not open Look

- confirm Spotlight's `Cmd+Space` is disabled or rebound (`System Settings > Keyboard > Keyboard Shortcuts > Spotlight`)
- relaunch Look (`open "/Applications/Look.app"`) after changing the Spotlight binding
- if you previously ran a dev or side-by-side build (`Look Dev`), make sure only one instance is running

## Results seem stale or incomplete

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

- translation requires network — check connectivity and retry
- corporate proxies or VPNs may block the translation endpoint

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
