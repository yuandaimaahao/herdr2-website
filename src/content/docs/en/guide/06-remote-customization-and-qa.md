---
title: "06. Remote Hosts, Feishu IM Bots, Deep Customization & Automated QA"
description: "Native Feishu / Lark IM bot bridging (h2 im QR-code setup & mobile control), SSH multi-machine federation & parallel upgrades, three built-in layouts with 29 hot-reloading Mods, and the isolated sandbox automated QA framework."
---
> This chapter is for power users bringing Herdr2 into heavy production workflows: how to federate remote servers and WSL into a single desktop window over SSH with one-click parallel upgrades, how to scan a QR code to connect a **Feishu / Lark bot** for mobile control on the go, how to hot-customize themes, layouts, and Mod panels, and how to run zero-pollution automated regression checks with the built-in sandboxed QA framework.

---

## 1. Multiple Machines, One Unified Window (SSH Remote Hosts & Unified Upgrades)

If you write frontend code on your laptop, run heavy builds on a Linux build server, or run containers inside WSL, the traditional workflow forces you to juggle fragile SSH windows that drop whenever your connection blips.

Herdr2 lets you attach any SSH-accessible host directly into your local desktop window:
- Each remote host runs its own independent `h2` daemon—**even if your laptop sleeps, loses Wi-Fi, or restarts the desktop app, remote terminals and ACP agents keep running uninterrupted on the server**.
- Upon reconnecting, workspaces, split panes, scrollback history, and running agent states automatically resynchronize.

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

### 1.2 One-Click Parallel Local + SSH Upgrades & Automatic Skill Sync

When a new release ships, you don't have to SSH into each machine and upgrade manually:
- **Top-right one-click parallel upgrade**: Clicking the **Update** button in the top-right corner of the desktop window upgrades the `h2` daemon and desktop client across your local machine and all connected SSH remote hosts **in parallel in one click** (with zero interruption to running background terminals and agents). On restricted networks or custom environments, you can also pick **AI Update** (choosing your preferred agent, model, and thinking effort to complete and troubleshoot the upgrade automatically).
- **Automatic Skill synchronization**: Whether you update via desktop OTA or run `h2 update` (or `h2 machine update <name>`) from the CLI, Herdr2 automatically invokes `h2 skill sync` afterward so companion Skills injected across all local coding assistants stay synchronized with the latest release.

---

## 2. Feishu / Lark Bot Remote Bridging (Settings → IM Bots / `h2 im`)

Stepped away for a meeting, commuting, or out grabbing lunch when an agent on your dev workstation pauses on a permission prompt, asks a clarifying question, or finishes a run and awaits your next task?

Open **`Settings → IM Bots`**—Herdr2 includes zero-friction native **Feishu / Lark bot bridging**:

### 2.1 Why Zero Setup Friction?
- **📱 Scan QR Code to Create the App in One Step**: Click **📱 Scan QR to Create App** in Settings (or run `h2 im login <id>`), scan with Feishu on your phone, and Herdr2 automatically creates the bot app and binds credentials—no manual webhook URLs or callback plumbing required.
- **Official WebSocket Long Connection—No Public IP or Tunnel Needed**: Connects outbound over Feishu's official WebSocket long-connection channel, so corporate intranet workstations, home NAS boxes, and laptops communicate bidirectionally without opening any public ports, domains, or reverse tunnels.
- **Card 2.0 Interactive Approval & Question Cards**:
  - When a background agent blocks on a tool permission check, Feishu receives an interactive approval card—tap once on your phone to approve or deny;
  - When an ACP session raises an interactive question (`elicitation.form`), your phone receives an interactive question card directly;
  - Supports real-time streaming message updates, automatic decoding and upload of inline `data:` images in agent replies, and **automatic allowlisting of the first DM sender** (manage additional senders anytime in Settings or via `h2 im allowlist`).

### 2.2 High-Frequency Mobile Feishu Commands

Send any of these commands directly inside your Feishu chat with your Herdr2 bot to stay in full control on the go:

| Feishu Command | What It Does |
| --- | --- |
| `/sessions` | List all active terminals (`t*`) and headless ACP agents (`a*`) along with their live status |
| `/use <id>` | Bind the chat's default target to a session (e.g., `/use a1`) so plain text messages go straight to it |
| `@a1 <message>` or `/send <id> <message>` | Send a one-off instruction to a specific session without changing your default bound session |
| `/new <prompt> [@workspace\|/path] [#preset]` | Spawn a brand-new headless ACP agent in a target Space right from your phone (e.g., `/new Debug unit test regression @order-service #codex`) |
| `/diff` | View live Git change stats and patch summary for the currently bound session's repository |
| `/stop` | Immediately interrupt the active turn on the currently bound session |

### 2.3 `h2 im` CLI Management (Multi-Platform Support)

Alongside the desktop UI's streamlined Feishu QR onboarding, the underlying `h2 im` CLI supports managing `feishu`, `wechat`, `qq`, and `telegram` bot accounts:

```bash
h2 im status                    # Inspect online status and bound sessions for all IM bots
h2 im add feishu --name my-bot  # Create a new Feishu bot configuration slot
h2 im login my-bot              # Launch the Feishu QR-code one-click app creation & authorization flow
h2 im allowlist my-bot          # View or manage the sender allowlist permitted to control the bot
h2 im test my-bot               # Send a connectivity test message to the most recent peer chat
h2 im logs my-bot               # View recent IM bridge diagnostic logs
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
# List all 108 supported desktop commands and their argument schemas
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

If you are extending Herdr2, building custom Mods, or validating end-to-end regressions before submitting a PR, the repository includes a **fully isolated automated testing and regression QA framework** (`qa/` + `scripts/qa/`, with a living catalog covering **20 core features / 98 tiered test cases**).

### Why "Zero Pollution"?

Every sandbox test runs through `scripts/qa/sandbox.sh`, creating completely isolated `H2_SESSION`, `XDG_CONFIG_HOME`, `XDG_STATE_HOME`, and `HERDR2_APP_HOME` directories under `/var/tmp/herdr2-qa-<name>`, alongside a dedicated `Xvfb` virtual display and randomized `H2_DROVE_PORT`, while actively scrubbing host environment variables. **It will never interfere with your live Herdr2 window or active `h2` sessions.**

### Common QA Commands Quick Reference

```bash
# 1. Catalog drift and contract sync check (ensures full coverage across 130 Core OpenRPC methods, 108 App commands, and 29 built-in Mods + 3 Frame screens)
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
