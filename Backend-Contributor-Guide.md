# Backend Contributor Guide

Detailed contributor guide:

- [docs/backend-guide.md](https://github.com/kunkka19xx/look/blob/main/docs/backend-guide.md)

## Edit map

- query parsing: `core/engine/src/query.rs`
- scoring/ranking: `core/engine/src/scoring.rs`, `core/engine/src/config.rs`
- search orchestration: `core/engine/src/search.rs`
- indexing logic: `core/engine/src/index/*`
- persistence/migrations: `core/storage/src/lib.rs`
- user-declared sources (parsing, checks, `[[setup]]` fill, connector frames): `core/sources/src/*`; indexing and running them: `core/engine/src/sources.rs`, `core/engine/src/index/sources.rs`
- connector host: `core/engine/src/connectors.rs`, reference connector `core/engine/src/refcon.rs` (binary `refcon`, also the connector tests' fixture)
- lookbook preview and install: `core/engine/src/lookbook.rs` (the shells fetch the catalog)
- markdown preview parser: `core/markdown/src/lib.rs`
- FFI endpoints: `bridge/ffi/src/*_api.rs`
- linows (Linux, Windows): `apps/linows/backend/src/*` for anything that is not drawing, `apps/linows/gpui/src/*` for the shell

## Verification

```bash
cd core && cargo check --workspace
cd ../bridge/ffi && cargo check
cargo test --workspace --manifest-path core/Cargo.toml
cargo test --manifest-path bridge/ffi/Cargo.toml
make audit   # when a Cargo.lock changed; needs `cargo install cargo-audit`
make app-run

# when touching apps/linows
cargo clippy --workspace --all-targets --manifest-path apps/linows/Cargo.toml -- -D warnings
cargo fmt --all --manifest-path apps/linows/Cargo.toml -- --check
```

## CI and release workflows

- CI: `.github/workflows/ci.yml`
- macOS release entrypoint: `.github/workflows/release-macos.yml`
- macOS reusable pipeline: `.github/workflows/reusable-release-macos.yml` (one asset per architecture, arm64 and x86_64)
- Linux release: `.github/workflows/release-linux.yml` (.deb via cargo-deb, AppImage, Nix, AUR)
- Windows release: `.github/workflows/release-windows.yml` (NSIS installer)
- Nix: the flake is at the repo root (`flake.nix`), packaging under `packaging/nix/`; `.github/workflows/ci-nix.yml` pushes to Cachix on every main push; `update-nixpkgs.yml` and `update-nix-darwin.yml` open bump PRs
- PR caches: `.github/workflows/cleanup-pr-caches.yml` deletes a PR's Actions caches when it closes
- release strict mode: include `strict` in manual version/tag text (for example `1.2.3-strict` or `v1.2.3-strict`)

## Rules of thumb

- keep tunables centralized in config
- keep query-time work bounded
- keep FFI payloads stable and typed
- keep indexing-source logic isolated under `index/*`
