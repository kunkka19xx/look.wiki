# look Wiki

Welcome to the `look` project wiki.

`look` is a keyboard-first, local-first launcher for macOS, Windows, and Linux, with a lightweight Rust core.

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
- SwiftUI shell (macOS) + a GPU-drawn gpui shell (Windows/Linux, no browser engine in the process), both backed by the Rust engine,
- bounded query-time scoring for stable latency (typical search under 1 ms on a 2000-item index),
- usage-aware ranking feedback loop,
- customizable themes, keyboard shortcuts, query aliases, preferred tools, and your own source rows via `~/.look/config` and `~/.look/sources/`,
- apps can push their own rows through connectors (`~/.look/connectors/`), and ready-made sources install from the lookbook catalog in Settings > Extend,
- no Accessibility, Full Disk Access, or Screen Recording permissions required.
