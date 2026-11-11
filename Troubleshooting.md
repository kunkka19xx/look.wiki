# Troubleshooting

Full troubleshooting guide (high CPU, focus handoff, translation, signing, database inspection, and more): [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#troubleshooting). Hosted: https://noah-code.com/docs/look.

Most common fixes:

- **`Cmd+Space` opens Spotlight, not Look** - disable or rebind Spotlight's shortcut in `System Settings > Keyboard > Keyboard Shortcuts > Spotlight`, then relaunch Look.
- **Results stale, or a newly installed app is missing** - reload with `Cmd+Shift+;`. With `lazy_indexing_enabled=true` this forces a refresh; also check `file_scan_roots` / `file_scan_depth` / `file_scan_limit` and the exclude rules in `~/.look/config`.
- **A config change was ignored** - Look reads `~/.look/config` at launch (a legacy `~/.look.config` is migrated there on first run); reload with `Cmd+Shift+;` or restart. If `LOOK_CONFIG_PATH` is set, confirm you edited that file.
- **Translation says it is rate limited** - Google throttled your address and the MyMemory fallback (about 5,000 characters per day per IP, shared across your `translate_languages`) is spent or the text is too long for it. Wait, or translate a shorter selection.
- **A source or connector shows no rows** - open `Settings > Extend`: each block lists what cannot work on this machine (a missing folder or command) and, for a connector, its recent errors and why it is not running. A connector's stderr also goes to Look's log. See [docs/user-sources.md](https://github.com/kunkka19xx/look/blob/main/docs/user-sources.md#troubleshooting) and [docs/integrating.md](https://github.com/kunkka19xx/look/blob/main/docs/integrating.md#finding-out-what-went-wrong).
- **Reset to defaults** - `Settings > Advanced > Create Fresh Config` rewrites the active config from the latest defaults (with confirmation).

For everything else, see the user guide section linked above.
