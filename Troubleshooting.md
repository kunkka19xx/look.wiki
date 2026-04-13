# Troubleshooting

## Hotkey does not open launcher

- check Spotlight shortcut conflict (`Cmd+Space`)
- relaunch look and try again

## Results seem stale or incomplete

- reload config with `Cmd+Shift+;`
- verify `file_scan_roots`, `file_scan_depth`, `file_scan_limit`
- verify exclude rules are not too broad

## Translation returns warnings/no result

- confirm connectivity

## macOS blocks first launch

- current releases are signed + notarized; first launch should open normally
- if you still hit this, confirm you installed a recent release artifact (not an older unsigned build)
- fallback (legacy/old build): right-click app -> `Open` -> confirm, or use `Privacy & Security` -> `Open Anyway`

## Need to inspect local DB

```bash
sqlite3 "$HOME/Library/Application Support/look/look.db" "SELECT id,title,use_count FROM candidates ORDER BY use_count DESC LIMIT 20;"
```
