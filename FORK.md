# ArashZich's fork of Mister Download Manager

This fork (github.com/ArashZich/misterdownloadmanager) tracks upstream
(github.com/anefzaoui/misterdownloadmanager) and carries our own fixes. Used on macOS and Linux.
The maintainer talks to AI assistants in Persian.

## Remotes

- `origin` = our fork, `upstream` = anefzaoui/misterdownloadmanager.
- Upstream is never merged blindly: on request, review upstream's new commits and CHANGELOG
  first, summarise what is worth taking, then merge on a branch, resolve conflicts, build and
  test, and only then bring it to `main`. Keep our fixes small, one commit each, so they rebase
  cleanly.

## Versions

- `0.5.3-arash.N` in the root `Cargo.toml` (`[workspace.package] version`); bump N for each build
  we install. The app's own "Check for updates" still looks at upstream's releases: don't accept
  an upstream update over our build.

## Install on macOS (Apple Silicon)

1. `brew install cmake` (BoringSSL needs it).
2. `cargo build --release -p mdm-app -p mdm-nmhost -p mdm-cli -p mdm-mcp`
3. Quit the app, copy the four `target/release/misterdownloadmanager*` binaries into
   `/Applications/Mister Download Manager.app/Contents/MacOS/`, set `CFBundleShortVersionString`
   in its `Info.plist`, then `codesign --force --deep -s -` the app.

## Install on Linux (Debian/Ubuntu)

1. Rust via rustup (the toolchain in `rust-toolchain.toml`), then the libraries:
   `sudo apt-get install -y build-essential pkg-config libgtk-3-dev libxkbcommon-dev
   libwayland-dev libgl1-mesa-dev libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev
   cmake libclang-dev rpm python3-pil zsync`
2. Full packages (.deb, .rpm, AppImage, tar.gz into `target/dist/`):
   `bash tools/installer/build-linux.sh` (needs `pwsh` for the browser extension; see the
   `linux` job in `.github/workflows/release.yml` for how CI installs it).
3. Install: `sudo apt install ./target/dist/<the .deb>`.

## Open work

- Bugs the maintainer saw on 0.5.2: X/Twitter video stuck at 99.9 %, wrong time left, slow
  speed sometimes. `0.5.3-arash.1` (upstream main at 83667386) is installed on the Mac for
  testing; reproduce with a real link before changing code.
