# Configuration Reference

For UI/settings behavior see [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#settings-and-config); for backend keys and defaults see [docs/backend-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/backend-guide.md). This page is the consolidated key list.

Runtime config file:

- default: `~/.look.config`
- override: `LOOK_CONFIG_PATH=/path/to/config`
- reload in app: `Cmd+Shift+;`
- reset in app: `Settings -> Advanced -> Create Fresh Config` (confirmation popup)

Format:

- one `key=value` per line
- `#` starts a comment
- unknown keys ignored
- invalid values fall back to defaults

## Backend keys

- `app_scan_roots`
- `app_scan_depth`
- `app_exclude_paths`
- `app_exclude_names`
- `file_scan_roots`
- `file_scan_extra_roots` (user-specific directories added on top of default roots)
- `file_scan_depth` (default: 4, range: 1-12)
- `file_scan_limit` (default: 8000, range: 500-50000)
- `file_exclude_paths`
- `ignored_patterns_<group>` - gitignore-style path globs to skip files during indexing (`*`, `**`, `?`, `[abc]`; patterns joined with `|`). Any number of `ignored_patterns_*` keys are merged; matches files only, not folders
- `lazy_indexing_enabled` (default: true)
- `skip_dir_names`
- `clipboard_history_limit` (default: 10, range: 10-100) - number of text clips kept in `c"` history
- `alias_<keyword>` (search aliases for app + System Settings intent expansion)
- `ai_enabled` (default: true) - gates all network answer features: answer card (Wikipedia, DuckDuckGo), currency/weather/crypto converters, and web search suggestions; on macOS also the on-device Apple Intelligence fallback. Set `false` to run fully offline.
- `backend_log_level`
- `launch_at_login`
- `arch_disable_gpu`, `arch_disable_blur` (Linux, default: false) - opt-in workarounds for WebKitGTK ghost rendering on some stacks; see [Troubleshooting](Troubleshooting)

## Lazy indexing

`lazy_indexing_enabled` controls when background reindex runs after launcher open:

- `true` (recommended): reindex only when file/app create-remove-rename events have marked index as dirty
- `false`: reindex every time launcher is opened (higher freshness, more background work)

Notes:

- config reload shortcut (`Cmd+Shift+;`) also reloads runtime settings
- if results feel stale, keep `lazy_indexing_enabled=true` and use `Cmd+Shift+;` to force refresh path setup

## Search aliases

Use `alias_<keyword>=Term1|Term2|Term3` to map one query keyword to related app names.

Example:

- `alias_note=Notion|Obsidian|Notes|Apple Notes|Bear|Logseq`

Behavior:

- aliases apply to app + System Settings search
- aliases do not create synthetic results (only boost indexed candidates)
- if an aliased app is not installed, no error is shown and no result is added
- keep each alias list short (around 5-10 targets) to avoid noisy ranking

Default alias presets (fresh config files):

- `alias_note=Notion|Obsidian|Notes|Apple Notes|Bear|Logseq`
- `alias_code=Visual Studio Code|VSCode|Cursor|Windsurf|IntelliJ IDEA|PyCharm|WebStorm|Neovim|Xcode|Zed`
- `alias_term=Terminal|iTerm|iTerm2|Ghostty|WezTerm|Alacritty|Kitty|Warp`
- `alias_chat=Slack|Discord|Telegram|Messages`
- `alias_music=Spotify|Apple Music|Music`
- `alias_brow=Safari|Arc|Google Chrome|Chrome|Firefox|Brave`

Preset updates:

- presets are written automatically only when `~/.look.config` is created for the first time
- app updates do not rewrite existing config files, so existing users can add new `alias_*` keys manually

Fresh config reset behavior:

- `Create Fresh Config` replaces the current config file with the latest default template
- reset uses active config path (`LOOK_CONFIG_PATH` when set, otherwise `~/.look.config`)
- reset replaces custom values in that file (use manual edit + `Cmd+Shift+;` for partial changes)

## UI keys

### Theme
- `ui_theme` - theme preset (catppuccin, tokyoNight, rosePine, gruvbox, dracula, kanagawa, custom)

### Layout
- `inner_gap` - home-screen gap in px (0-24, default: 0). 0 keeps the classic framed panel; above 0 the home screen splits into floating tiles, each with its own theme border. Shared between the macOS and Windows/Linux apps. Ignored (and the slider disabled) on environments that can't composite the floating look.

### Appearance
- `ui_tint_red`, `ui_tint_green`, `ui_tint_blue`, `ui_tint_opacity`
- `ui_blur_material`, `ui_blur_opacity`
- `ui_font_name`, `ui_font_size`
- `ui_font_red`, `ui_font_green`, `ui_font_blue`, `ui_font_opacity`
- `ui_border_thickness`
- `ui_border_red`, `ui_border_green`, `ui_border_blue`, `ui_border_opacity`

### Background Image
- `ui_background_image` - path to image file
- `ui_background_image_mode` - fill, fit, tile, stretch
- `ui_background_image_opacity` - overlay opacity (0-1)
- `ui_background_image_blur` - blur radius (0-30)

### Settings
- `settings_blur_multiplier` - settings panel blur intensity (0-1)

### Running apps switcher
- `running_apps_placement` - on/off for the running-apps switcher shown in the right half of the search bar: `none` (off) or `right` (on, default). When `none`, the activation shortcut (`Cmd+1`..`Cmd+9` on macOS, `Alt+1`..`Alt+9` on Linux and Windows) is disabled. Legacy values `top`/`bottom` from older releases still load as "on" and normalize to `right` on next save. See [docs/features.md → Running apps switcher](https://github.com/kunkka19xx/look/blob/main/docs/features.md#running-apps-switcher) for badge-key semantics.

The key is auto-appended to existing config files when you next click **Save Config** in the settings panel, so upgrading from an older Look install won't reset your other settings.

### AI & web answers (macOS)
- `ai_enabled` - `true`/`false`, default `true`. Master switch for the AI answer card, Google search suggestions, and on-device query rewrite (powered by Apple Intelligence). UI label is "Enable AI & web answers". When `false`, none of these run and no queries are sent to the web from them.

The key is auto-appended on next **Save Config**, so older installs keep their other settings.

## Translation and AI & web answers (macOS)

`t"` / `tw"` translation uses network requests. `ai_enabled` (default `true`, macOS) is the master switch for the answer card, Google search suggestions, and on-device query rewrite; set it to `false` to turn all of them off. The behavior and network details are documented in [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#ai-answers-and-web-suggestions-macos).
