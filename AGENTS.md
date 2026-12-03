# misterdownloadmanager

Set up by `kit add` (claude-code-toolkit). The project's facts for every AI (Claude Code, Codex, Cursor, agy, …);
the toolkit's global rules apply too. Edit freely: kit never overwrites this file.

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
Run the checks of the folder you changed (table above) before reporting; never claim a result you did not run.
Stack checklists: the `kit-<stack>` skills.

## Agents
`researcher` (cheap, read-only) · `architect` (strong, plans, no edits) · `coder` (mid, implements a plan) ·
`failure-hunter` (review before payments/auth/migrations). Installed per AI by `kit update`.

## Memory
`.kit/memory.md` (lasting facts) and `.kit/handoff/` (session handoffs) are shared by every AI, per machine.
