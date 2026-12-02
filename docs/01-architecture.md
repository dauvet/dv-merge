# 01 — DVMerge Architecture & Core Contracts

## 1. Product Goal & Scope Tiers
Cross-platform WinMerge alternative written in Rust.
- **v0.1 (MVP — macOS First):** 2-way File Compare & Merge, live editing + Undo/Redo, Location Minimap, Center Bezier Gutter, 2-way Parallel Folder Compare + safe sync, Tree-sitter syntax highlighting (5 languages), CLI & `git difftool`, `.app` bundle.
- **v0.2 (Windows Parity & Power Features):** Windows Win32/DirectX parity, Bottom Detail Diff Pane, Moved-lines detection, Line Regex filters, Unified Patch export.
- **v1.0 (Full Parity):** 3-way Merge (`git mergetool`), CSV/Table Compare, Image Compare, Archive (ZIP/TAR) Compare.

## 2. Tech Stack (Pinned in Root `Cargo.toml`)
- **Diff Engine:** `imara-diff` 0.2 (Histogram default + Myers, linear space).
- **Text Buffer:** `ropey` 1.6 (`O(log N)` edits, `O(1)` CoW snapshots for background workers).
- **Encoding & Fast Scan:** `encoding_rs`, `memmap2`, `memchr`, `unicode-segmentation`.
- **Folder Engine:** `ignore` (parallel walker + `.gitignore`), `rayon`, `blake3`, `globset`, `regex`.
- **Syntax:** `tree-sitter` 0.25 + `tree-sitter-highlight` (Rust, JS, TS, Python, JSON).
- **GUI:** `gpui-kit` 0.11 (single unified crate; NO `tokio`).
- **Concurrency:** GPUI background executor + `rayon` + `crossbeam-channel` + `parking_lot` + `lru`.

## 3. Workspace Dependency DAG (Strict One-Way)
```text
om-app (CLI + GPUI Views + State)
 ├── om-merge    → om-diff, om-doc, om-core
 ├── om-diff     → om-doc, om-core
 ├── om-syntax   → om-doc, om-core
 ├── om-doc      → om-core
 ├── om-fs       → om-platform, om-core
 └── om-platform → om-core
```

## 4. Immutable Core Contracts (`om-core` & `om-diff`)
Keep these signatures stable across all phases:

```rust
pub struct DiffOptions {
    pub algorithm: DiffAlgorithm,          // Histogram | Myers
    pub ignore_whitespace: WhitespaceMode, // None | Trailing | ChangeAmount | All
    pub ignore_eol: bool,
    pub ignore_case: bool,
    pub ignore_blank_lines: bool,
}

pub struct DiffHunk {
    pub id: usize,
    pub kind: HunkKind,                    // Equal | Modified | Inserted | Deleted
    pub left_lines: Range<usize>,
    pub right_lines: Range<usize>,
    pub visual_rows: Range<usize>,         // Aligned rows including ghost lines
}

pub enum AlignedRow {
    Both { left: usize, right: usize, hunk_id: usize, changed: bool },
    LeftOnly { left: usize, hunk_id: usize },   // Right draws ghost row
    RightOnly { right: usize, hunk_id: usize }, // Left draws ghost row
}
```

## 5. Five Performance & Scale Pillars (Target: 60–120 FPS, < 16ms/frame)
1. **Strict Viewport Virtualization:** Render only `[first_visible - 20 .. last_visible + 20]` rows for both File Compare and Folder Compare.
2. **Two-Pass Lazy Diffing:**
   - Pass 1 (background): Line-level `imara-diff` on `Rope` snapshot → `AlignmentMap` with `O(log H)` binary search `row_at(visual_y)`.
   - Pass 2 (viewport on-demand): Word/char intra-line diff ONLY for visible modified line pairs, cached in `IntraLineCache` (`LruCache`, default 2048). Fallback to common-prefix/suffix for lines > 4096 bytes.
3. **Stale-Job Elimination:** Every edit/option change bumps `GenerationId` and trips previous `CancelFlag`. Drop background results if `result.gen_id != current_gen_id`. Debounce live typing by 150ms.
4. **Two-Phase Streaming Folder Compare:**
   - Phase 1: Parallel `ignore` walk emits tree structure immediately (Quick Size/Mtime).
   - Phase 2: `rayon` verifies pairs using 64 KiB chunked early-exit comparison; batches UI updates every ~50ms.
5. **Memory & Binary Guards:**
   - File > 50 MiB → `FileLoadMode::LargeReadOnly` (syntax & word-wrap disabled).
   - `0x00` byte in first 8 KiB (non-UTF16 BOM) → `FileLoadMode::Binary` (read-only banner).
   - Syntax highlighting auto-skips files > 2 MiB.
