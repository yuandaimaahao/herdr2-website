---
title: "Usage Guide and Coexistence with Original Herdr"
description: "Zero-conflict coexistence strategy with original Herdr, environment variable isolation, daily workflows, Pair Mode, Cron, Feishu IM bots, and configuration reference."
---

**Herdr2** is an AI coding workbench and multi-agent orchestration foundation built on a **hybrid dual-plane architecture ("real workspace terminals + headless background ACP agents")**, consisting of:
- **`h2` / `herdr2` (Core daemon & CLI, 150 OpenRPC methods)**: Simultaneously manages interactive human workspace terminals (`t1`, `t2`, ...), background headless ACP agents (`a1`, `a2`, ...), `/pair` 1-to-1 isolated-worktree Master/Sub-Agent & Reviewer pairing, multi-machine scheduled tasks (`cron`), standalone persistent Feishu/Lark and multi-platform IM bots (`h2 im daemon`), native Channel-FS (`fs.*`), hidden Git Ref checkpoints, Global Core AI, and the Drove DAG orchestration engine;
- **`Herdr2` (`herdr2` / `herdr2-app` desktop client, 111 window commands)**: A native multi-Space, Tab, and Split-pane desktop client powered by GPUI, `libghostty-vt`, and `CoreMux` peer direct connect, supporting side-by-side terminal + structured chat, one-click `herdr2-vscode` jumps, 29 hot-reloading JS Mods, 3 Frame screens, and the right-hand 5+1 R&D panel suite.

---

## 1. What Problem Herdr2 Solves: Hybrid Architecture Design

Original Herdr placed both human workspaces and spawned sub-agents inside PTY/ConPTY sessions: whenever a primary agent fanned out sub-agents, it either flooded the UI with extra terminal panes or had to scrape terminal screen characters heuristically to guess sub-agent progress, permission blocks, and completion.

**Herdr2's solution splits responsibilities into two orthogonal channels**:

| Dimension | Human Workspace Terminal (`t1`, `t2`, ...) | Background Headless Agent (`a1`, `a2`, ...) |
|---|---|---|
| Launch mechanism | `Herdr2` UI (`New space` / `New tab` / `Split` / `+` menu `Terminal` or CLI tools), `terminal.run` | `h2 run`, `h2 pair bind`, built-in MCP tools `h2_run` / `h2_pair`, RPC `agent.run` |
| Underlying transport | Local PTY / Windows ConPTY + `holder` daemon + `libghostty-vt` | **Pure headless ACP (stdio JSON-RPC 2.0 / NDJSON)** |
| Child environment | Full terminal environment (`TERM=xterm-256color`, `COLORTERM=truecolor`, `TERM_PROGRAM=ghostty`, `H2_TERMINAL_ID`) | **Terminal-free environment (`ClientCapabilities { fs: false, terminal: false }`, strips `TERM*` and `H2_TERMINAL_*`, injects `H2_AGENT_ID`)** |
| Desktop presentation | Displayed directly as Space / Tab / Split panes, with in-place Prompt Polish (`Ctrl+Alt+P`) and Prediction popup (`Ctrl+Alt+G`) | **Runs silently under the left `Agents` tree by default; click to `Peek` structured chat or mount as a Tab/Split on demand** |
| Orchestration & collaboration | Humans work directly inside terminals or their CLIs (such as `claude`, `codex`, `agy`, `zcode`); CLIs use `$H2_TERMINAL_ID` to invoke `h2` / `h2 pair` | Serial Inbox queue + `--steer` preemption + permission & interactive question arbitration (`approve` / `deny` / `answer`) + 11-kind structured Transcript (`h2 read`) |

---

## 2. Zero-Conflict Coexistence Layout with Original Herdr

Herdr2 and original Herdr (`herdr-app` + `hc`) use completely isolated executable names, config directories, state paths, sockets/pipes, environment variables, and Start Menu entries so both can run side by side indefinitely:

| Component | Platform | Original Herdr | Herdr2 (This Project) |
|---|---|---|---|
| Core runtime CLI | Linux / macOS / WSL2 | `~/.local/bin/hc` (`herdr-core`) | `~/.local/bin/h2` (`herdr2`) |
| Core runtime CLI | Windows | `%LOCALAPPDATA%\Programs\herdr-core\hc.exe` | `%LOCALAPPDATA%\Programs\h2\h2.exe` (with `herdr2-core.exe` & `conpty/`) |
| Core state directory | Linux / Windows | `~/.local/state/herdr-core/` | `~/.local/state/herdr2/` / `%LOCALAPPDATA%\herdr2\` |
| Core config & templates | Linux / Windows | `~/.config/herdr/` | `~/.config/herdr2/` (Windows: `%APPDATA%\herdr2\`) |
| Core env var prefix | All platforms | `HC_*` (`HC_AGENT_ID` / `HC_TERMINAL_ID`) | `H2_*` (`H2_AGENT_ID` / `H2_TERMINAL_ID` / `H2_SESSION` / `H2_SOCKET`) |
| Desktop binary | Windows / Linux | `herdr-app.exe` / `herdr-app` | `herdr2.exe` (with `herdr2-app.exe`) / `herdr2` |
| Desktop install directory | Windows | `%LOCALAPPDATA%\Programs\herdr-app\` | `%LOCALAPPDATA%\Programs\herdr2\` |
| Desktop config home | Linux / Windows | `~/.config/herdr-app` (`HERDR_APP_HOME`) | `~/.config/herdr2-app` (`HERDR2_APP_HOME`) |
| Control socket / doc key | All platforms | `herdr-app.sock` / `"herdr-app"` | `herdr2-app.sock` / `"herdr2-app"` |
| Windows title & shortcut | Windows | `"Herdr"` / `Herdr.lnk` | `"Herdr2"` / `Herdr2.lnk` |

---

## 3. Desktop Workbench (`Herdr2` GUI & Control CLI)

### 3.1 Opening Terminals, Interactive Agents & Right-Hand 5+1 Panels

Launch `herdr2` (or click **Herdr2** in the Windows Start Menu):

- **New Space / New Tab / Split Pane**: Starts your local shell in a real PTY/ConPTY by default (interactive shell on Linux/macOS, `powershell.exe` on Windows), rendered by `libghostty-vt` and managed by `holder`. The top Tab Bar supports horizontal drag reordering and scroll-wheel switching; closing the desktop window leaves terminals alive in the background, and reopening reattaches seamlessly.
- **`+` Menu (`new-menu`) & Agent Management (`Settings → Agents & ACP`)**:
  - Click **`Terminal`**: Opens a new real terminal tab in the active Space;
  - Click any installed tool under **`Start an agent`** (from `defaults/programs.json`, covering Claude Code, Codex, Antigravity (`agy`), Grok, OpenCode, Copilot, Kimi, Qwen, Pi, Hermes, DeepSeek Harness (`dsh`), GLM, ZCode, TRAE CLI, Amp, Kiro, Qoder, Crush, etc.): launches the interactive CLI directly inside a real terminal tab with full-permission flags (on Windows, automatically wraps with `powershell.exe -ExecutionPolicy Bypass` so `.ps1` / `.cmd` shims launch reliably); individual entries can be overridden in `~/.config/herdr2-app/programs.json`;
  - Under **`Settings → Agents & ACP`**, filter by `All / Installed / Not Installed / Action Needed`, install CLIs in one click, complete `Sign In` authentication, install/upgrade managed ACP adapters under `~/.local/share/herdr2/adapters/`, or run **Fix with AI**.
- **Right-Hand 5+1 R&D Panels & Bottom-Left Flash Notes**:
  - Top-right toggles open **Files** (syntax-highlighted editing + inline expandable review cards, bidirectional scroll-synced Markdown split view, and interactive Mermaid diagrams `Ctrl+Shift+M`), **Changes** (live Diff + AI-generated Commit + resizable paginated full Git Log), **Checkpoints** (hidden Git Ref per-turn diffs & rollback), **Sessions** (cross-CLI historical session aggregation & one-click resume), and **Tasks** (manual & natural-language/Cron scheduled orchestration), plus the read-only **Side-chat** panel summoned from any pane header;
  - Bottom-left **Flash Notes** supports **Flash Note Groups**, Trash recovery, AI Polish & dispatch, and one-click **Convert to Task**.
- **Bottom-Left `Agents` Status Panel (AI-First Arbitration & Quick Controls)**:
  - **Interactive CLI Agents (`t*`)**: Retains `OSC 7501` at top priority; when `7501` is absent, combines terminal activity with Core AI-first semantic arbitration to distinguish `blocked` (stabilized by `BlockedHold` against flicker) from `done`.
  - **ZCode CLI (`zcode`)**: Idempotently injects checkpoint hooks into `~/.zcode/cli/config.json` on first launch from Herdr2 so every turn records a hidden Git Ref checkpoint and rollbacks resume cleanly via `zcode --resume`.
  - **Headless ACP Agents (`a*` / `wsl/a*`) & Pair Sub-Agents**: Clicking a headless ACP row opens the structured conversation overlay (ACP Peek), rendering message bubbles, Copy buttons on all top-level and nested code blocks, collapsible reasoning and tool cards, interactive Mermaid diagrams (`Ctrl+Shift+M`), red permission approval cards, blue interactive question cards (`Asking "..."`), and a bottom composer bar with the simultaneous 3-card prediction banner, multi-line wrapped ghost text (`Ctrl+Alt+G` / `Tab`), and live model switching.
  - **Manual Status Calibration**: Click the status dot on the left of any Agent row (or use its context menu) to lock a manual status (`Idle` / `Working` / `Needs you` / `Done` / `Auto detect`); as soon as you perform the next substantive action in that session, it automatically unlocks back to `Auto detect`.

### 3.2 `herdr2` Window Control Commands (111 Total)

Remotely script or orchestrate an open `Herdr2` desktop window via the `herdr2` CLI:

```sh
herdr2 ls                     # List spaces, tabs, panes (t*), and headless_agents (a*) in the window
herdr2 status                 # Show current focus, layout, zoom level, and mod load errors
herdr2 commands               # List all 111 window commands (works without a running window)
herdr2 --skill                # Print the desktop control manual for AI agents

# Drive window actions remotely
herdr2 do space.new --name api --folder ~/repo/api
herdr2 do tab.new --name "shell"
herdr2 do tab.new --name "Claude Code" --argv '["claude", "--dangerously-skip-permissions"]'
herdr2 do pane.split --direction right
herdr2 do terminal.view --view split        # Show live terminal and structured chat side by side
herdr2 do terminal.peek --terminal wsl/a6   # Open the interactive ACP conversation & approval panel
herdr2 do agent.status --terminal wsl/t13 --status idle   # Manually override agent status (--status auto restores auto-detect)
herdr2 do app.language --language zh-CN                   # Switch desktop UI language live ("en" / "zh-CN")
herdr2 shot /tmp/herdr2.png   # Capture the current GPUI rendered window frame
```

---

## 4. Core `h2` CLI Workflows (Headless ACP, Pair Sub-Agents & Hybrid Terminal Control)

```mermaid
flowchart LR
    T["Workspace Terminal / Primary Session (t1 / a0)"] -->|"1. Spawn child agent or bind Pair sub-agent<br/>h2 run --bg / h2 pair dispatch"| A["ACP Agent (a1)<br/>No PTY / stdio NDJSON"]
    A -->|"2. Wait on status or read output<br/>h2 wait a1 / h2 read a1"| T
    A -->|"Suspended on permission or question<br/>status == blocked"| B{"Approve / Answer"}
    B -->|"h2 approve / deny / answer a1"| A
    T -->|"3. Follow up / steer / rollback<br/>h2 send --steer / h2 pair rollback"| A
```

### 4.1 Checking the Daemon, Injecting Skills & Full-Machine Upgrades

```sh
h2 --version
h2 server status
h2 server restart        # Restart the daemon while preserving kept terminal holders and --keep ACP sessions

# Inject all 5 built-in companion Skills (herdr2 / drove / drove-add / drove-setup / pair)
h2 skill install --all
h2 skill status

# Upgrade the local h2 core (automatically runs h2 skill sync afterward to update installed Skills)
h2 update

h2 ls                    # Hybrid tree view showing live ACP Agents (a*) and Terminals (t*)
h2 ls --all --json       # JSON output including finished entries and remote machine states
h2 events                # Subscribe to real-time lifecycle and structured transcript/status events (NDJSON)
```

### 4.2 Spawning Headless ACP Agents (`h2 run`) & Managed Adapters (`h2 adapter`)

Ships with **16 built-in `--agent` presets** (`BUILTIN_PRESETS`):

- `claude` (Claude Code)
- `codex` (OpenAI Codex)
- `agy` / `antigravity` (Antigravity, accelerated by background `WarmPool` cold-start pre-warming)
- `cursor` / `cursor-agent` (Cursor Agent)
- `grok` (Grok CLI)
- `opencode` (OpenCode)
- `copilot` (GitHub Copilot CLI)
- `kimi` (Kimi CLI)
- `qwen` (Qwen Code)
- `pi` (Pi Agent)
- `hermes` (Hermes)
- `dsh` (DeepSeek Harness)
- `glm` (GLM Agent)
- `zcode` (ZCode)
- `trae` (TRAE CLI)
- `qodercn` / `qoder-cn` (Qoder CN, `qoderclicn`)

```sh
# Inspect and automatically install/update managed ACP adapters (stored under ~/.local/share/herdr2/adapters/)
h2 adapter status
h2 adapter install --detected
h2 adapter update

# 1) Run in the foreground and wait for the first turn (opens no terminal pane)
h2 run --agent claude --cwd /path/to/repo --prompt "Analyze Cargo.toml dependency issues without modifying files"

# 2) Launch in the background and start a task (recommended for multi-agent orchestration)
h2 run --bg --name reviewer --cwd /path/to/repo --agent codex \
  --prompt "Review error handling in src/main.rs and send back a summary"

# 3) Launch a custom terminal-free ACP adapter command or from ~/.config/herdr2/templates/*.md templates
h2 run --bg --name custom -- python3 ./my_acp_agent.py
h2 templates
h2 run --bg --name audit security-review "Focus on the auth module"
```

### 4.3 Queued Sending, Preemptive Steering (`--steer`), Permission Approvals & Interactive Answers (`answer`)

```sh
# Queue sending & preemptive steering (--steer)
h2 send reviewer "Also check whether tests/ is missing assertions"
h2 send reviewer --steer "Stop! Requirements changed—preserve backward compatibility with legacy interfaces"

# Inspect transcript and detailed status
h2 read reviewer                # Full structured conversation transcript
h2 read reviewer --last         # Only the final reply from the latest turn
h2 get reviewer                 # Status, turn count, queued_count, pending_permission, and pending_question

# Permission approvals & interactive question answers (when status == blocked)
h2 approve reviewer
h2 approve reviewer --option allow_once
h2 deny reviewer
h2 answer reviewer --answer "Keep legacy fields backward-compatible"
h2 answer reviewer --cancel

# Hot-switch model, reasoning effort, Fast mode, and permission mode live
h2 config reviewer --id model --value gpt-5.4
h2 config reviewer --id reasoning_effort --value high
h2 config reviewer --id fast-mode --bool true
h2 config reviewer --id mode --value dangerously-skip-permissions
```

### 4.4 Pair Mode 1-to-1 Master/Sub-Agent Collaboration (`/pair` / `h2 pair`)

Bind a dedicated headless ACP sub-agent (`a*`, default) or background PTY CLI sub-agent (`t*`, `--cli`) to a primary CLI (`claude`, `codex`, `antigravity`, `zcode`, `dsh-tui`) or headless ACP session, with no hard execution timeout while active:

```sh
# Bind a headless ACP sub-agent (with optional independent Reviewer) or background CLI sub-agent (--cli)
h2 pair bind --agent codex --fast true --reviewer claude
h2 pair bind --agent claude --cli
h2 pair status --compact

# Delegate coding tasks (isolated worktree, pinned candidate commit, disposable-checkout --verify & optional review)
h2 pair dispatch --compact "Add concurrent rate-limiter unit tests and fix boundary overflow" \
  --files src/rate_limit.rs,tests/rate_limit_test.rs \
  --check "cargo check --tests" \
  --verify "cargo test rate_limit" \
  --strict-files

# Snapshot live worktree edits, inspect pinned candidate diff, explicitly merge, preview rollback, or unbind
h2 pair diff --live
h2 pair diff
h2 pair merge --candidate <CANDIDATE_SHA>
h2 pair steer "Use atomic counters instead of a mutex"
h2 pair rollback --dry-run
h2 pair unbind
```

### 4.5 CLI Operations on Workspace PTY Terminals (`t*`), Historical Sessions & Scheduled Tasks

```sh
# PTY terminal interaction (press Ctrl-\ then d to detach after attaching)
h2 read t1 --lines 40
h2 send t1 "cargo test --locked"
h2 keys t1 ctrl+c
h2 attach t1
h2 put t1 ./artifact.png

# Browse historical workspace sessions across installed CLI Agents and generate full-permission resume commands
h2 session ls --cwd /path/to/repo
h2 session read <session_id> --cwd /path/to/repo --agent claude

# Natural-language / Cron scheduled tasks and AI schedule optimization
h2 cron optimize-schedule "every weekday at 9:30am"
h2 cron create "weekdays 9:30" "Run regression checks and summarize anomalies" --name morning-check --agent claude --cwd /repo
h2 cron ls
h2 cron run "#1"
```

---

## 5. Built-In MCP, Feishu IM Bots & Cross-Machine Federation

### 5.1 Auto-Injected `h2 mcp` Toolset (11 + 3 Tools)

By default (`inject_mcp = true`), `h2` automatically injects the standard **11-tool** `herdr2` MCP server into regular ACP sessions (while specialized Workers spawned by Drove automatically switch to the `drove-worker` profile, injecting only **3 tools**: `drove_finish`, `drove_ask`, and `drove_context`):

| MCP Tool Name | Purpose | Equivalent CLI |
|---|---|---|
| `h2_run` | Spawn a headless ACP sub-agent | `h2 run` |
| `h2_send` | Send a message to a target agent or terminal (supports `steer` preemption) | `h2 send` |
| `h2_wait` | Wait on a target agent/terminal or child state transitions (`children: "any" \| "all"`) | `h2 wait` |
| `h2_read` | Read structured agent replies (with turn-range slicing) or terminal screen output | `h2 read` |
| `h2_handoff` | Handoff, fork (with optional Worktree), open a side-chat, or forward context across sessions | `h2 handoff` |
| `h2_ls` | List active and historical Agents and Terminals | `h2 ls` |
| `h2_approve` | Approve a pending permission request on a `blocked` sub-agent | `h2 approve` |
| `h2_deny` | Deny a pending permission request on a `blocked` sub-agent | `h2 deny` |
| `h2_answer` | Answer or cancel an interactive question on a `blocked` sub-agent | `h2 answer` |
| `h2_cron` | Create, query, trigger, or manage scheduled and manual Agent tasks | `h2 cron` |
| `h2_pair` | Manage 1-to-1 Pair sub-agent binding, dispatch, diff review, and rollback | `h2 pair` |

### 5.2 Standalone Feishu / Lark & IM Bot Gateway (`Settings → IM Bots` / `h2 im`)

Desktop **Settings → IM Bots** offers **one-step Feishu / Lark QR-code app creation**, powered by the standalone persistent **`h2 im daemon`** connected across local, WSL2, and SSH cores via `CoreMux` (surviving core restarts without dropping WebSocket connections, reconciling in-flight streaming cards from `im.inflight.json`, and routing WSL/SSH `im.*` calls over `$/im_uplink`). Supports a fixed 5-field reply header (with working path), Card 2.0 approval and question cards, `/agents` with Recycle Bin restore, `/use <id>`, `@a1 <msg>`, `/send <id> <msg>`, `/new <prompt> [@workspace|/path] [#preset]`, `/diff`, and `/stop`:

```sh
h2 im add feishu --name work-bot
h2 im login work-bot       # Scan with Feishu on your phone to create & connect the bot in one step
h2 im status
h2 im send "Build passed!" # Proactively push a message (routes over $/im_uplink from WSL/SSH)
h2 im restart              # Restart the standalone IM gateway daemon cleanly
h2 im allowlist work-bot
```

### 5.3 Non-Agent Utilities & Cross-Machine SSH Federation

```sh
# 1) Run a one-shot non-agent command directly (captures exact stdout/stderr and exit code)
h2 exec --cwd /repo -- cargo test --locked

# 2) Atomic file read, write, and exact text replacement
h2 file read src/main.rs --offset 1 --limit 80
echo "hello" | h2 file write /tmp/note.txt
h2 file edit src/config.toml --old 'ask' --new 'approve-reads'

# 3) Cross-machine SSH federation
h2 machine add zzh@gpu-server --name gpu
h2 run --on gpu --bg --name trainer --agent claude --prompt "Run a baseline evaluation"
h2 ls
h2 send gpu/trainer "Check GPU memory usage"
```

---

## 6. Configuration File Reference

### 6.1 Core Runtime Config `~/.config/herdr2/config.toml` (Windows: `%APPDATA%\herdr2\config.toml`)

```toml
# Default permission policy for ACP sub-agents: approve-reads (default) | approve-all | deny-all | ask
default_permissions = "approve-reads"

# Automatically inject the built-in `h2 mcp` server into ACP sessions (default: true)
inject_mcp = true

# Enable parent-child status notifications and <h2> envelopes (default: true)
notes = true

# Quiet delay before pasting into a parent PTY (default: 3s) and draft backoff (default: 60s)
notes_quiet = 3.0
draft_wait = 60.0

# Default single check-in timeout for `h2 wait` in seconds (default: 180)
wait_timeout = 180.0

# Override or add custom ACP agent preset commands
[agents]
claude = ["claude-agent-acp"]
my-local-agent = ["python3", "/opt/agents/my_acp.py", "--stdio"]
```

### 6.2 Desktop Client Config `~/.config/herdr2-app/settings.json`

`Herdr2` desktop settings are maintained jointly by the UI and config file (modifications hot-reload automatically):

```json
{
  "language": "zh-CN",
  "zoom": 1.2,
  "font_ligatures": false,
  "terminal_line_height": 1.0,
  "terminal_cell_width": 1.0,
  "terminal_scroll_speed": 1.0,
  "minimum_contrast": 1.0,
  "telemetry": false,
  "sounds": {
    "enabled": true
  }
}
```
