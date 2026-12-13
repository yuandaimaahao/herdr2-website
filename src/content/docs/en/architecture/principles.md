---
title: "Herdr2 Architecture and Implementation Deep Dive"
description: "An in-depth engineering breakdown of Herdr2 v2.0.44's dual-plane hybrid runtime, CoreMux multi-endpoint direct connect & Channel-FS, binary multiplexing protocol, headless ACP engine, Pair isolated-candidate & reviewer collaboration, Core AI & standalone IM daemon."
---

This document provides a comprehensive engineering breakdown of **Herdr2** (top-level `crates/herdr-proto` + `herdr-core/crates/herdr2` + `herdr-app` + `herdr-vscode`, `v2.0.44`), covering its design decisions, Core dual-plane state machine, `CoreMux` multi-endpoint peer direct connect and native Channel-FS, headless ACP engine, Pair 1-to-1 isolated-worktree & independent-reviewer collaboration, Core AI and standalone IM gateway daemon, Ghostty/PTY desktop workspace rendering, and the Linux → Windows cross-compilation pipeline.

---

## 1. Overall Layered Architecture: Dual-Plane Isolation + CoreMux Peer Direct Connect

During Herdr2's architectural evolution, an early pure-headless prototype replaced the desktop UI entirely with fixed chat panels and removed interactive terminals—making it impossible to open a shell or run native CLIs directly inside a workspace. The finalized **Herdr2 Hybrid Dual-Plane Architecture** establishes two orthogonal execution planes inside a single daemon (**150 OpenRPC methods**) and native desktop client (**111 window commands, 29 built-in JS Mods, 3 Frame screens**), connected across local, WSL2, and SSH execution cores via shared **`crates/herdr-proto::mux::CoreMux`**:

1. **Human Workspace Plane (PTY/ConPTY + `libghostty-vt`)**: Serves interactive terminals, shells, and interactive coding CLIs (addressed as `t1`, `t2`, ...) running inside persistent `holder` subprocesses, while the desktop client performs hardware-accelerated text-grid rendering and full keyboard/mouse encoding via `ghostty-sys`.
2. **Background Headless Agent Plane (Headless ACP over stdio NDJSON)**: Serves autonomous collaborative agents for headless structured chats, `/pair` 1-to-1 sub-agents, scheduled tasks, and Drove fleet workers (addressed as `a1`, `a2`, ...). It allocates no PTY/ConPTY, injects zero `TERM*` variables, drives sessions over strongly typed JSON-RPC 2.0, and exposes a built-in MCP feedback loop.

![Herdr2 Overall Layered Architecture: Dual-Plane Hybrid Runtime](/images/docs/herdr2-architecture.svg)

---

## 2. Core Dual-Plane Runtime (`herdr-core/crates/herdr2`)

### 2.1 Unified Addressing Key and Separate Registries (`runtime.rs`, `runtime/pty.rs`)

To let a single state machine, wait queue, event subscription bus, parent-child notifier, checkpoint engine, and cross-machine federation layer operate uniformly without cross-contamination, Core enforces explicit type-level isolation:

- **`TargetKey::{Agent(u32), Terminal(u32)}` (`runtime.rs`)**: Parses `a*` and `t*` addresses as the unified index key across `waiting`, `notes`, notification queues, Pair bindings, and `die_with_parent` mappings.
- **Dual Registry Persistence**:
  - `State.reg` (`agents.json`) + `transcripts/<addr>.jsonl`: Persists all headless ACP agent records and structured conversation histories;
  - `State.pty_reg` (`terminals.json`) + `holder` process links (`Link`): Persists interactive workspace terminals, `screens` (server-side `ghostty_vt::Terminal` mirrors), and window state.
- **Strict API Separation, First-Party Metadata Enrichment & Channel-FS (150 OpenRPC methods total)**:
  - `api/pty.rs` serves `terminal.*`, `api/run.rs` and `api.rs` serve `agent.*`, `api/fs.rs` and `fs_watch.rs` serve native zero-path-translation `fs.{stat,list,read_bytes,write_bytes,watch_next}`, alongside domain namespaces for `checkpoint.*`, `session.*`, `cron.*`, `pair.*`, `adapter.*`, `skill.*`, `ai.*`, `im.*`, `drove.*`, `machine.*`, `events.*`, and `doc.*`;
  - `agent.list`, `terminal.list`, and `events.subscribe` enrich records directly on each core with resolved `agent_type`, `model`, and `effort` (`meta_enrich.rs`) without secondary client round-trips;
  - `kept/idle.rs` implements **memory-aware progressive LRU idle parking**: skipping reclamation completely while host available RAM exceeds the reserve so warm contexts stay ready, and parking idle sessions in strict LRU order only under memory pressure;
  - Neither registry allows claiming a `--name` alias currently held by a live (`is_live()`) entry in the other registry within the same session, keeping `h2 get <name>` and `h2 read <name>` unambiguous;
  - When `agent.{rm,read,send,interrupt,put}` encounters a unified CLI address, `resolve_any` inspects the `TargetKey` and routes accurately to the `agent` or `pty` branch, while `terminal.list` and `agent.list` remain strictly isolated and never leak into one another.

### 2.2 Binary Multiplexing Protocol and Flow Control (`wire.rs`, `viewers.rs`)

Clients connect to Core over a Unix Domain Socket (`$XDG_RUNTIME_DIR/herdr2/<session>.sock`), Windows Named Pipe, or SSH stdio. The handshake starts in plaintext NDJSON; once `"hello"` includes `framed: true` and Core confirms it (`server.rs`), the connection upgrades to a **9-byte little-endian binary framing protocol** (`wire::HEADER = 9`, `MAX_PAYLOAD = 16 MiB`):

```text
 0       1       2       3   4   5       6       7       8   9 ... 9+len
+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+-------+
|      channel (u32 LE)     | k |       len (u32 LE)        | payload   |
+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+-------+
                              ^
                              kind: 0=DATA, 1=CREDIT, 2=CLOSE, 3=RESIZE,
                                    4=FOCUS, 5=FACTS, 6=AUTOMATIC_INPUT
```

- **Channel `0` (JSON-RPC 2.0 Control Channel)**: Carries RPC requests and responses with a backlog ceiling of `MAX_CONTROL = 64 MiB`.
- **Channel `N > 0` (Event Streams and Live Terminal Screen Views)**:
  - `events.subscribe` allocates a dedicated channel broadcasting `agents` / `terminals` state snapshots and incremental deltas, ACP `transcript` entries, and `doc` update notifications, bounded in memory by a 256 KiB sliding credit window (`CREDIT`) and a `MAX_PENDING = 4 MiB` `missed` resync mechanism;
  - `terminal.attach` (used by both desktop panes and CLI `h2 attach`) uses an independent channel for bidirectional VT output snapshots/byte streams, viewport size changes (`RESIZE`), focus synchronization (`FOCUS`), theme/font metrics (`FACTS`), and automatic terminal response suppression (`AUTOMATIC_INPUT`). When multiple clients view the same terminal simultaneously, `foreground.rs` and `viewers.rs` arbitrate foreground dimensions so a smaller background window never steals viewport resolution.

### 2.3 Workspace PTY and Environment Setup (`api/pty.rs`, `holder.rs`, `runtime/pty.rs`)

Whenever the desktop client creates a Space, Tab, or Split:
1. `terminal_env` injects `H2_TERMINAL_ID=t*`, `H2_TERMINAL_SOCKET=<socket>`, an isolation scope token (`sweep::VAR`), and the initial working directory `PWD`.
2. `pty_child_env` strips `IDENTITY_VARS` (`H2_AGENT_ID`, `H2_AGENT_SOCKET`, `H2_TERMINAL_ID`, `H2_TERMINAL_SOCKET`), re-injects the terminal identity, and sets `TERM=xterm-256color`, `COLORTERM=truecolor`, and `TERM_PROGRAM=ghostty`.
3. A framed spawn request (`holder_proto::SPAWN`) instructs the resident `holder` subprocess to spawn a PTY/ConPTY (on Windows, backed by bundled `programs/h2/conpty/{conpty.dll, x64/OpenConsole.exe}`). All raw terminal output streams back into the server-side `ghostty_vt::Terminal` (parsing cursor, title, state, and snapshots) and fans out to all subscribed frontends.

### 2.4 Headless ACP Engine, 16-Preset Managed Adapters & Warm Pool (`acp/*`, `warm_pool.rs`, `adapter.rs`)

Invocations via `h2 run`, `h2_run` in `h2 mcp`, Pair sub-agents, or Drove Workers follow a completely independent ACP code path:

1. **16 Built-In Presets & Managed Adapter Registry**: `BUILTIN_PRESETS` ships with 16 presets—`claude`, `codex`, `agy` (alias `antigravity`), `cursor` (alias `cursor-agent`, with automatic `GLOBAL_AGENT_FORCE_GLOBAL_AGENT=false` proxy-hijack protection), `grok`, `opencode`, `copilot`, `kimi`, `qwen`, `pi`, `hermes`, `dsh`, `glm`, `zcode`, `trae`, and `qodercn` (alias `qoder-cn`, `qoderclicn --acp`). `h2 adapter` automatically downloads, installs, and upgrades managed adapters from the official ACP Registry under `~/.local/share/herdr2/adapters/`.
2. **Warm Standby Pool (`warm_pool.rs`)**: For adapters with heavier handshake or runtime cold-start latency (such as `agy`), the daemon maintains pre-handshaken standby child processes in the background so new ACP sessions and Pair sub-agent bindings claim warm instances immediately, dramatically reducing first-turn latency.
3. **Zero-Terminal Process Environment (`api/run.rs`)**: `child_env` strips any `TERMINAL_VARS` inherited from the host shell (`TERM`, `COLORTERM`, `TERM_PROGRAM`, `TERM_PROGRAM_VERSION`) along with `H2_TERMINAL_*`, retaining only `H2_AGENT_ID`, `H2_AGENT_SOCKET`, and `H2_SESSION`.
4. **Protocol Handshake Masking & Capability Negotiation (`acp/proto.rs`)**: Sends `InitializeParams::herdr2()`, explicitly declaring `ClientCapabilities::headless()` (`fs: { readTextFile: false, writeTextFile: false }`, `terminal: false`) and `session.configOptions.boolean: {}` for live negotiation of model, reasoning effort (`reasoning_effort` / `thought_level`), `fast-mode`, and session modes (preferring `session/set_config_option` and falling back to `session/set_model`).
5. **Three-Task Async Transport (`acp/transport.rs`)**: Uses asynchronous piped stdin/stdout/stderr with `HANDSHAKE_TIMEOUT = 30s`, retains the last `64` lines of `stderr` (up to `512` bytes per line) for precise handshake failure diagnostics, and binds a platform `AgentGuard` to prevent orphaned child processes.
6. **Dual-Profile Automatic Built-In MCP Injection (`acp/mod.rs`, `mcp.rs`)**: Injects the standard **11-tool** `herdr2` MCP by default (`h2_run`, `h2_send`, `h2_wait`, `h2_read`, `h2_handoff`, `h2_ls`, `h2_approve`, `h2_deny`, `h2_answer`, `h2_cron`, `h2_pair`), while Drove Worker sessions switch via `mcp_profile = "drove-worker"` to a minimal **3-tool** MCP (`drove_finish`, `drove_ask`, `drove_context`).

### 2.5 Serial Inbox, `--steer`, 11-Kind Strongly Typed Transcript & Permission / Question Arbitration

- **Serial Inbox State Machine (`acp/mod.rs`)**: Each ACP session uses a single actor to consume queued prompts (`QueuedPrompt`). Only one `session/prompt` runs at a time per session, eliminating concurrent out-of-order execution. On `--steer`, the new prompt jumps to the head of the queue and sends `SessionCommand::Steer` → ACP `session/cancel` to stop the active turn at a clean boundary before immediately popping and running the front item.
- **11-Kind Strongly Typed JSONL Transcript (`transcript.rs`)**: Defines `Entry::{User, Thought, Assistant, ToolCall, Plan, Permission, Error, Stderr, Checkpoint, Rewind, Handoff}` (bounded in memory by `MAX_ENTRIES = 2000` / `MAX_BYTES = 2 MiB` and persisted to disk as JSONL), pushed live over `events.subscribe`.
- **Permission & Interactive Question Arbitration (`permissions.rs`, `acp/mod.rs`)**:
  - `PermissionMode` supports `ApproveAll`, `ApproveReads` (approves read-only tools by default while suspending write/exec requests as `blocked` and exposing `PendingPermission` options to `approve` / `deny`), `DenyAll`, and `Ask`;
  - Natively suspends ACP `elicitation.form` interactive questions (`PendingQuestion`), rendering blue-bordered interactive question cards (`Asking "..."`) in Peek and accepting structured or plain-text answers via `h2 answer` / `h2_answer`.

### 2.6 Pair Mode Isolated-Candidate Collaboration, Independent Reviewer & Hybrid Trees (`pair/*`, `worktree/*`, `mcp.rs`, `notes.rs`)

- **Pair Mode 1-to-1 Master/Sub-Agent Engine (`pair/*` / `worktree/*` / `h2 pair` / `h2_pair`)**:
  - Binds a primary session (PTY terminals `t*` running `claude`, `codex`, `antigravity`, `cursor`, `qodercn`, `zcode`, `dsh-tui`, etc., or headless ACP sessions `a*`) to a dedicated **headless ACP sub-agent `a*` (default)** or **background PTY CLI sub-agent `t*` (`--kind cli` / `--cli`)**, plus an optional **independent read-only Reviewer (`--reviewer`, supporting `prompt` checks or Linux `bwrap` read-only mounted `restricted` ACP mode)**.
  - Always isolates worker edits inside a dedicated Git Worktree (or multi-repo AOSP Harness worktrees, reading review diffs directly from pinned candidate commits / manifest digests without writing local `.patch` files), inheriting workspace state via `herdr2.workspaceBase` (`auto` | `snapshot` | `head`) and refreshing warm sessions in place across tasks; runs independent `--verify <cmd>` inside a fresh disposable Git checkout (with 1-round `--auto-fix` retry and zero-test filter guards).
  - Supports current-round-only `--strict-files` revert, 2-round rework/review circuit breakers, Main takeover (`takeover` / `verify`) retaining live idle worker and reviewer sessions, explicit candidate integration (`merge --candidate` / `merged --commit` / `reject`), conflict-checked rollback previews (`rollback --dry-run` + `--expected-tree`), `--compact` context diet + `result --section`, and `plan`, `explore`, `inspect`, and `stats`.
- **Hybrid Parent-Child Trees & Notification Delivery (`notes.rs`)**:
  - Both `h2 mcp` and the `h2` CLI detect whether the caller is `a*` or `t*` via `client::agent_id().or_else(client::terminal_id)`;
  - `a*` → `a*`: Child state transitions queue directly into the parent agent's inbox wrapped in `<h2 from="...">` envelopes;
  - `t*` → `a*`: When a headless child agent spawned from a human workspace terminal blocks or exits, notifications safely write back to the parent terminal while respecting `notes_quiet` and `draft_wait` input-draft backoff (or immediately wake `h2 wait --children`). Closing `t*` automatically cleans up descendant sub-agents not marked `--outlive-parent`.

### 2.7 Global Core AI, Cron Scheduler, CoreMux & Standalone IM Gateway Daemon (`ai.rs`, `cron.rs`, `crates/herdr-proto/src/mux`, `im/*`)

- **Core AI Control Plane (`ai.rs`)**: Centrally powers low-latency prompt polishing (`polish_prompt`), contextual next-prompt prediction and draft completion (`predict_prompt`), AI-first semantic status arbitration for non-protocol CLI terminals, Git commit generation, handoff recommendation/distillation, natural-language checkpoint fault bisection (`checkpoint.bisect`), and Drove control-plane decisions; stores API keys separately in `0600` `ai.key` with outbound credential redaction and adaptive prefix KV-cache probing.
- **Multi-Machine Task Scheduler (`cron.rs`)**: Aggregates scheduled tasks and run histories across connected machines (`--on` / `--device`, `--here`), supporting manual tasks, English/Chinese natural-language schedules (with Core AI optimization), and 5-field Cron expressions under concise `#1` (`<machine>/#1`) short IDs with post-run IM notifications (`--notify-im`), archived Markdown outputs, a run-history Trash, and automatic cleanup of ephemeral idle target sessions.
- **Shared `CoreMux` & Standalone Persistent IM Gateway Daemon (`crates/herdr-proto/src/{endpoints.rs,mux/*}`, `im/{daemon.rs,uplink.rs,bridge/*}`)**:
  - Shares the user-level `endpoints.json` registry (migrated automatically from legacy `machines.json`) so `CoreMux` dials peer framed `h2 connect` lines directly to `local`, `wsl`, and `ssh` cores, transparently stripping/restoring `<endpoint>/` prefixes and merging `events.subscribe` streams;
  - `h2 im daemon` runs as an independent resident process on `im-daemon.sock` (with a 20s background supervisor, poke-on-connect wakeups, and mux connect retries) so Feishu/IM WebSocket connections survive `h2` core restarts without dropping turns, backed by `im.inflight.json` persisted streaming card recovery, `$/im_uplink` reverse-RPC routing, live PTY progress bridging & interactive terminal question parsing (`pty_transcript::question`), a fixed 5-field Feishu reply header, and `/agents` Recycle Bin inspection/restore.

---

## 3. Native Desktop Client (`herdr2` App / `herdr-app`) Implementation

### 3.1 `ghostty-sys` + GPUI Hardware-Accelerated Workspace & 29-Mod Hot-Reload Architecture

Maintaining full isolation from original Herdr, `herdr-app` builds a hot-reloading desktop workbench powered by GPUI and `gpui-kit` comprising **111 window commands**, **29 built-in JS Mods**, and **3 Frame screens** (`palette`, `settings`, `welcome`):

- **`crates/ghostty-sys`, `src/vt.rs` & Side-by-Side Terminal + Chat Split**: Statically links `libghostty-vt` with `bindgen`-generated FFI bindings. Each frontend `TerminalView` maintains a local `libghostty-vt` state machine synchronized with Core (consuming Channel N incremental screen bytes and resize feedback), while GPUI executes ligatures, adaptive color contrast (`minimum_contrast`), smooth scrolling, keyboard/mouse encoding, and **side-by-side live PTY terminal + structured chat** inside a single pane (`terminal.view --view split`).
- **Unified Entry Points & Full-Permission Launches (`defaults/mods/new-menu/main.js`, `defaults/programs.json`, `src/window.rs`)**: The `+` menu retains **`Terminal`** alongside automatic path discovery for preconfigured local CLIs. Built-in coding agents (`claude`, `codex`, `agy`, `cursor`, `grok`, `opencode`, `copilot`, `kimi`, `qwen`, `pi`, `hermes`, `dsh`, `glm`, `zcode`, `trae`, `qodercn`, etc.) launch with full-permission flags inside real PTYs via `Core::run` (`terminal.run`). On Windows, `-ExecutionPolicy Bypass` and improved Git Bash foreground detection ensure clean execution, while `window/term_retention.rs` preserves unparked PTY agent views across Space switches.
- **Dual-Channel `Agents` Sidebar, AI-First Status Arbitration & Peek Views**:
  1. **Dual Event Stream Consumption**: `EventLines` consumes both `"terminals"` and `"agents"` snapshots and incremental events from `events.subscribe`, normalizing cross-machine `parent` addresses uniformly.
  2. **AI-First `blocked` vs. `done` State Machine & `BlockedHold`**: Retains `OSC 7501` at top priority; for interactive CLI agents that do not emit `7501`, combines `TerminalView::inferred_agent_state` with Core AI tail-screen semantic classification to distinguish pending human confirmation (`blocked`) from turn completion (`done`), using `BlockedHold` to suppress redraw-induced red-badge flicker; manual status locks automatically unlock back to `Auto detect` upon the user's next substantive input action.
  3. **Headless ACP Integration & Structured Conversation Views**: `window.rs` routes headless `a*` addresses via `is_acp_addr`. `terminal.peek` opens a large frameless conversation overlay, while `terminal.keep` mounts it persistently into the Space's Tab/Split tree as `Content::Mod { mod: "peek", props: { acp: true, tab: true, terminal } }`. Driven by `herdr-app/defaults/mods/peek/{acp_model.js,predict_banner.js,main.js}`, it renders structured messages, Copy buttons on all top-level and nested Markdown code blocks, tool cards, interactive Mermaid diagrams (`Ctrl+Shift+M`), red permission approval cards, blue interactive question cards, the simultaneous 3-card prediction banner & multi-line wrapped ghost text (`Ctrl+Alt+G` / `Tab`), and the live bottom Model / Reasoning Effort / Fast / Permission switcher bar.
  4. **Native CLI In-Place Polish & Zero-Leakage Prediction Overlay**: Reads and replaces unsent drafts directly atop PTY terminals (`prompt.polish` / `prompt.polish_undo`) and intercepts keyboard focus for the `Prompt Predictions` overlay (`Tab`/`Enter` writes into the CLI input box without auto-submitting, leaking zero keystrokes to the underlying PTY).
  5. **Right-Hand 5+1 Workspace R&D Panels, Full Channel-FS & `herdr2-vscode` Companion**: Ships built-in `files` (backed by `remote_files.rs` over per-core `fs.*` byte pipes and `fs.watch_next` recursive watching, syntax-highlighted editor, inline review cards, synced Markdown split view, interactive Mermaid, and one-click VS Code / Cursor / Windsurf / Trae jump `space.open_vscode` / `files.open_vscode`), `changes` (live Diff, AI Commit, and resizable paginated full Git Log), `checkpoints`, `sessions` (cross-CLI historical session aggregation & one-click resume), `cron` (multi-machine aggregated & workspace-grouped `Tasks` panel), and `side-chat`, hiding dedicated Pair worker spaces and auto-closing empty workspaces when their last active agent closes (`space_close.rs`).
- **CoreMux Multi-Line Connection, Cross-Arch Parallel Upgrades & Shared Layout (`src/hc.rs`, `src/hc_mux.rs`, `src/control.rs`)**: Delegates client connectivity to `CoreMux` across local, WSL2, and SSH cores, persists the Space/Tab/Pane tree under Core document key `"herdr2-app"`, serves `herdr2 ls/status/do/shot` control requests over `$HERDR2_APP_HOME/herdr2-app.sock`, and performs per-endpoint `(os, arch)` cross-architecture parallel upgrades (including Windows Inno Setup installers, `AI Update`, and automatic `h2 skill sync`).

---

## 4. Key Engineering Breakthroughs in Linux → Windows Cross-Compilation

Herdr2 cross-compiles native Windows `x86_64-pc-windows-msvc` release packages—combining Rust, Direct3D 11, QuickJS, Zig, and `libghostty-vt` (mixed C/C++/Zig compilation)—directly on a Linux / WSL2 host:

1. **Explicit MSVC `--libc` Forwarding for Zig `translate-c`**:
   - Uses `cargo-xwin` to mount the MSVC CRT (`crt/include`, `crt/lib/x86_64`) and Windows SDK UCRT/UM (`sdk/include/ucrt`, `sdk/lib/{ucrt,um}/x86_64`) under `~/.cache/cargo-xwin/xwin/`.
   - Fixes upstream `vendor/ghostty/pkg/wuffs/build.zig` where `translate_c.init` did not forward `b.libc_file` to the `translate-c` child step—passing `.libc_file = if (b.libc_file) |p| .{ .direct = .{ .cwd_relative = p } } else .detect_darwin,` uniformly so `simdutf`, `highway`, `wuffs_c`, and `ghostty-vt` compile and link cleanly on the first pass under `-Dcpu=baseline`.
2. **GPUI Direct3D 11 Runtime HLSL Compilation (`vendor/gpui-pre-windows`)**:
   - Release builds bypass native Windows `fxc.exe` by injecting the `gpui_runtime_d3dcompile` cfg flag in `build.rs`; at startup, GPUI invokes the built-in Windows system component `D3DCompile` (`d3dcompiler_47.dll`, `D3DCOMPILE_OPTIMIZATION_LEVEL3`) in memory to compile embedded HLSL shaders on the fly.
3. **Bundled ConPTY Runtime & Process Guard**:
   - Bundles compatible `conpty.dll` and `x64/OpenConsole.exe` binaries under `Programs/h2/conpty/`, ensuring `powershell.exe` and other interactive terminals spawn reliably on Windows 10/11 regardless of the host ConPTY version while injecting `H2_TERMINAL_ID` into child processes.

---

## 5. Side-by-Side Isolation Matrix

| Isolation Boundary | Original Herdr | Herdr2 |
|---|---|---|
| Core binary & CLI name | `herdr-core` / `hc` | `herdr2` / `h2` (Windows includes `h2.exe` & `herdr2-core.exe`) |
| Desktop binary & window title | `herdr-app` / `"Herdr"` | `herdr2` (includes `herdr2-app.exe`) / `"Herdr2"` |
| Core version negotiation prefix | `"hc "` | `"h2 "` |
| Core environment variable prefix | `HC_*` (`HC_SESSION`, `HC_AGENT_ID`, `HC_TERMINAL_ID`, `HC_SOCKET`) | `H2_*` (`H2_SESSION`, `H2_AGENT_ID`, `H2_TERMINAL_ID`, `H2_SOCKET`) |
| App environment variable prefix | `HERDR_APP_HOME`, `HERDR_TEST_WINDOW`, `HERDR_TELEMETRY` | `HERDR2_APP_HOME`, `HERDR2_TEST_WINDOW`, `HERDR2_APP_ID`, `HERDR2_TELEMETRY` |
| Local control socket | `~/.config/herdr-app/herdr-app.sock` | `~/.config/herdr2-app/herdr2-app.sock` |
| Core layout sync document key | `"herdr-app"` | `"herdr2-app"` |
| Core runtime state directory | `~/.local/state/herdr-core/` / `%LOCALAPPDATA%\herdr-core\` | `~/.local/state/herdr2/` / `%LOCALAPPDATA%\herdr2\` |
