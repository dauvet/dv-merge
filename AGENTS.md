# AGENTS.md — DVMerge Engineering Rules

## 1. Project Identity & Scope
DVMerge is a high-performance, cross-platform WinMerge alternative written in Rust.
- **Current Milestone:** macOS MVP (Apple Silicon & Intel, 60–120 FPS, Metal via `gpui-kit`).
- **Next Milestone:** Windows parity (Win32/DirectX). Every architectural choice must stay Windows-compatible.
- **Core Philosophy:** Strict separation between a 100% pure-Rust Headless Core and the GUI shell.

## 2. Workspace Architecture & Dependency DAG
Dependencies MUST strictly flow downward. Circular dependencies and upward imports are FORBIDDEN.

- `om-core`: Shared primitives (`DiffOptions`, `Encoding`, `Eol`, `Side`, `GenerationId`, errors). Zero internal deps.
- `om-doc`: `Rope` text buffer, Undo/Redo transactions, encoding detection, atomic file I/O. Depends on: `om-core`.
- `om-diff`: Line diff (`imara-diff`), `AlignmentMap`, lazy viewport intra-line diff + LRU cache. Depends on: `om-core`, `om-doc`.
- `om-merge`: Hunk copy/resolve operations on `om-doc` buffers. Depends on: `om-core`, `om-doc`, `om-diff`.
- `om-fs`: Parallel directory walker, `.gitignore`/glob filtering, chunked file comparison, sync ops. Depends on: `om-core`, `om-platform`.
- `om-syntax`: Incremental `tree-sitter` syntax highlighting scoped to viewport line ranges. Depends on: `om-core`, `om-doc`.
- `om-platform`: ALL OS-specific code (`#[cfg(target_os = "...")]`), Reveal in Finder/Explorer, Trash, config paths, keymap modifiers. Depends on: `om-core`.
- `om-app`: Binary entry point, CLI parser (`clap`), GPUI Kit desktop UI, state orchestration. Depends on: all `om-*` crates.

**Hard Boundary Rules:**
1. NEVER import `gpui-kit` (or any GUI crate) inside `om-core`, `om-doc`, `om-diff`, `om-merge`, `om-fs`, `om-syntax`, or `om-platform`.
2. NEVER scatter `#[cfg(target_os = "...")]` in business logic crates. Put all OS abstractions inside `om-platform`.

## 3. Performance & Concurrency Invariants
Every PR and task MUST uphold these invariants:
1. **Never Block the UI Thread:** All file I/O, diff calculation, folder walking, file hashing, and full-file syntax parsing MUST run on background threads (`rayon` or GPUI background executor).
2. **Stale-Result Protection (`GenerationId`):** Every async diff/scan request carries a monotonically increasing `GenerationId` (`u64`) and an `Arc<AtomicBool>` cancellation flag. Drop results if `result.gen_id != current_gen_id`.
3. **Zero Full-File Materialization on Render:** NEVER call `rope.to_string()` inside UI render loops or diff alignment lookups. Always slice only visible lines via `rope.line(idx)`.
4. **Viewport Virtualization Only:** Both the Dual-Pane File Diff and the Folder Compare Tree-Table MUST render only visible rows (`first_visible..last_visible` + small overscan).
5. **Two-Pass Diffing:**
   - Pass 1 (background): Line-level `imara-diff` (Histogram) -> builds `AlignmentMap`.
   - Pass 2 (on-demand): Intra-line word/char diff runs ONLY for currently visible modified line pairs and caches results in an LRU cache.
6. **Large File Guard:** Files larger than 50 MiB or containing NUL bytes (`0x00`) in the first 8 KiB must automatically enter Read-Only / Binary-Safe mode without loading syntax highlighting.

## 4. Data Safety & Error Handling
1. **Zero Panics on User Data:** `clippy::unwrap_used` and `clippy::expect_used` are DENIED in library/app code (allowed only in `#[cfg(test)]`). Handle malformed UTF-8, permission errors, missing files, and symlink loops gracefully.
2. **Atomic File Saves:** Always write to a temporary file in the target directory, `sync_all()`, and atomically rename over the destination. Preserve original EOL (`LF`/`CRLF`/`CR`) and encoding unless the user explicitly changes them.
3. **Safe Deletion:** Folder sync deletions MUST go through `om-platform::move_to_trash` (`trash` crate), never silent `std::fs::remove_file`, unless an explicit permanent-delete flag is confirmed.
4. **Error Crates:** Use `thiserror` for typed errors in all library crates (`om-*`). Use `anyhow` ONLY in `om-app` binary orchestration.

## 5. GPUI Kit (`gpui-kit` 0.11) Rules
1. **Single Entry Crate:** `om-app` depends ONLY on `gpui-kit`. NEVER add `gpui`, `gpui-pre`, or `gpui-component` separately to `Cargo.toml`—`gpui-kit` re-exports the matched set (`use gpui_kit::*;`).
2. **No Tokio Runtime:** Do NOT add `tokio` to the workspace. Use GPUI's native async executor for UI tasks and `rayon` + `crossbeam-channel` for CPU-bound/parallel background jobs.
3. **macOS First, Windows Clean:** Use semantic keybinding helpers from `om-platform` (e.g., primary modifier `Cmd` on macOS, `Ctrl` on Windows) rather than hardcoding platform keys in views.

## 6. Coding Style & Micro-Task Workflow
1. Work on ONE scoped module or feature per task. Do not refactor unrelated crates.
2. Add focused unit tests in the same crate for every core algorithm (edge cases: empty files, no trailing newline, CRLF vs LF, multi-byte UTF-8/emoji, overlapping hunks, undo/redo roundtrips).
3. Add or update `criterion` benchmarks in `om-diff` / `om-fs` whenever changing hot-path algorithms.
4. Before reporting ANY task complete, you MUST run and pass ALL checks cleanly:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

If any command fails, fix the root cause before finishing. Never silence warnings with `#[allow(...)]` without a brief justification comment.
