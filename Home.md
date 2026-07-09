# look Wiki

Welcome to the `look` project wiki.

<<<<<<< Updated upstream
`look` is a keyboard-first, local-first launcher for macOS, Windows, and Linux, with a lightweight Rust core.
=======
`look` is a keyboard-first, local-first launcher for macOS, Windows, and Linux - with a lightweight Rust core.
>>>>>>> Stashed changes

## Who this wiki is for

- **Users**: learn install, usage, shortcuts, and configuration.
- **Contributors**: learn architecture, backend boundaries, and safe edit targets.

## Quick links

- 📘 [Docs site](https://noah-code.com/docs/look) - hosted, searchable docs
- [Getting Started](Getting-Started)
- [User Workflow and Shortcuts](User-Workflow-and-Shortcuts)
- [Configuration Reference](Configuration-Reference)
- [Architecture Overview](Architecture-Overview)
- [Backend Contributor Guide](Backend-Contributor-Guide)
- [Troubleshooting](Troubleshooting)
- [Roadmap and Scope](Roadmap-and-Scope)

## Core concepts

- local-first indexing and ranking,
- SwiftUI shell (macOS) + Tauri v2 shell (Windows/Linux), both backed by Rust engine,
- bounded query-time scoring for stable latency (typical search under 1 ms on a 2000-item index),
- usage-aware ranking feedback loop,
- customizable themes and query aliases via `~/.look.config`,
- no Accessibility, Full Disk Access, or Screen Recording permissions required.
