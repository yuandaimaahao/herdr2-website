---
title: "06. Remote Hosts, Feishu IM Bots, Deep Customization & Automated QA"
description: "CoreMux Local/WSL/SSH peer-to-peer direct connect & native Channel-FS, standalone Feishu / Lark IM gateway daemon (h2 im daemon), VS Code companion extension jump, three built-in layouts with 29 hot-reloading Mods, and the 112-case isolated sandbox QA framework."
---
> This chapter is for power users bringing Herdr2 into heavy production workflows: how **CoreMux peer-to-peer direct connections and native Channel-FS** unify local, WSL2, and remote SSH servers inside a single desktop window with cross-arch parallel upgrades, how the **standalone persistent Feishu / Lark IM gateway daemon (`h2 im daemon`)** keeps mobile control online across core restarts, how to hot-customize themes, layouts, and Mod panels, and how to run zero-pollution automated regression checks with the built-in sandboxed QA framework.

---

## 1. Multi-Endpoint Peer-to-Peer Direct Connect (`CoreMux` + `endpoints.json` + Native Channel-FS)

If you write frontend code on a Windows/macOS laptop, run containers inside WSL2, and run heavy builds on a remote Linux server, traditional hub-and-spoke relays suffer from trimmed mirror metadata, missing remote file-tree watching, and cross-arch upgrade mismatches.

Herdr2 adopts a VS Code `Remote-SSH / Remote-WSL` style **`CoreMux` peer-to-peer direct-connect architecture**:
- **Shared Endpoint Registry (`endpoints.json`)**: Stored at `~/.config/herdr2/endpoints.json` (`%APPDATA%\herdr2\endpoints.json` on Windows, automatically migrated losslessly from legacy `machines.json` on first start), shared across `herdr-app`, `h2` CLI, and `h2 im daemon` for `local`, `wsl`, and `ssh` lines.
- **Single-hop direct pipes, zero mirror loss**: `CoreMux` maintains an independent framed `h2 connect` pipe to every enabled endpoint (15s heartbeat, exponential backoff reconnect, isolated 2.5s list fan-out timeouts), receiving first-party `agent_type`, `model`, `effort`, and `cwd` metadata directly from each core; an offline remote server never blocks local or WSL UI responsiveness.
- **Native Channel-FS (zero cross-OS path translation) & VS Code Companion**: Backed by per-core `fs.stat`, `fs.list`, `fs.read_bytes`, `fs.write_bytes`, and `fs.watch_next` RPCs, paths stay in the target OS's native format (`/home/...` on Linux, `D:\...` on Windows)—giving **WSL2 and remote SSH workspaces millisecond-level live file-tree/diff auto-refresh and streaming image previews identical to local folders**, plus one-click jumps to VS Code / Cursor / Windsurf / Trae via the `herdr2-vscode` workspace extension across Local, Remote-WSL (dynamic distro resolution), and Remote-SSH.
- **Sleep / close window without dropping runs**: Each remote and WSL endpoint runs its own persistent `h2` daemon; upon reconnecting, workspaces, split panes, scrollback history, and running agent states resynchronize automatically.

Press `Ctrl+,` and navigate to **Settings → Machines** (or click `+ Add Machine` at the bottom of the left sidebar):

![Settings -> Machines remote host management page](/images/docs/14-settings-machines.png)

### 1.1 Adding & Managing Remote Hosts via CLI

```bash
# Add an SSH remote host (auto-detects and guides remote h2 installation if needed)
h2 machine add buildbox user@192.168.1.50

# Check online status and versions for all configured machines
h2 machine ls

# Spawn a headless ACP agent directly on a remote host
h2 run --on buildbox --bg --cwd /data/aosp --agent claude --prompt "Analyze the build failure logs"

# Inspect and interact with remote sessions using unified <machine>/<address> addressing
h2 ls --on buildbox
h2 read buildbox/a1
h2 attach buildbox/t1
```

:::tip
Tabs and workspaces created on remote hosts are automatically grouped by machine in the left sidebar. Better yet, when you press `Ctrl+V` to paste a local screenshot inside a remote workspace, Herdr2 automatically syncs the image to a temporary file on the remote host and pastes its remote path straight into the terminal!
:::

### 1.2 Cross-Arch Multi-Endpoint Parallel Upgrades & Automatic Skill Sync

When a new release ships, you don't have to SSH into each machine and upgrade manually:
- **Per-endpoint `(os, arch)` parallel upgrades**: Clicking the **Update** button in the top-right corner of the desktop window (or running `h2 update`) iterates connected local, WSL2, and SSH endpoints in `endpoints.json`, pulling each node's matching `(os, arch)` release asset (e.g., Windows `x86_64`, WSL/SSH `linux-x86_64` or `linux-aarch64`) **in parallel in one click** (with zero interruption to running background terminals, agents, or the standalone `h2 im daemon`). On restricted networks, you can also pick **AI Update** to troubleshoot automatically.
- **Automatic Skill synchronization**: Whether you update via desktop OTA or run `h2 update` (or `h2 machine update <name>`) from the CLI, Herdr2 automatically invokes `h2 skill sync` afterward (skipping uninstalled coding tools) so companion Skills injected across all local coding assistants stay synchronized with the latest release.

---

## 2. Standalone Persistent Feishu / Lark IM Gateway Daemon (Settings → IM Bots / `h2 im`)

Stepped away for a meeting, commuting, or out grabbing lunch when an agent on your dev workstation pauses on a permission prompt, asks a clarifying question, or finishes a run and awaits your next task?

Open **`Settings → IM Bots`**—Herdr2 runs native **Feishu / Lark bot bridging** inside a **standalone persistent gateway daemon (`h2 im daemon`)**:

### 2.1 Zero Friction & Zero Dropped Replies
- **📱 Scan QR Code to Create the App in One Step**: Click **📱 Scan QR to Create App** in Settings (or run `h2 im login <id>`), scan with Feishu on your phone, and Herdr2 automatically creates the bot app and binds credentials—no manual webhook URLs or callback plumbing required.
- **Standalone `h2 im daemon` + 20s Supervisor & Persisted In-Flight Ledger (`im.inflight.json`)**: The IM gateway runs in its own resident `im-daemon.sock` process with a 20s background supervisor, poke-on-connect wakeups, and mux connect retries while cores are starting, connected to local, WSL2, and SSH cores via `CoreMux`—**restarting or updating any `h2` core (`h2 server restart` / `h2 update`) never drops Feishu WebSocket connections or in-flight streaming cards**; even across an explicit `h2 im restart`, unfinished streaming turns are reconciled automatically from `im.inflight.json`.
- **`$/im_uplink` Direct Reverse-RPC Uplink**: WSL2 and remote SSH servers need zero local Feishu credentials—calling `h2 im send`, MCP `im.send`, or Cron `--notify-im` on any endpoint routes directly back up the open `CoreMux` pipe to the host `h2 im daemon` with zero `WSLInterop` dependency.
- **Fixed 5-Field Feishu Reply Header + PTY Progress / Question Parsing & Card 2.0 Interactive Cards**:
  - Every Feishu streaming card and multi-chunk reply carries a fixed **5-field metadata header**: `🤖 Agent <addr> ｜ 类型 <type> ｜ 模型 <model> ｜ 思考强度 <effort> ｜ 工作路径 <cwd>`, with live PTY progress bridging;
  - Tool permission blocks, ACP `elicitation.form` questions, and interactive terminal prompts (`pty_transcript::question`) arrive on your phone as interactive Card 2.0 cards; supports bidirectional image/file transfers (including remote `@send_file` via native `fs.read_bytes` / `fs.write_bytes`) and automatic first-sender allowlisting.

### 2.2 High-Frequency Mobile Feishu Commands

Send any of these commands directly inside your Feishu chat with your Herdr2 bot to stay in full control on the go:

| Feishu Command | What It Does |
| --- | --- |
| `/agents` (or `/sessions`) | List all active terminals (`t*`) and headless ACP agents (`a*`) across local, WSL2, and SSH with **type, model, effort, and working path**, plus **Recycle Bin (Trash)** parked sessions ready for one-tap restore |
| `/use <id>` | Bind the chat's default target to a session (e.g., `/use a1` or `/use ubuntu-wsl/t2`; automatically wakes/restores trashed sessions) |
| `@a1 <message>` or `/send <id> <message>` | Send a one-off instruction to a specific session without changing your default bound session |
| `/new <prompt> [@workspace\|/path] [#preset]` | Spawn a brand-new agent in a target Space or directory right from your phone (e.g., `/new Debug unit test regression @order-service #codex`) |
| `/diff` | View live Git change stats and full patch attachment for the currently bound session's repository |
| `/stop` | Immediately interrupt the active turn on the currently bound session |

### 2.3 `h2 im` CLI Management (Outbound Send & Standalone Gateway Control)

Alongside the desktop UI's streamlined Feishu QR onboarding, the underlying `h2 im` CLI supports managing `feishu`, `wechat`, `qq`, and `telegram` bot accounts plus the standalone gateway daemon:

```bash
h2 im status                                    # Inspect online status and bound sessions for all IM bots
h2 im add feishu --name my-bot                  # Create a new Feishu bot configuration slot
h2 im login my-bot                              # Launch the Feishu QR-code one-click app creation & authorization flow
h2 im send "Build and regression suite passed!" # Proactively push a message via an online bot (routes over $/im_uplink from WSL/SSH)
h2 im restart                                   # Restart the standalone persistent h2 im daemon cleanly
h2 im allowlist my-bot add <open_id>            # Manage the sender allowlist permitted to control the bot
h2 im test my-bot                               # Send a connectivity test message to the most recent peer chat
h2 im logs --lines 100                          # View recent IM bridge diagnostic logs
```

---

## 3. Look & Feel, Three Built-In Layouts & Deep Customization

The Herdr2 desktop app follows a distinctive design philosophy: **the entire UI is a set of readable, cloneable local files with sub-second hot reload** (stored under `HERDR2_APP_HOME`, defaulting to `~/.config/herdr2-app` or your platform's config directory, shipping with **29 built-in JS Mods** and **3 Frame screens**: `palette`, `settings`, and `welcome`).

### 3.1 Out-of-the-Box Look & Layout Switching

Open **Settings → Look**:

![Settings -> Look and Layout configuration page](/images/docs/13-settings-look.png)

You can adjust the following live without restarting:
- **UI Language**: Switch between `English` and `简体中文` instantly.
- **Three Built-In Layouts** (also cyclable via `Ctrl+Shift+L`):
  1. **`Herdr2` (`main`)**: The default full-featured workbench (left Spaces / Agents / Flash Notes, center card splits, right `Files / Changes / Checkpoints / Sessions / Tasks` R&D panels + `Side-chat`).
  2. **`Terminals`**: Minimalist multi-terminal layout (tabs merged into the top bar to maximize terminal viewport area).
  3. **`Herdr 98` (`win98`)**: A retro desktop Easter-egg layout that doubles as a complete showcase of the Mod system's expressive power.
- **Right-Panel Toggles**: Choose which auxiliary panels (`Files`, `Changes`, `Checkpoints`, `Sessions`, `Tasks`) are enabled by default in workspaces.
- **Appearance Mode & Themes**: System / Light / Dark modes, plus multiple built-in color palettes and custom `themes/<name>.json` files.

### 3.2 Cloning Layouts & Writing Custom Mods (Hot Reload)

Herdr2's built-in layouts (`layouts/`) and panel modules (`mods/`) stay automatically updated across upgrades. When you want to tweak the structure or build your own custom sidebar panel (such as *"My Open PRs"* or *"Server GPU Monitor"*), **clone first, then edit**—your window hot-reloads within 1 second of saving:

```bash
# Clone the default layout into a personal layout and switch to it immediately
herdr2 do layout.clone '{"name":"main","as":"my-layout"}'

# Clone the built-in Files panel as a starting point for a custom Mod
herdr2 do mod.clone '{"name":"files","as":"my-files"}'

# Statically validate a custom Mod's initial descriptor and native element bindings
herdr2 check ~/.config/herdr2-app/mods/my-files

# Hot-reload all Mods without closing the window or interrupting any terminal
herdr2 do app.reload_mods
```

:::note
**Always-Available Escape Hatch: `Ctrl+Alt+Shift+Esc`**
No matter how badly a custom layout or keybinding edit breaks your UI, pressing `Ctrl+Alt+Shift+Esc` backs up the broken config files as `*.reset-<timestamp>` and immediately restores the default `main` layout. This shortcut cannot be overridden by any configuration.
:::

### 3.3 Programmatic Desktop Control (`herdr2 do` / `herdr2 shot`)

The Herdr2 desktop app exposes a complete local control CLI—ideal for scripting, demo recording, and UI debugging:

```bash
# List all 111 supported desktop commands and their argument schemas
herdr2 commands

# Inspect current window focus, workspaces, and tab state (JSON)
herdr2 status
herdr2 ls

# Execute any desktop command programmatically
herdr2 do app.language '{"language":"zh-CN"}'
herdr2 do files.open '{"path":"/path/to/file.py","line":42}'

# Capture a physical-pixel PNG screenshot of the window without screen-recording permissions
# (Every desktop screenshot in this guide was generated this way!)
herdr2 shot ./window-preview.png
```

---

## 4. Isolated Sandbox & Automated AI QA (Developer / Contributor Guide)

If you are extending Herdr2, building custom Mods, or validating end-to-end regressions before submitting a PR, the repository includes a **fully isolated automated testing and regression QA framework** (`qa/` + `scripts/qa/`, with a living catalog covering **22 core features / 112 tiered test cases** alongside `scripts/arch_guard.py` architecture ratchet checks).

### Why "Zero Pollution"?

Every sandbox test runs through `scripts/qa/sandbox.sh`, creating completely isolated `H2_SESSION`, `XDG_CONFIG_HOME`, `XDG_STATE_HOME`, and `HERDR2_APP_HOME` directories under `/var/tmp/herdr2-qa-<name>`, alongside a dedicated `Xvfb` virtual display and randomized `H2_DROVE_PORT`, while actively scrubbing host environment variables. **It will never interfere with your live Herdr2 window or active `h2` sessions.**

### Common QA Commands Quick Reference

```bash
# 1. Catalog drift and contract sync check (ensures full coverage across 150 Core OpenRPC methods, 111 App commands, and 29 built-in Mods + 3 Frame screens)
python3 scripts/qa/sync_check.py --drift

# 2. Run desktop frontend Mod unit tests (Bun)
cd herdr-app && bun test scripts/*.test.ts

# 3. Run the full tiered automated test suite in one command:
#    L0 (static checks & unit tests) + L1 (Core headless ACP / Pair / Cron / permissions / checkpoints / MCP / Drove)
#    + L2 (headless GPUI desktop live run & screenshots) + L3 (headless Chrome probes verifying Drove Web)
python3 scripts/qa/runner.py --tier L0,L1,L2,L3

# 4. Manually drive an isolated sandbox to reproduce an issue, capture screenshots, then clean up completely
HERDR2_QA_SANDBOX=my-repro bash scripts/qa/sandbox.sh app-up
HERDR2_QA_SANDBOX=my-repro bash scripts/qa/sandbox.sh app do app.settings '{"section":"drove"}'
HERDR2_QA_SANDBOX=my-repro bash scripts/qa/sandbox.sh app shot /tmp/repro.png
HERDR2_QA_SANDBOX=my-repro bash scripts/qa/sandbox.sh clean
```

Every `runner.py` invocation writes structured `results.json`, a human-readable `summary.md`, and real rendered `evidence/*.png` screenshots under `qa/reports/<timestamp>/`, making it easy for you or an AI agent to diff and pinpoint visual or interaction regressions.

---

## Closing

You have now covered the complete Herdr2 toolkit—from core terminal workspaces, the 5+1 right-hand R&D panels, headless ACP agents and `/pair` sub-agent collaboration, prompt polish & contextual prediction, and context handoff & Git checkpoints, all the way to Drove multi-agent DAG orchestration, SSH multi-machine federation, Feishu IM bot QR bridging, and deep customization.

Whenever you're unsure about a shortcut or command, press **`Ctrl+Shift+P`** to search the Command Palette, or run **`h2 --help`** and **`herdr2 commands`** in your terminal. Happy building!

---

**Previous**: [← 05. Drove Multi-Agent DAG Orchestration](/en/guide/05-drove-orchestration/) | [Back to Guide Home](/en/guide/)
