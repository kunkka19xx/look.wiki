# Architecture Overview

Canonical architecture document:

- [docs/architecture.md](https://github.com/kunkka19xx/look/blob/main/docs/architecture.md)

## High-level stack

- **UI shells**: SwiftUI/AppKit (`apps/macos`), a GPU-drawn [gpui](https://www.gpui.rs) shell (`apps/linows/gpui`, Windows + Linux, binary `lookapp`) over the shared `apps/linows/backend` crate. The Tauri shell in `apps/linows/src-tauri` is kept as a backup only
- **Bridge**: FFI C ABI (`bridge/ffi`, macOS only; the linows backend depends on the core crates directly)
- **Core engine**: Rust (`core/engine`, plus indexing/matching/ranking/storage crates)
- **Shared feature crates**: `core/answers` (web answer sources), `core/ai` (routing and planning), `core/sources` (user-declared rows), `core/tools` (preferred tools catalog and command composition), `core/qactions`, `core/calc`, `core/todo`, `core/netspeed`, `core/lunar`
- **Persistence**: SQLite (`look.db`, shared by both shells)

## Query path

`User input -> shell debounce -> search call (FFI on macOS, an in-process backend call on Windows/Linux) -> Rust parse/match/rank -> top-k results -> shell render`

## Data lifecycle

`discover candidates -> dedupe -> chunked upsert -> prune stale data -> refresh in-memory cache`

## Ranking model

Combines:

- fuzzy and contains/path matching,
- kind bias,
- usage + recency adjustments,
- top-k heap selection with bounded rerank.
