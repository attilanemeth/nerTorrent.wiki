## Prerequisites

- [rustup](https://rustup.rs). The toolchain is pinned in `rust-toolchain.toml`; rustup installs it on the first `cargo` command.
- For the desktop app: the Tauri CLI v2, `cargo install tauri-cli --version "^2" --locked`.
- Platform dependencies:
  - **macOS:** Xcode Command Line Tools (`xcode-select --install`).
  - **Debian / Ubuntu:**
    ```sh
    sudo apt install build-essential pkg-config libssl-dev libwebkit2gtk-4.1-dev \
      libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev
    ```
  - **Windows:** Visual Studio Build Tools with "Desktop development with C++", and the WebView2 runtime (preinstalled on Windows 11).

```sh
git clone https://github.com/attilanemeth/nerTorrent.git
cd nerTorrent
```

The default workspace members are the engine and the CLI, so plain `cargo` commands don't need the desktop app's dependencies.

## CLI and daemon

```sh
cargo build --release -p nt-cli            # target/release/nt
cargo build --release -p ntd               # target/release/ntd
cargo build --profile dist -p nt-cli       # distribution build: fat LTO, stripped
```

A Debian package of the daemon: `cargo deb -p ntd` (needs `cargo-deb`).

## Desktop app

```sh
cd apps/nertorrent-desktop
cargo tauri dev                            # run without bundling
cargo tauri build --config '{"bundle":{"createUpdaterArtifacts":false}}'
```

Bundles: `.app` and `.dmg` on macOS, `.deb`, `.rpm` and AppImage on Linux, `.msi` and NSIS installer on Windows. For macOS universal builds there is `scripts/build-macos-release.sh`; see the [README](https://github.com/attilanemeth/nerTorrent#macos-release-builds).

## Embedding the engine

The engine can be used as a Rust library to build your own UI or tool. See the [engine API guide](https://github.com/attilanemeth/nerTorrent/blob/main/docs/ENGINE_API.md) and the example in `crates/nt-engine/examples/embed.rs`.

## Contributing

Read [CONTRIBUTING.md](https://github.com/attilanemeth/nerTorrent/blob/main/CONTRIBUTING.md) before opening a pull request. Every pull request must pass:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace
cargo deny check --warn unmaintained
```

The design is described in [docs/ARCHITECTURE.md](https://github.com/attilanemeth/nerTorrent/blob/main/docs/ARCHITECTURE.md), and past decisions in [docs/DECISIONS.md](https://github.com/attilanemeth/nerTorrent/blob/main/docs/DECISIONS.md).
