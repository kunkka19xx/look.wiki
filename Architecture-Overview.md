# Architecture Overview

Canonical architecture document:

- [docs/architecture.md](https://github.com/kunkka19xx/look/blob/main/docs/architecture.md)

## High-level stack

- **UI shells**: SwiftUI/AppKit (`apps/macos`), a GPU-drawn [gpui](https://www.gpui.rs) shell (`apps/linows/gpui`, Windows + Linux, binary `lookapp`) over the shared `apps/linows/backend` crate. The earlier Tauri shell was removed in November 2026 and lives on only in git history
- **Bridge**: FFI C ABI (`bridge/ffi`, macOS only; the linows backend depends on the core crates directly)
- **Core engine**: Rust (`core/engine`, plus indexing/matching/ranking/storage crates)
- **Shared feature crates**: `core/answers` (web answer sources), `core/ai` (routing and planning), `core/sources` (declared rows and the connector protocol), `core/markdown` (the preview pane's markdown parser), `core/tools` (preferred tools catalog and command composition), `core/qactions`, `core/calc`, `core/todo`, `core/netspeed`, `core/lunar`
- **Persistence**: SQLite (`look.db`, shared by both shells)

## Query path

`User input -> shell debounce -> search call (FFI on macOS, an in-process backend call on Windows/Linux) -> Rust parse/match/rank -> top-k results -> shell render`

## Sources and connectors

- **Declared rows**: TOML blocks in `~/.look/sources/` (yours) and `~/.look/connectors/` (installed by apps) are parsed by `core/sources` and indexed by `core/engine` with everything else. `do`, `dir`, `file` and `run` blocks refresh on reload; `run` rows are cached in `~/.look/cache/rows/` so a failed command keeps the last good rows.
- **Connectors**: a `connect` block names a program Look starts once and keeps running (`core/engine/src/connectors.rs`). It speaks newline-delimited JSON frames over stdin/stdout, pushes rows whenever it likes into the same row cache, and can answer previews, plan its own action, and back a Super Actions control. Look never blocks on it: a slow or dead connector just keeps its last rows. Contract: [docs/integrating.md](https://github.com/kunkka19xx/look/blob/main/docs/integrating.md); reference connector: `core/engine/src/refcon.rs`.
- **lookbook**: Settings > Extend fetches the [lookbook](https://github.com/kunkka19xx/lookbook) `index.json` in the shell (URLSession on macOS, the linows backend elsewhere), so the engine itself makes no network calls. `core/engine/src/lookbook.rs` checks an entry against this machine before install, fills in its `[[setup]]` values, and writes declarations to `~/.look/sources/` and helper scripts to `~/.look/bin/`.

## Data lifecycle

`discover candidates -> dedupe -> chunked upsert -> prune stale data -> refresh in-memory cache`

## Ranking model

Combines:

- fuzzy and contains/path matching,
- kind bias,
- usage + recency adjustments,
- top-k heap selection with bounded rerank.
