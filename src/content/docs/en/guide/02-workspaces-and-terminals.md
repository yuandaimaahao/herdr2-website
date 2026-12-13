---
title: "02. Workspaces, Terminals & R&D Panels"
description: "Master Space/Tab/Split layouts, side-by-side live terminal & structured chat, persistent Ghostty real terminals, one-click VS Code jumps, and the 5+1 right-hand R&D panels (Files, Changes, Checkpoints, Sessions, and multi-machine Tasks/Cron)."
---
> This chapter explains how to organize multi-project parallel development with the **Space → Tab → Split** hierarchy, master Ghostty real terminals and `h2` background hosting, and get the most out of the **5 right-hand R&D panels (`Files` · `Changes` · `Checkpoints` · `Sessions` · `Tasks`)** and bottom-left **Flash Notes**.

---

## 1. Three-Level Hierarchy: Spaces, Tabs & Splits

Herdr2 organizes your daily engineering context into three clean layers:

| Level | Responsibility | Naming Rule | Typical Usage |
| --- | --- | --- | --- |
| **Space (Workspace)** | Maps to a project repo or service directory (bound to local, WSL2, or SSH host) | Automatically syncs the first terminal's repo/directory name until renamed with `Shift+F2`; auto-closes when its last active workspace agent closes or moves to Trash | `order-service`, `ubuntu-wsl/core`, `prod-server/api` |
| **Tab** | A subtask context within a Space | Numbered `1, 2, ...` by default; press `F2` to rename | `dev-shell`, `tests`, `refactor-agent` |
| **Split (Pane)** | Side-by-side or stacked view cards inside a Tab | Freely mixes real terminals, ACP chats, and Mod panels | Edit code / run a server on the left; run tests or tail logs on the right |

### 1.1 Splitting & Rearranging Panes

In any Tab, press **`Ctrl+Shift+O`** to split right or **`Ctrl+Shift+E`** to split down. Each Split pane has its own card header (showing the shell/program name, working directory, Git status, and quick actions like `+ Sub-Agent` / `Polish` / `Predict`), and you can drag the header handle to swap positions or merge panes.

![Side-by-side split terminals in action](/images/docs/04-split-terminals.png)

:::tip
Look at the `dev-shell` tab in the screenshot above: once split, the tab automatically displays a `Merged 2` badge indicating it holds 2 concurrent panes. Whenever you need to expand one pane to full screen to read long logs, press **`Ctrl+Shift+Z`** to zoom-focus it, and press it again to restore the split layout.
:::

### 1.2 Essential Shortcuts Cheat Sheet

| Action | Default Shortcut (Linux/Windows) | Command (`herdr2 do`) |
| --- | --- | --- |
| New Space / Switch to Space 1–9 | `Ctrl+Shift+N` / `Alt+1..9` | `space.new` / `space.select` |
| Rename current Space | `Shift+F2` | `space.rename` |
| New Tab / Close Tab | `Ctrl+Shift+T` / `Ctrl+Shift+W` | `tab.new` / `tab.close` |
| Switch to Tab 1–9 / Previous & Next Tab | `Ctrl+1..9` / `Alt+[`, `Alt+]` | `tab.select` / `tab.prev`, `tab.next` |
| Rename current Tab | `F2` | `tab.rename` |
| Split Right / Split Down | `Ctrl+Shift+O` / `Ctrl+Shift+E` | `pane.split` |
| Move focus between panes | `Alt+H/J/K/L` or `Alt+Arrow Keys` | `pane.go` |
| Swap with adjacent pane | `Alt+Shift+H/J/K/L` | `pane.swap` |
| Zoom / Unzoom current pane | `Ctrl+Shift+Z` | `pane.zoom` |
| Close current pane | `Ctrl+Shift+X` | `pane.close` |
| Terminal Search / Copy / Paste | `Ctrl+Shift+F` / `Ctrl+Shift+C` / `Ctrl+Shift+V` | `terminal.search` / `copy` / `paste` |
| AI Prompt Polish / Undo Polish | `Ctrl+Alt+P` / `Ctrl+Alt+U` (`Cmd` on macOS) | `prompt.polish` / `prompt.polish_undo` |
| Contextual Prompt Prediction / Draft Completion | `Ctrl+Alt+G` (`Cmd+Alt+G` on macOS) | `prompt.predict` |
| Toggle Interactive Mermaid Diagram Preview | `Ctrl+Shift+M` (Files panel / ACP & CLI Peek) | — |
| Collapse / Expand left sidebar | `Ctrl+Shift+B` | `layout.toggle` (`sidebar`) |
| Command Palette / Settings / Keybindings Help | `Ctrl+Shift+P` / `Ctrl+,` / `Ctrl+Shift+/` | `app.palette` / `app.settings` / `app.help` |

:::note
Every shortcut can be customized visually under **Settings → Shortcuts**, or by editing `~/.config/herdr2-app/keys.json` directly (`$HERDR2_APP_HOME/keys.json`, hot-reloads immediately upon saving).
:::

---

## 2. Ghostty Real Terminals & `h2` Background Hosting

Every terminal pane in the desktop app is a real PTY session (`t1`, `t2`, ...) hosted by `h2` and GPU-rendered via the built-in **`libghostty-vt`** engine:
- Full support for 24-bit TrueColor, modern shell prompts (Starship / Oh My Zsh), Vim / Neovim, tmux / htop, and clipboard image paste (`Ctrl+V` on a remote terminal automatically uploads the clipboard image as a temporary remote file).
- Whenever an active terminal or agent address appears in terminal output (such as `a1`, `t2`, or `devbox/a3`), **`Ctrl+Click`** (`Cmd+Click` on macOS) to **Peek** at that session in-place.

### Side-by-Side Live Terminal & Structured Chat

Hover over a terminal pane's title bar and click **Side-by-Side**, or right-click the pane and choose **Terminal & Chat Side-by-Side**. The left side shows the live interactive PTY terminal, while the right side shows the structured conversation for that exact same session—letting you answer interactive CLI prompts on the left while reading formatted replies and drafting input on the right. When a plain shell has no structured transcript, the right half displays a terminal snapshot.

Drag the center divider to resize widths, or double-click it to restore equal widths. Click **Terminal** or **Chat View** in the header to return to a single view, or trigger split mode programmatically via `herdr2 do terminal.view --view split`. Headless ACP sessions do not allocate a PTY, so they present the structured chat view only.

### Controlling Background Terminals & Running Commands with `h2` CLI

In addition to typing directly in the desktop app, you or your AI agents can execute non-agent commands or control open PTY terminals via the `h2` CLI (note: `h2 run` is dedicated to launching headless ACP agents `a*`):

```bash
# Run a one-shot non-agent command directly (captures exact stdout/stderr and exit code)
h2 exec --cwd /path/to/repo -- cargo test --locked

# Open a persistent PTY terminal tab in the desktop window for a long-running server (or run inside an existing terminal)
herdr2 do tab.new '{"name":"dev-server","argv":["npm","run","dev"]}'

# List all terminals (t*) and agents (a*)
h2 ls

# Send text or named keystrokes (e.g., enter / ctrl+c) to a specific terminal
h2 send t1 "git status -s"
h2 keys t1 ctrl+c

# Read a snapshot of the terminal screen or scrollback history
h2 read t1

# Attach live to a background terminal; press Ctrl-\ then d (Ctrl-\ d) to detach without terminating the process
h2 attach t1

# Terminate a terminal and any subagents it spawned
h2 kill t1
```

When a terminal or agent is marked `keep` (panes opened from the desktop app default to `keep: true`), Herdr2 preserves its address and workspace ownership across daemon restarts. Under the hood, **memory-aware progressive LRU idle parking (`kept/idle.rs`)** keeps idle CLI terminals and ACP sessions warm in RAM with zero reload latency whenever host available memory is abundant—parking idle sessions in strict LRU order (unmounted background sessions first) only when RAM drops below the comfortable reserve, with instant restore from the Recycle Bin or Feishu `/agents`.

---

## 3. Right-Hand "Files" Panel: Syntax-Highlighted Editing, Inline Annotations & Markdown / Mermaid Split View

Pinned side by side in the top-right corner of the main window are **5 workspace R&D panel toggles** (`Files` · `Changes` · `Checkpoints` · `Sessions` · `Tasks`, plus a 6th read-only **`Side-chat`** panel summoned from any session header; see [Chapter 04](/en/guide/04-handoff-checkpoints-and-ai/) for Checkpoints and Side-chat).

Click **Files** in the top-right corner to slide open the project file browser and editor for the active Space:

![Right-hand Files panel with syntax-highlighted preview](/images/docs/05-files-panel.png)

Key capabilities:
- **Native Channel-FS live directory tree + full file management**: Powered by native `fs.stat`, `fs.list`, `fs.read_bytes`, `fs.write_bytes`, and `fs.watch_next` RPCs on each core, **local, WSL2, and remote SSH Linux workspaces all get identical millisecond-level live file-tree/diff watching and streaming image/file previews with zero cross-OS path translation**. Modified and added files display `M` / `A` Git status badges directly in the tree. Right-click actions and commands let you **create files (`files.new_file`)**, **create folders (`files.new_folder`)**, **rename (`files.rename`)**, **delete (`files.delete`)**, **open in default external app (`files.open_external`)**, and **reveal in system file manager (`files.reveal`)** right inside the tree.
- **`gpui-kit` syntax-highlighted editing & inline expandable review cards**: Clicking a file path link inside a terminal or chat (e.g., `src/pricing.py:22`), or running `herdr2 do files.open '{"path":"...","line":22}'`, jumps straight to and highlights the target line. While reviewing code, attach comments to any line—the editor renders **gutter markers and inline expandable review cards**, letting you batch multiple review comments and send them to the active agent in one click (`agent.send_review`) for targeted fixes.
- **One-click jump to VS Code & external editors (`herdr2-vscode` companion extension)**: Click the topbar `</>` button or right-click any Space or file and select **Open in VS Code** (`space.open_vscode` / `files.open_vscode`) to jump directly into VS Code, Cursor, Windsurf, or Trae across Local, WSL (with dynamic WSL distro resolution and Windows editor fallbacks), and Remote-SSH workspaces. With the companion `herdr2-vscode` extension installed, you also get the live `refs/herdr2/...` checkpoint timeline, multi-file diffs, single-file restore, per-thread line-level review delivery straight to the active Herdr2 agent, and Core AI commit message generation inside your editor.
- **Markdown left/right split view (bidirectional vertical scroll sync) & interactive Mermaid diagrams**: Opening `.md` documents supports **side-by-side source and rendered preview with bidirectional vertical scroll sync**, built-in math formula typesetting, and an **interactive Mermaid diagram renderer**—diagrams support zoom in/out, one-click preview/source toggle, a bottom horizontal scrollbar, and click-and-drag panning.
  > **Pro tip**: The exact same interactive Mermaid diagram viewer is built into **ACP chats and structured CLI `Peek` views**—press **`Ctrl+Shift+M`** on any reply containing flowcharts or sequence diagrams to toggle interactive diagram preview in-place!

---

## 4. Right-Hand "Changes" Panel: Live Git Diff, AI Commits & Full Paginated Git Log

Click **Changes** in the top-right corner to inspect workspace modifications and commit history in the current Git repository:

![Right-hand Changes panel with live Git Diff](/images/docs/06-changes-panel.png)

Key capabilities:
- **File-level summary & dual Diff views**: The header shows the active branch and HEAD commit (e.g., `main 8021761`), grouping changed files under Staged / Unstaged / Untracked with `+N / -M` stats, and a top-right toggle switches between **`Unified`** and **`Split`** diff modes.
- **Line-level review feedback**: Annotate specific lines right inside the diff view and feed structured review feedback (file path + line numbers + comment) directly to the collaborating agent.
- **Bottom commit box + AI-generated commit messages**: No need to switch back to a terminal to type `git commit -m`. Enter a commit message directly—or click **AI Generate** to let Global Core AI draft a clean commit message from the actual diff—then click **Commit**.
- **Full paginated Git Log history**: Integrated at the bottom of the panel is a Git commit history list—**drag the divider upward to resize its height freely**, paginate through older commits, and inspect **full untruncated multi-line commit messages** without ever typing `git log`.

---

## 5. Right-Hand "Sessions" Panel: Cross-CLI Historical Session Aggregation & One-Click Resume

Used Claude Code, Codex, Antigravity, and ZCode in the same repo over the past week, and want to pick up an earlier module discussion where you left off?

Click **Sessions** in the top-right corner (available anytime from both CLI Agent tabs and regular Shell tabs):
- **Full cross-tool scan (`--agent all`)**: Automatically scans and aggregates historical conversation sessions across **every locally installed CLI Agent** for the active workspace directory, sorted newest-first with tool badges, summaries, and turn counts.
- **Structured preview & one-click Resume**: Click any historical entry to expand a structured conversation preview; once you confirm it's the session you want, resume it seamlessly in either the **current pane** or a **new pane** with full-permission flags.

The corresponding `h2 session` CLI commands are equally handy for quick terminal lookups:

```bash
# List historical sessions and resume commands across all installed CLI Agents in a repo
h2 session ls --cwd /path/to/repo

# Filter by CLI type and read the structured transcript of a specific historical session
h2 session ls --cwd /path/to/repo --agent claude
h2 session read <session_id> --cwd /path/to/repo --agent claude
```

---

## 6. Right-Hand "Tasks" Panel: Manual & Natural-Language Scheduled Orchestration (`h2 cron`)

Click **Tasks** in the top-right corner (backed by the built-in `cron` Mod and `h2 cron` / `h2_cron` MCP) to turn recurring code audits, daily regression checks, dependency scans, or backlog items into schedulable engineering tasks:

- **Manual tasks + natural-language / Cron scheduled tasks**:
  - Create **manual tasks** you trigger on demand, or enter **English/Chinese natural-language schedules** (such as `'every monday 9am'`, `'weekdays 9:30'`, `'every 30m'`, `'in 10m'`, `'每天早上9点'`) or standard 5-field Cron expressions (`'0 9 * * *'`);
  - Click **AI Optimize** (or run `h2 cron optimize-schedule`) to have Core AI validate and normalize your natural-language schedule and timezone rules.
- **`#1` unique short IDs, multi-machine aggregation & workspace grouping**:
  - The desktop Tasks panel **aggregates scheduled jobs and run history across all connected machines** by default (supporting `<machine>/#1` cross-device references, `--on` / `--device` execution targeting, or `--here` for local-only queries) and groups tasks by open Space, while Run History displays live **Run Target** status badges you can click to jump straight to the target session;
  - Every task gets a concise unique short ID (`#1`, `#2`, ...) and can target either a headless ACP agent (`--kind acp`, unattended auto-approval by default or policy-governed) or an interactive CLI (`--kind cli`), with options to reuse a warm session (`--reuse-session`), carry forward the previous run's output (`--continuity`), or chain upstream task outputs (`--context-from`);
  - Unless session retention is enabled, ephemeral idle target sessions spawned per run are **automatically closed and cleaned up** during archive pruning so zombie sessions never pile up in your sidebar.
- **Full Markdown report archiving, automatic IM notifications & run-history Trash**: Configure `--notify-im <account>` (with `--notify-im-peer` and `--notify-im-on <always|failure|off>`) to push post-run results automatically via Feishu or other IM bots (Cron jobs on WSL2 and remote SSH servers route notifications directly up `CoreMux` `$/im_uplink` to your host IM daemon). Every execution record and full Markdown report is archived automatically, and historical runs can be moved to **Trash**, restored anytime, or permanently purged.

```bash
# Create a scheduled task that runs a headless ACP audit at 9:30 AM on weekdays and notifies Feishu
h2 cron create "weekdays 9:30" "Check yesterday's commits for concurrency regressions and output a briefing" \
  --name daily-audit --kind acp --agent claude --cwd /path/to/repo \
  --notify-im feishu --notify-im-on always

# List tasks and scheduler status, or trigger #1 immediately by short ID
h2 cron ls
h2 cron run "#1"

# Inspect recent execution history, read archived reports, or view run-history Trash
h2 cron runs
h2 cron output "#1"
h2 cron runs --trash
```

---

## 7. Flash Notes: Flash Note Groups, Trash & One-Click "Convert to Task"

Thought of an edge case, a missing test, or a refactoring idea mid-debugging while your hands are full with another issue?

Check **Flash Notes** in the bottom-left corner:
1. **Flash Note Groups & persistence**: Click `+` to jot down quick ideas, organize notes into multiple **Flash Note Groups** by module or sprint, and recover accidentally deleted notes anytime from the built-in **Trash**.
2. **AI Polish & instant dispatch**: Whenever an agent frees up, click **AI Polish** to expand a one-line note into a clear engineering instruction, then dispatch it to any online agent in one click.
3. **One-click "Convert to Task"**: If a Flash Note belongs on a schedule or will be run repeatedly, click **Convert to Task** right on the note (preserving target machine routing) to turn it into a manual task in the right-hand **Tasks** panel—ready to run anytime or attach a recurring schedule.

---

**Previous**: [← 01. Installation, Quick Start & UI Tour](/en/guide/01-getting-started/) | **Next**: [03. Headless ACP Agents, Permission Control & Pair Sub-Agents →](/en/guide/03-headless-acp-agents/)
