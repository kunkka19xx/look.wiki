# Roadmap and Scope

Current status and direction live in [docs/features.md](https://github.com/kunkka19xx/look/blob/main/docs/features.md) and the [README Scope section](https://github.com/kunkka19xx/look#scope). In short:

<<<<<<< Updated upstream
- **In scope**: apps, files, folders, clipboard, command mode, translation, regex/path search, optional on-device AI answers and web suggestions (macOS, off-switchable), local-first behavior with zero telemetry, and near-term plugin/extension exploration.
- **Out of scope for v1**: online-first behavior, semantic/vector search, full file-content indexing (names and metadata only).
- **Platforms**: macOS is shipped and stable and is the design source of truth; Windows and Linux ship from one shared Tauri app (`apps/linows/`) under active development.

See [docs/features.md](https://github.com/kunkka19xx/look/blob/main/docs/features.md) for the detailed available-now / in-progress / planned breakdown.
=======
- fast launcher workflow on macOS, Windows, and Linux
- feature parity between the SwiftUI and Tauri shells (macOS is the design reference)
- stable local indexing and ranking
- practical built-in commands

## Near-term priorities

- deeper System Settings coverage
- safer shell execution controls
- richer benchmark reporting (p50/p95/p99)
- scoring calibration improvements

## Longer-term direction

- incremental indexing via file system events
- optional extension/plugin injection model

## Out of scope for v1

- cloud-first architecture
- semantic/vector retrieval
- full file content indexing
>>>>>>> Stashed changes
