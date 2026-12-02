# 02 — DVMerge UI/UX Specification (macOS MVP First)

## 1. Design Direction
Modern native macOS aesthetic (inspired by Zed / Kaleidoscope) preserving WinMerge's high-efficiency spatial workflow.
- **Themes:** Auto-sync System Light & Dark modes with a colorblind-safe Diff Palette (high contrast between line-level wash and stronger intra-line highlight).
- **Workspace:** Multi-tab window (`Welcome`, `FileCompare`, `FolderCompare`), tab dirty indicator (`●`), close confirmation on dirty tabs.

## 2. Screen 1: Welcome / Open Compare
- Two drop zones / file-or-folder picker panels (`Left` and `Right`), Swap button, Recent Pairs list (max 10 from `config.toml`), and primary `Compare` button.
- Drag-and-drop from Finder onto Left/Right zones.

## 3. Screen 2: File Compare (4-Zone Layout)
1. **Top Action & Breadcrumb Bar (height <= 40px):**
   - Left/Right file paths (click to copy or Reveal in Finder).
   - Status badges: `N diffs | UTF-8 | LF` (plus subtle warning banner if `LargeReadOnly` or `Binary`).
   - Quick buttons: `Prev Diff`, `Next Diff`, `Copy Right`, `Copy Left`, `Ignore Whitespace`, `Ignore EOL`, `Swap`, `Save`.
2. **Location Pane / Minimap (far-left vertical strip, 28–34px wide):**
   - Proportional full-file map of all changed hunks colored by `HunkKind`.
   - Translucent viewport box; click or drag to scrub scroll smoothly.
3. **Dual-Pane Synchronized Editor + Center Bridge:**
   - **Left & Right Panes:** Synchronized vertical & horizontal scrolling, 1-indexed original line numbers (blank on ghost rows), diagonal/muted fill on ghost rows, layered rendering (line bg → intra-line highlight → Tree-sitter syntax text).
   - **Center Gutter (36–44px wide):** GPU-painted smooth Bezier connector bands linking Left/Right spans of visible hunks + inline hover merge arrows (`→` / `←`) aligned to hunk top.
4. **Floating Search Bar (`Cmd+F`):**
   - Case toggle, match counter (`3 / 14`), `Enter` / `Shift+Enter` navigation, `Esc` dismiss.

## 4. Screen 3: Folder Compare
- **Toolbar:** Compare method selector (`Quick`, `Fast Content`, `Full Text`), Status filter pills (`All | Different | Left Only | Right Only | Identical`), instant search input, live scan progress bar + `Cancel` button.
- **Virtualized Tree-Table:** Columns `Name | Status | Left Size/Date | Right Size/Date | Ext`. Sortable headers, keyboard navigation (`Up`/`Down`, `Right` expand, `Left` collapse, `Enter` or double-click opens `FileCompare` tab).
- **Live Sync Back:** Saving a file in a `FileCompare` tab automatically re-verifies that relative path in any open `FolderCompare` tab and refreshes its status row.
- **Context Menu:** `Copy Left → Right`, `Copy Right → Left`, `Move Left to Trash`, `Move Right to Trash`, `Reveal in Finder`. Always confirm before overwrite or Trash.

## 5. Keyboard Shortcuts (macOS Primary → Windows Mapped in `om-platform`)
| Action | macOS (MVP) | Windows (v0.2) |
| :--- | :--- | :--- |
| New Tab / Close Tab | `Cmd+T` / `Cmd+W` | `Ctrl+T` / `Ctrl+W` |
| Open Picker | `Cmd+O` | `Ctrl+O` |
| Next / Prev Diff Hunk | `Alt+Down` / `Alt+Up` | `Alt+Down` / `Alt+Up` |
| Merge Left→Right / Right→Left | `Alt+Right` / `Alt+Left` | `Alt+Right` / `Alt+Left` |
| Find | `Cmd+F` | `Ctrl+F` |
| Undo / Redo | `Cmd+Z` / `Cmd+Shift+Z` | `Ctrl+Z` / `Ctrl+Y` |
| Save Active / Save Both | `Cmd+S` / `Cmd+Shift+S` | `Ctrl+S` / `Ctrl+Shift+S` |
| Preferences | `Cmd+,` | `Ctrl+,` |

## 6. GPUI Kit Patterns (Living Notes)
*Add brief, verified `gpui-kit` 0.11 snippets here during Phase 3–4 so future sessions never guess API signatures.*
