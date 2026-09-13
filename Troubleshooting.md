# Troubleshooting

Full troubleshooting guide (high CPU, focus handoff, translation, signing, database inspection, and more): [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#troubleshooting). Hosted: https://noah-code.com/docs/look.

Most common fixes:

- **`brew tap kunkka19xx/tap` fails with "invalid syntax in tap!"** - Homebrew 7 refuses to load untrusted third-party taps. Install with the full name instead, which taps and trusts the cask in one step: `brew install --cask kunkka19xx/tap/look`.
- **`Cmd+Space` opens Spotlight, not Look** - disable or rebind Spotlight's shortcut in `System Settings > Keyboard > Keyboard Shortcuts > Spotlight`, then relaunch Look.
- **Results stale, or a newly installed app is missing** - reload with `Cmd+Shift+;`. With `lazy_indexing_enabled=true` this forces a refresh; also check `file_scan_roots` / `file_scan_depth` / `file_scan_limit` and the exclude rules in `~/.look/config`.
- **A config change was ignored** - Look reads `~/.look/config` at launch (a legacy `~/.look.config` is migrated there on first run); reload with `Cmd+Shift+;` or restart. If `LOOK_CONFIG_PATH` is set, confirm you edited that file.
- **Reset to defaults** - `Settings > Advanced > Create Fresh Config` rewrites the active config from the latest defaults (with confirmation).

For everything else, see the user guide section linked above.
