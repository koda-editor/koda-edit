<p align="center"><img src="packaging/icons/koda.svg" alt="Koda" width="96"></p>

# koda-edit

[![CI](https://github.com/koda-editor/koda-edit/actions/workflows/ci.yml/badge.svg)](https://github.com/koda-editor/koda-edit/actions/workflows/ci.yml)

**English** | [Português](README.pt-BR.md)

An open source text and code editor: extremely light, modular and *privacy-first*. It is written in Rust on top of a fast headless *Text Engine* (**`koda-text`**), with a native GPU frontend (**`koda`**) and a terminal frontend (**`koda-tui`**).

**Website:** [koda-editor.vercel.app](https://koda-editor.vercel.app)

---

## Try it

There is no installer yet. With Git and [Rust](https://rustup.rs):

```bash
git clone https://github.com/koda-editor/koda-edit
cd koda-edit
cargo run --release --locked -p koda-app --bin koda   # window
cargo run --release --locked -p koda-tui              # terminal
```

Shortcuts, editing, diffs, running code and extensions are covered in [docs/fluxos-do-editor.md](docs/fluxos-do-editor.md) (in Portuguese).

---

## Agents on the desktop

Agents are optional. To include them, build the window with `--features agents`:

```bash
cargo run --release --locked -p koda-app --bin koda --features agents
```

Open **AI** in the sidebar or press **Ctrl+Shift+I**. The [Koda Agents guide](docs/AGENTS-IA.md) (in Portuguese) explains how to set up a local model or an API, attach context and review changes. Opening the editor does not start inference or download weights.

## Customization

Everything below can be changed on the settings screen (the gear) and applies right away, with no restart. The same options live in `config.toml`:

```toml
[editor]
language = "auto"        # "auto" follows the system, or "pt-BR" / "en"

[tabs]
width = "fit"            # "fit" or "fixed"
close_button = "hover"   # "hover", "always" or "hidden"
highlight = "top"        # "top", "bottom" or "none"
icons = true
compact = false
```

- **Sidebar:** drag its edge to change the width. Dragging almost all the way closes the sidebar, and the same drag opens it again. Double-click the edge to go back to the default size.
- **Extensions (Ctrl+Shift+X):** lists the installed packages and tells you which external programs are missing. The **+** button installs a local folder that has a `plugin.toml`. Koda does not connect to an online store and does not run VS Code extensions.

## Validated Baseline

- **Peak Working Set:** **11.86 MiB** on **30 million lines (`915.53 MiB`)**;
- **Tier 2 open:** **1.91 ms** (on-demand positional I/O + incremental background indexing);
- **GPU and TUI rendering:** **0 allocations per frame** in steady state (`dhat_render_frame_zero_alloc` and `dhat_terminal_160x50_zero_alloc`);
- **Lean GPU pipeline:** exactly **2 instanced draw calls per frame** (`QuadInstance` 32 B + `GlyphInstance` 32 B) with no intermediate MSAA;
- **100% synchronous, headless core:** zero `tokio`/`smol`, zero `serde` in the core and zero `Box<dyn Trait>` on the hot path.

---

## Philosophy

- **Headless Engine First:** `koda-text` and `koda-core` are fully decoupled from UI, GPU, windows, TUI, LSP, Git, plugins and disk I/O.
- **Light and predictable:** cache locality, strict asymptotic complexity ($O(\log N)$ for editing, $O(\log N + W_{\text{viewport}})$ for 2D layout and $O(\log S + V_{\text{rows}})$ for multi-cursor rendering) and explicit control over allocations.
- **Memory safety without shortcuts:** no `mmap` exposed as `&[u8]` in the core, critical invariants checked by `const _: () = assert!(...)`, fail-closed *Workspace Trust* and AEAD-encrypted spill with an ephemeral key kept in RAM.
- **Privacy-First:** 100% local, zero telemetry, zero silent network calls and a strictly opt-in crash recovery WAL (`recovery.mode = "off"` by default).

---

## Workspace Architecture (16 Crates)

```text
koda-edit/
├── Cargo.toml                 # Workspace root (resolver = "3", Rust 1.90+, edition 2024)
├── AGENTS.md                  # Architecture governance, invariants and anti-patterns
├── README.md                  # Overview and architecture map (Portuguese version in README.pt-BR.md)
├── LICENSE                    # MPL-2.0
├── crates/
│   ├── koda-process/          # Process supervision (Unix PGID / Win Job Object), stderr drain, opt: jsonrpc stdio
│   ├── koda-text/             # Headless Text Engine: Dual-Tier B+ Tree, TextSummary (48 B), FilePiece (56 B),
│   │                          # MarkTree (SpanEntry 16 B), FoldMap (MergedFold 48 B), CoW History + AEAD Spill, DisplayMap
│   ├── koda-syntax/           # Incremental highlighting and folds via Tree-sitter >= 0.27.2 + libloading (6-layer guard)
│   ├── koda-lsp/              # Headless LSP 3.17/3.18 client on koda-process/jsonrpc and koda_lsp::Uri (no url crate)
│   ├── koda-plugin/           # Declarative extensions (toml-spanner), sandboxed Wasm (wasmi 2.0.3), stdio, CapabilityGuard, imara-diff
│   ├── koda-git/              # Fail-closed Git integration on koda-process + GitHunkIndex (16 B) + ephemeral LRU blame
│   ├── koda-core/             # Synchronous headless orchestrator: 6 sub-controllers + FrameScratch, chrome_layout, ScreenCell (24 B)
│   ├── koda-term/             # VT emulator (vte 0.15.0) + native PTY (rustix / Windows ConPTY) behind TermEngine
│   ├── koda-runtime/          # OS workers + monomorphized SessionDriver<H: UiHost> + reactive ClipboardPort + TrashAdapter/PluginEngineFactory
│   ├── koda-render/           # wgpu GPU backend (2 draw calls + SDF) and on-demand type stack (fontique/harfrust/skrifa/zeno/etagere)
│   ├── koda-app/              # Desktop executable (`koda`): winit, native clipboard (Win32/Wayland+X11/macOS), trash and wasmi
│   ├── koda-models/           # Optional (`agents`): model catalog, storage and blocking HTTP (`ureq`)
│   ├── koda-agent-tools/      # Optional (`agents`): workspace tools, hardened Git and explicit approval
│   ├── koda-agents/           # Optional (`agents`): agent sessions and workers
│   ├── koda-agent-ui/         # Optional (`agents`): panel state, no rendering
│   └── koda-tui/              # Terminal executable (`koda-tui`): termina 0.4.0, 24 B CellGrid, OSC 5522/52 (no trash/wasmi/wgpu)
└── docs/
    ├── architecture/          # ADRs (ADR-001 to ADR-014)
    ├── audits/                # Architecture audits and refactoring plans
    └── benchmarks/            # Baseline reports for each phase
```

---

## Technical Guarantees and Compile-Time Contracts

- **Memory budget checked at compile time (64-bit):**
  - `PieceSummary` = **40 B**, `TextSummary` = **48 B** (with `inline_bytes: u64`), `FilePiece` = **56 B**, `InternalNode` = **984 B** (`<= 1024 B`), `LeafNode` `<= 1088 B`;
  - `SpanEntry` = **16 B** (`MarkTree` with generational `MarkId` and `PluginLayerAllocator` on bits `8..=31`);
  - `MergedFold` = **48 B**, `GitHunk` = **16 B**, `TreeNode` = **48 B**, `ScreenCell` = **24 B** (`Copy`);
  - `QuadInstance` = **32 B** and `GlyphInstance` = **32 B**.
- **Unlimited history and data resilience:** `DeletedPayload::Inline` up to `64 KiB` / `SnapshotSlice` sharing 1 `Arc<BufferSnapshot>` per revision, automatic `apply_bulk_single_pass` (`H > 16`), encrypted spill (`lz4_flex >= 0.14.2` + `XChaCha20-Poly1305`, `64 KiB` frames, anti-`tmpfs` protection), Tier 2 promotion of `[untitled] > 64 MiB`, immutable rebind of `Arc<Tier2Storage>` and opt-in Crash-Recovery WAL (`off | keychain | local_0600`).
- **Two-Tier Clipboard:** $O(1)$ zero-copy internal capture and paste (`ClipboardPayload::SnapshotSlice`) + lazy/streaming native providers for each platform (`WM_RENDERFORMAT`, Wayland `ext-data-control-v1`/`wlr-data-control`, X11 `INCR`, macOS `NSPasteboardItemDataProvider`) and `DECRQM 5522` / OSC 5522 / OSC 52 in the terminal.
- **Daily Workflow (Phase 7):**
  - **Native Dialogs + Fallback:** safe STA `IFileOpenDialog`/`IFileSaveDialog` on Windows, `beginSheetModalForWindow:` on macOS, the D-Bus Portal in a worker (`3 s` timeout) on Linux and automatic fallback to `OverlayKind::PathPicker` (also the default in the TUI).
  - **Sessions (`KODASESS v1`) and Non-Destructive Reload:** a custom binary format protected by a `.lock` sidecar with an immutable inode (multi-window with `session_writer = false`), `FileFingerprint` (**112 B**) updated on `SaveCompleted` and Tier 1 reload (`<= 4 MiB`) through `imara-diff` as a reversible `ChangeSet`.
  - **Workspace-Wide Search and Replace:** traversal with `ignore` + `globset` + `regex-automata` without `mmap`, sequential `64 KiB` reads with OS hints and a NUL filter (`8 KiB`), compact structures (`SearchFileGroup` 32 B, `SearchMatchRow` 32 B, `SearchVisibleRow` 8 B) and safe *Replace All* (symlink resolution, POSIX permissions, EOL, pre-write `FileFingerprint`, `sync_data()` and Windows retry).
  - **Full CLI:** hand-written parser (no `clap`) with piped `stdin` (reopening `/dev/tty` / `CONIN$` + promotion of `> 64 MiB` to an encrypted Tier 2 `BackingStore`), `-g`/`--goto` and `--wait` without polluting the session.

---

## Architecture Documentation (ADRs)

The ADRs are written in Portuguese.

- [ADR-001](docs/architecture/ADR-001-text-engine-core.md) — Text Engine Core (`koda-text`)
- [ADR-002](docs/architecture/ADR-002-core-and-gpu-render.md) — Headless Core (`koda-core`) and GPU Rendering (`koda-render`)
- [ADR-003](docs/architecture/ADR-003-marks-search-syntax.md) — `MarkTree`, Dual-Tier Search and `koda-syntax`
- [ADR-004](docs/architecture/ADR-004-lsp-client-and-intelligence.md) — LSP Client (`koda-lsp`) and Code Intelligence
- [ADR-005](docs/architecture/ADR-005-plugin-ecosystem-and-formatting.md) — Plugin Ecosystem (`koda-plugin`) and Formatting
- [ADR-006](docs/architecture/ADR-006-git-folding-filetree.md) — Git Integration (`koda-git`), `FoldMap` and Virtualized Explorer
- [ADR-007](docs/architecture/ADR-007-lean-uri-and-dependency-hygiene.md) — `koda_lsp::Uri` and Dependency Hygiene
- [ADR-008](docs/architecture/ADR-008-tui-and-shared-runtime.md) — Shared Runtime (`koda-runtime`) and TUI Frontend (`koda-tui`)
- [ADR-009](docs/architecture/ADR-009-integrated-terminal-packaging-ci.md) — Integrated Terminal (`koda-term`), Packaging and Crash Reporter
- [ADR-010](docs/architecture/ADR-010-cow-history-aead-spill-and-wal.md) — Unlimited CoW History, AEAD Spill, `[untitled]` Promotion and Opt-in WAL
- [ADR-011](docs/architecture/ADR-011-two-tier-clipboard-and-delayed-rendering.md) — Two-Tier Clipboard, Delayed Rendering and Streaming
- [ADR-012](docs/architecture/ADR-012-modular-decomposition-and-session-driver.md) — Modular Decomposition, `SessionDriver<H: UiHost>`, `koda-process` and Cargo Hardening
- [ADR-013](docs/architecture/ADR-013-daily-workflow-dialogs-sessions-and-workspace-search.md) — Closing the Daily Workflow: Native Dialogs, Sessions (`KODASESS v1`), Global Search and CLI
- [ADR-014](docs/architecture/ADR-014-optional-koda-agents.md) — Optional Koda Agents, Render Isolation and Low-End Policy

See [AGENTS.md](AGENTS.md) (in Portuguese) for the full mandatory governance.

---

## Development and Validation

Requirements: Rust `1.90+` (edition `2024`).

```bash
cargo check --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo tree -p koda-tui
```

With the Agents panel, which CI does not build yet:

```bash
cargo clippy -p koda-app -p koda-render --features koda-app/agents --all-targets -- -D warnings
cargo test -p koda-app -p koda-render --features koda-app/agents
```

---

## Origin

This repository continues [`daniyusk/koda-edit`](https://github.com/daniyusk/koda-edit), with its full history. The PRs that were open there are already part of `main`: see [docs/origem-dos-prs.md](docs/origem-dos-prs.md) (in Portuguese). The project's page lives in [`koda-site`](https://github.com/koda-editor/koda-site).

---

## License

Distributed under the **MPL-2.0** license (Mozilla Public License 2.0). See [LICENSE](LICENSE) for details.
