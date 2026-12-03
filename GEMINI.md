# misterdownloadmanager — rules for agy

Read `AGENTS.md` first: the project's facts for every AI. The global rules in `~/.gemini/GEMINI.md` apply too.

## Map
| Folder | Stack | Checks (run from that folder) |
|---|---|---|
| `.` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `android` | Android, Kotlin (Gradle) | `gradle assembleDebug` · `gradle lintDebug` · `gradle testDebugUnitTest` |
| `crates/adblock` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/android` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/app` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/aria2` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/cli` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/cnl` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/crash` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/debrid` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/engine` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/extract` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/filedialog` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/geo` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| `crates/ipc` | Rust | `cargo test` · `cargo clippy` · `cargo build` |
| … | 12 more folders | same pattern: their own manifest's scripts |

## Checks
Run the checks of the folder you changed (table above) before you report. Never claim a check passed unless
you ran it.
