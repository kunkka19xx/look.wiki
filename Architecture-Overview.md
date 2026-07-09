# Architecture Overview

Canonical architecture document:

- [docs/architecture.md](https://github.com/kunkka19xx/look/blob/main/docs/architecture.md)

## High-level stack

- **UI shells**: SwiftUI/AppKit (`apps/macos`), Tauri v2 with vanilla HTML/CSS/JS (`apps/linows`, Windows + Linux)
- **Bridge**: FFI C ABI (`bridge/ffi`, macOS only; the Tauri app depends on core crates directly)
- **Core engine**: Rust (`core/engine`, plus indexing/matching/ranking/storage crates; `core/answers` for web answer sources, `core/todo` for the shared task backend)
- **Persistence**: SQLite (`look.db`, shared by both shells)

## Query path

`User input -> shell debounce -> search call (FFI on macOS, Tauri command on Windows/Linux) -> Rust parse/match/rank -> top-k results -> shell render`

## Data lifecycle

`discover candidates -> dedupe -> chunked upsert -> prune stale data -> refresh in-memory cache`

## Ranking model

Combines:

- fuzzy and contains/path matching,
- kind bias,
- usage + recency adjustments,
- top-k heap selection with bounded rerank.
