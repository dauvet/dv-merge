# DVMerge

A high-performance, cross-platform WinMerge alternative written in Rust (macOS MVP first, Windows parity next).

## Quick Start

```bash
# Verify workspace compilation
cargo check --workspace

# Run formatting, lints, and tests (mandatory gate after every micro-task)
cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace
```

## AI Coding Agent Workflow

This repository uses a modular plan pack so AI coding agents stay focused with minimal context drift:
- `AGENTS.md` — Hard engineering rules, workspace DAG, performance invariants, and verification gates.
- `docs/01-architecture.md` — Tech stack, core data contracts, and performance pillars (attach for Phases 0–2).
- `docs/02-ui-ux-spec.md` — macOS-first UI/UX specification, theme palette, and shortcuts (attach for Phases 3–4).
- `docs/03-roadmap.md` — Living 20-task MVP checklist (update `[x]` after each passing task).
