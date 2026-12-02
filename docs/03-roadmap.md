# 03 — DVMerge MVP Execution Roadmap (macOS First)

> **Rule for AI Agent:** Work on ONLY ONE task per session. Check off `[x]` ONLY after `cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace` passes completely.

## Phase 0: Core Primitives, Platform & CLI
- [ ] **Task 0.1 — `om-core` Primitives:** `DiffOptions`, `Side`, `Eol`, `TextEncoding`, `FileLoadMode`, `DiffHunk`, `AlignedRow`, `GenerationCounter`, `CancelFlag` + serde/unit tests.
- [ ] **Task 0.2 — `om-platform` OS Abstraction:** `config_dir`, `cache_dir`, `move_to_trash`, `reveal_in_file_manager`, `is_path_case_sensitive`, `PrimaryModifier` (macOS + Windows `cfg` branches) + unit tests.
- [ ] **Task 0.3 — CLI & Golden Fixtures:** `om-app/src/cli.rs` (`clap` args + `git difftool` flags + `LaunchMode`), `tracing` init, `tests/fixtures/` golden files + CLI tests.

## Phase 1: Text Buffer, Diff & Merge Engine (100% Pure Rust)
- [ ] **Task 1.1 — `om-doc` I/O & Safety:** Binary/Large guards, `encoding_rs` detection, `memchr` EOL detection, `save_file_atomic` preserving EOL/BOM + roundtrip tests.
- [ ] **Task 1.2 — `om-doc` Rope & Undo/Redo:** `TextDocument`, `apply_edit`, `replace_line_range`, transaction `UndoStack`, `dirty` tracking, `O(1)` `snapshot()` + tests.
- [ ] **Task 1.3 — `om-diff` Line Diff & `AlignmentMap`:** Line normalization per `DiffOptions`, `imara-diff` 0.2 integration, `CancelFlag`, `AlignmentMap::row_at` `O(log H)`, `next/prev_change` + edge-case tests.
- [ ] **Task 1.4 — `om-diff` Lazy Intra-line & Benchmarks:** Unicode word-level intra-line diff, long-line (>4KB) fallback, `IntraLineCache` (`lru`), `criterion` benchmark (target: 100k lines < 40ms).
- [ ] **Task 1.5 — `om-merge` Two-Way Merge:** `copy_hunk`, `copy_all_hunks`, atomic undoable transactions, read-only guard + diff-merge-undo integration tests.

## Phase 2: Parallel Folder Compare & Sync Engine
- [ ] **Task 2.1 — `om-fs` Filter & Pairing:** `FilterEngine` (`.gitignore` + `globset` + `regex`), parallel `ignore` walker, case-aware pairing into `FolderTree` + `TempDir` tests.
- [ ] **Task 2.2 — `om-fs` Streaming Pipeline & Bench:** `QuickSizeDate`, `FastContent` (64KiB early-exit), `FullText(DiffOptions)`, `ScanEvent` batched streaming, upward folder status propagation + `criterion` bench.
- [ ] **Task 2.3 — `om-fs` Safe Sync Actions:** Atomic file copy, recursive filtered dir copy, delete via `om_platform::move_to_trash`, single-row status refresh + tests.

## Phase 3: macOS MVP GUI — File Compare Experience
- [ ] **Task 3.1 — `om-syntax` Viewport Highlighter:** `tree-sitter` 0.25 (Rust, JS, TS, Python, JSON), `SyntaxScope`, >2 MiB guard, line-scoped LRU token cache + tests.
- [ ] **Task 3.2 — `om-app` Shell, Multi-Tab & Welcome:** `gpui-kit` 0.11 window, Light/Dark `DiffPalette`, `WorkspaceView` tabs (`Cmd+T`/`Cmd+W`), `WelcomeView` pickers + drag-drop.
- [ ] **Task 3.3 — `om-app` File Compare Controller:** `FileCompareState`, debounced background diff worker with `GenerationId` stale-result drop + unit tests.
- [ ] **Task 3.4 — `om-app` Virtualized Dual-Pane View:** Compact top toolbar, synchronized virtual scroll, line numbers, ghost rows, layered line + intra-line + syntax render.
- [ ] **Task 3.5 — `om-app` Center Bezier Gutter & Minimap:** GPU Bezier hunk connectors, inline `→`/`←` merge buttons, left Location Minimap with click/drag scrub, `Alt+Arrow` shortcuts.
- [ ] **Task 3.6 — `om-app` Live Editing, Search & Save:** Caret/selection/input routing to `TextDocument`, 150ms debounced live re-diff, `Cmd+Z/Shift+Z`, `Cmd+F` search bar, `Cmd+S` atomic save + dirty close prompt.

## Phase 4: macOS MVP GUI — Folder Compare, Git & Packaging
- [ ] **Task 4.1 — `om-app` Virtualized Folder Tree-Table:** Streaming `FolderCompareState`, expand/collapse flattened virtual rows, sort, filter pills, search, progress bar + Cancel.
- [ ] **Task 4.2 — `om-app` Folder↔File Integration & Sync UI:** Double-click/Enter opens File tab, save event refreshes Folder row status, context menu + confirmation dialog for overwrite/Trash.
- [ ] **Task 4.3 — Settings, `git difftool` & macOS `.app`:** `config.toml` persistence, `Cmd+,` Preferences + copyable `git difftool` setup, clean CLI exit codes, `scripts/bundle_macos.sh` + `Info.plist`.
