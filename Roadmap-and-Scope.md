# Roadmap and Scope

Current status and direction live in [docs/features.md](https://github.com/kunkka19xx/look/blob/main/docs/features.md) and the [README Scope section](https://github.com/kunkka19xx/look#scope). In short:

- **In scope**: apps, files, folders, clipboard, command mode, translation, regex/path search, user-declared sources (`~/.look/sources/`), a user-arranged Super Actions strip (`~/.look/super-actions.toml`), optional AI answers and web suggestions (all platforms, off-switchable via `ai_enabled`), local-first behavior with zero telemetry, and near-term plugin/extension exploration.
- **Out of scope for v1**: online-first behavior, semantic/vector search, full file-content indexing (names and metadata only).
- **Platforms**: macOS is shipped and stable and is the design source of truth; Windows and Linux ship from one shared gpui app (`apps/linows/`, binary `lookapp`) that replaced the Tauri shell in October 2026 and is under active development.

See [docs/features.md](https://github.com/kunkka19xx/look/blob/main/docs/features.md) for the detailed available-now / in-progress / planned breakdown.
