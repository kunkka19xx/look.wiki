# Roadmap and Scope

Current status and direction live in [docs/features.md](https://github.com/kunkka19xx/look/blob/main/docs/features.md), including its out-of-scope list. In short:

- **In scope**: apps, files, folders, clipboard, command mode, translation, regex/path search, user-declared sources (`~/.look/sources/`), app connectors (`~/.look/connectors/`), the lookbook catalog in Settings > Extend, a user-arranged Super Actions strip (`~/.look/super-actions.toml`), optional AI answers and web suggestions (all platforms, off-switchable via `ai_enabled`), and local-first behavior with zero telemetry.
- **New after v0.7.4**: connectors (protocol version 1: pushed rows, previews, a connector planning its own action, Super Actions controls), browsing and installing lookbook entries from Settings > Extend on every platform, turning a declaration off or removing it there, markdown in the preview pane, configurable translation targets (`translate_languages`), the reworked multi-pick, and `Cmd/Ctrl+I` on files and folders.
- **Next for connectors**: frames that are designed but not sent yet (a per-keystroke `query`, a live Super Actions `tile`) are listed under "Not yet" in [docs/integrating.md](https://github.com/kunkka19xx/look/blob/main/docs/integrating.md#not-yet).
- **Out of scope for v1**: online-first behavior, semantic/vector search, full file-content indexing (names and metadata only), a mandatory plugin ecosystem for core workflow.
- **Platforms**: macOS is shipped and stable and is the design source of truth; Windows and Linux ship from one shared gpui app (`apps/linows/`, binary `lookapp`) that replaced the Tauri shell in October 2026. The Tauri code was removed in November 2026.

See [docs/features.md](https://github.com/kunkka19xx/look/blob/main/docs/features.md) for the detailed available-now / in-progress / planned breakdown.
