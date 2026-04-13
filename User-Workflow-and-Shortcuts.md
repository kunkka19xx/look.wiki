# User Workflow and Shortcuts

## Typical workflow

1. Press `Cmd+Space` to open launcher.
2. Type to search apps/files/folders/settings.
3. Use `Tab`/`Shift+Tab` or arrow keys to navigate.
4. Press `Enter` to open.

Alias tip:

- define query aliases in `~/.look.config` with `alias_<keyword>=Term1|Term2|...` (for example `alias_note`, `alias_code`)
- aliases expand app + System Settings intent without adding synthetic results

## Important shortcuts

- `Enter`: open selected result / execute command
- `Tab` / `Shift+Tab`: next/previous result or command
- `Up` / `Down`: selection movement
- `Cmd+/`: enter command mode
- `Escape`: back/close (context aware)
- `Shift+Escape`: hide launcher
- `Cmd+Enter`: web search
- `Cmd+F`: reveal in Finder
- `Cmd+C`: copy selected file/folder
- `Cmd+Shift+,`: open/close settings panel
- `Cmd+Shift+;`: reload config
- `Y`: confirm fresh-config popup action
- `Cmd+-`, `Cmd+=`, `Cmd+0`: temporary zoom controls

## Command mode

Enter with `Cmd+/`.

Built-ins:

- `calc`
- `shell`
- `kill`
- `sys`

Notes:

- `shell` input containing `sudo` shows an orange warning cue
- `kill` flow requires explicit confirmation

## Clipboard mode

- prefix: `c"`
- `Enter` on clipboard row copies content back to clipboard
- session-scoped in-memory history

## Settings panel

Open with `Cmd+Shift+,`. Contains three tabs:

### Appearance
- **Theme**: 7 built-in presets (Catppuccin, Tokyo Night, Rose Pine, Gruvbox, Dracula, Kanagawa, Custom)
- **Tint Color**: accent color (RGB + opacity)
- **Blur**: blur material and opacity
- **Font**: name and size
- **Font Color**: text color (RGB + opacity)
- **Border**: thickness and color

### Advanced
- Background image (path, layout mode, opacity, blur)
- Indexing settings (File Scan Depth: 1-12, File Scan Limit: 500-50000)
- Privacy controls (translate_allow_network, backend log level)
- Launch at login
- Config reset: `Create Fresh Config` button with confirmation popup

### Shortcuts
- In-app keyboard shortcut documentation
