# Configuration Reference

For UI/settings behavior see [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#settings-and-config); for backend keys and defaults see [docs/backend-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/backend-guide.md). This page is the consolidated key list.

Runtime config file:

- default: `~/.look/config`
- legacy `~/.look.config` is migrated into `~/.look/` automatically on first run
- override: `LOOK_CONFIG_PATH=/path/to/config`
- reload in app: `Cmd+Shift+;` (macOS) / `Ctrl+Shift+;` (Linux, Windows). Also re-reads `~/.look/sources/`, `~/.look/connectors/` and `~/.look/super-actions.toml`
- reset in app: `Settings -> Advanced -> Create Fresh Config` (confirmation popup)

Your own rows live next to it, in `~/.look/sources/*.toml` (`LOOK_SOURCES_DIR` repoints the directory). Those are declarations, not config keys: see [docs/user-sources.md](https://github.com/kunkka19xx/look/blob/main/docs/user-sources.md).

Manifests that apps install live in `~/.look/connectors/*.toml` (`LOOK_CONNECTORS_DIR` repoints it), same format, each block namespaced by its file name (`[notes]` in `myapp.toml` is `myapp.notes`). Helper scripts installed from the lookbook catalog go to `~/.look/bin/`. `Settings > Extend` lists every declaration from both directories, turns one off (writes `enabled = false` into the file) or moves one of your own files to the Trash. The app side is documented in [docs/integrating.md](https://github.com/kunkka19xx/look/blob/main/docs/integrating.md).

The Super Actions grid lives next to it too, in `~/.look/super-actions.toml`: which tiles, where, how big, plus tiles of your own. Seeded on first run; delete it to reset. See [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#super-actions).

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
- `clipboard_image_limit` (default: 20, range: 5-50) - number of copied images kept in `ci"` history. Each one is a PNG on disk, so it is capped well below the text history
- `alias_<keyword>` (search aliases for app + System Settings intent expansion)
- `localized_app_names` (default: false, macOS 15.4+) - index apps and System Settings under their localized names too; slows the first index pass
- `ai_enabled` (default: true, all platforms) - gates all network answer features: answer card (Wikipedia, DuckDuckGo), currency/weather/crypto converters, and web search suggestions; on macOS also the on-device Apple Intelligence fallback. Set `false` to run fully offline.
- `launcher_hotkey` (default: `cmd+space` on macOS, `alt+space` on Windows and Linux) - global shortcut that shows and hides Look. Modifiers `cmd`/`win`, `ctrl`, `alt`/`option`, `shift` plus one key: a letter, digit, `space`, `enter`, `tab`, `esc`, `f1`-`f20`, or a symbol key. `none` registers nothing, leaving the key free for your own binding of `lookapp --toggle`. Rebindable in Settings > Shortcuts on macOS and Windows; Linux accepts only `none` and applies it on restart
- `backend_log_level`
- `launch_at_login`
- `query_retention_seconds` (default: 5) - how long the main query survives while Look is hidden, in seconds. The first open past it starts on the empty home screen. `0` clears on every hide; any negative value keeps the query indefinitely
- `hints_enabled` (default: true; macOS and the gpui build on Linux and Windows) - the hint line along the bottom of the launcher, with its Todo tally, and the author link. `false` hides all of them on every screen
- `search_placeholder` (default: `Type whatever you want`; macOS and the gpui build on Linux and Windows) - the text in the empty search field, shown exactly as written. An empty value shows no placeholder
- `shortcut_<group>_<action>` (macOS and the gpui build on Linux and Windows) - a rebound in-app chord, same grammar as `launcher_hotkey` plus Shift-only chords on keys that type nothing (`shift+enter`). The name follows the row in Settings > Shortcuts (`shortcut_main_copy`, `shortcut_view_reload_config`); several chords for one action are separated by `|`. Only rebound shortcuts appear in the file, and a chord Look cannot parse is ignored so the shortcut keeps its default
- `translate_languages` (default: `vi,en,ja`, all platforms) - target languages for the `t"` panel, comma-separated, shown in this order, at most three (extras are dropped). Unknown or duplicate codes are dropped; an empty or all-invalid list falls back to the default. Supported codes: `ar`, `bn`, `de`, `en`, `es`, `fa`, `fr`, `hi`, `id`, `it`, `ja`, `ko`, `nl`, `pl`, `pt`, `pt-br`, `ru`, `sv`, `th`, `tr`, `uk`, `vi`, `zh`, `zh-cn`, `zh-tw`

## Preferred tools

Name the editor, terminal, and file manager Look should hand a row to. Four optional keys, with no Settings control: edit `~/.look/config` and reload with `Cmd+Shift+;`.

- `text_editor` - editing one file (`Cmd/Ctrl+E` on a file row), for example `nvim`, `hx`, `micro`, `zed`
- `code_editor` - opening a project folder (`Cmd/Ctrl+E` on a folder row), for example `zed`, `code`, `cursor`, `xcode`
- `terminal` - `Cmd/Ctrl+T`, and the host for any terminal editor, for example `ghostty`, `iterm`, `kitty`, `wezterm`, `gnome-terminal`
- `file_manager` - the `Cmd/Ctrl+F` reveal target, for example `nautilus`, `dolphin`, `thunar`, `finder`

Behavior:

- a value is a tool **name**, never a command with its own arguments; `text_editor=nvim -u NONE` will not work
- case, a trailing `.app`, and a leading directory are forgiven, so `Zed`, `Zed.app`, and `/opt/homebrew/bin/zed` all mean `zed`; a full path pins that exact build
- declaring only one of `text_editor` / `code_editor` covers both file and folder rows
- a terminal editor (`nvim`, `helix`, `micro`, ...) needs `terminal` declared too; Look then runs it inside that terminal at the right path
- app rows get neither edit nor terminal; reveal still works on them
- an undeclared key means the system default, which is what Look did before these keys existed
- a value that cannot work says why, rather than doing nothing (Warp and Hyper cannot be told to run a command)
- a `~/.look/sources/` block declaring its own `open` / `edit` / `terminal` / `reveal` beats these keys, for that block's rows only

Full reference: [docs/user-guide.md → Preferred tools](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#preferred-tools).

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

- presets are written when the config file is created for the first time
- on Linux and Windows, a later update appends any default key your file is missing under an `# Added by look update` marker; values you already set are never rewritten
- on macOS, missing keys are written on your next **Save Config** in the settings panel
- keys that ship commented out in the default file (the preferred-tool keys) are never appended: declaring them is opt-in

Fresh config reset behavior:

- `Create Fresh Config` replaces the current config file with the latest default template
- reset uses active config path (`LOOK_CONFIG_PATH` when set, otherwise `~/.look/config`)
- reset replaces custom values in that file (use manual edit + `Cmd+Shift+;` for partial changes)

## UI keys

### Theme
- `ui_theme` - theme preset: `catppuccin`, `gruvbox`, `dracula`, `kanagawa`, `kindle`, `liquid`, `custom`, plus `tokyoNight`/`rosePine` on macOS and `tokyo-night`/`rose-pine` on Linux and Windows. `liquid` needs macOS 26 and falls back to the classic surface below that
- Unset means the `ui_*` keys decide the look on macOS, and the default preset (`kanagawa`) on Linux and Windows, where the `ui_*` colours are ignored until the key says `custom`

### Layout
- `ui_surface_radius` - one multiplier on the resting corner rounding of every surface at once: the window, the top bar, the super-action tiles, the controls. Range 0 to 2.5, default 1.5; 0 is square. Settings -> Appearance -> Corner Radius
- `inner_gap` - home-screen gap, 0-24 in the platform's own unit (points on macOS, pixels on Linux and Windows; both a fresh config and an absent key mean `7`). 0 keeps the classic framed panel; above 0 the home screen splits into floating tiles, each with its own theme border. Shared between the macOS and Windows/Linux apps. Ignored (and the slider disabled) on environments that can't composite the floating look.

### Appearance

A fresh config on Linux and Windows has none of these keys; each one left out takes the app's default. Hand-editing a colour needs `ui_theme=custom`, or the preset overwrites it on the next launch.

- `ui_tint_red`, `ui_tint_green`, `ui_tint_blue`, `ui_tint_opacity`
- `ui_blur_material`, `ui_blur_opacity`. On Windows/Linux, `ui_blur_opacity` thins the tint only when there is frost to thin - a background image, or a compositor that grants behind-window blur (KDE, Hyprland 0.56+, Niri). With neither, tint opacity alone decides the window alpha.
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

### Window layout
- `layout` - `split` (default, results beside a preview) or `compact` (Spotlight-width, results list alone). See [docs/user-guide.md → Appearance](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#appearance--themes) for what Compact drops and the chord that flips it for a session

### Super actions
- `super_actions_enabled` - `true`/`false`, default `false`. The empty-state strip of quick toggles (Bluetooth, Wi-Fi, theme, keep awake, and so on). `false` hides the strip and disables its letter accelerators. Which tiles it draws, and where, is not a key: it is the drawing in `~/.look/super-actions.toml`.

### Animations
- `animations_enabled` - `true`/`false`, default `true`, all platforms. The launcher's motion: the arrival, the entrance staggers, the selection glide, the caret glide. `false` shows every change instantly (the caret still blinks and the answer spinner still turns, those report state rather than movement). With it `true`, the OS preference still applies, macOS Reduce Motion and the desktop's reduce-motion setting on Linux, but not on Windows, where that flag tracks the "best performance" visual-effects preset rather than motion sensitivity.

### Rendering
- `ui_compositor_blur` - `true`/`false`, Linux only. Asks the compositor for blur behind the window, where the ask exists (KDE Plasma, Hyprland 0.56+, niri). Unset means on under KWin, off elsewhere. See [docs/user-guide.md → Appearance](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#appearance--themes)

### AI & web answers
- `ai_enabled` - `true`/`false`, default `true`, all platforms. Master switch for the answer card, Google search suggestions, and (macOS) on-device query rewrite. UI label is "Enable AI & web answers". When `false`, none of these run and no queries are sent to the web from them.
- `ai_provider` - `appleIntelligence` (default) or `ollama`. macOS; there is no on-device model on Linux/Windows, so the card there uses web sources only.
- `ollama_host` - default `http://localhost:11434`, used when `ai_provider=ollama`.
- `ollama_model` - default `qwen3.5:4b`.
- `ai_allow_remote_context` - `true`/`false`, default `false`. Whether your calendar, clipboard, and remembered facts may be attached to prompts when inference is **not** on this machine (a non-loopback `ollama_host`, or a cloud-routed model). Off means those answers are computed without that context and say so.

The macOS keys are auto-appended on next **Save Config**, so older installs keep their other settings.

## Translation and AI & web answers

`t"` / `tw"` translation uses network requests: Google Translate first, then MyMemory when Google throttles your address. MyMemory is capped at about 5,000 characters per day per IP, shared across every language in `translate_languages`, so the fallback is skipped for a text over about 1,600 characters. `ai_enabled` (default `true`) is the master switch for the answer card, Google search suggestions, and, on macOS, on-device query rewrite; set it to `false` to turn all of them off. The behavior and network details are documented in [docs/user-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/user-guide.md#ai-answers-and-web-suggestions-macos-linux-windows).
