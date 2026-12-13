---
title: "Herdr2 User Guide"
description: "Complete illustrated user guide and learning roadmap for Herdr2's dual-plane workbench and multi-agent orchestration runtime."
---
Welcome to the **Herdr2** User Guide!

**Herdr2** is a **dual-plane workbench and agent orchestration runtime** built for modern AI-assisted software engineering. It unifies **real terminals (Ghostty/PTY)**, **headless structured ACP agents**, **`/pair` 1-to-1 Master/Sub-Agent collaboration**, **Git checkpoints & context handoffs**, **scheduled tasks & Feishu/Lark IM bridging**, and a **multi-agent DAG orchestration engine (Drove)** inside a single high-performance native window backed by a persistent daemon (`h2`).

:::tip
Every workflow in this guide has been reproduced in an isolated sandbox environment, and all screenshots are real captures from the Herdr2 desktop app (GPUI) and Drove Web.
:::

---

## Herdr2 at a Glance

- **Close the window, keep everything running**: Both terminals (`t*`) and agents (`a*`) are hosted inside the `h2` background daemon. Restarting the window, upgrading the UI, or even dropping an SSH connection will never interrupt running builds or agent sessions.
- **Terminals, side-by-side structured chats, and isolated Pair sub-agents—each at its best**: Use **Ghostty real terminals (`t*`)** when you want native TUI feel, interactive shells, or Claude Code / Codex / Antigravity / Cursor / Qoder CN / ZCode CLI (including **side-by-side live terminal + structured chat** in one pane); use **headless ACP agents (`a*`)** when you want structured conversations, inline approvals, and automation; and turn on **`/pair` 1-to-1 sub-agent pairing** (isolated Git worktree candidates, optional independent read-only Reviewer, Main takeover, and explicit candidate integration) whenever you want your main agent focused on architecture and review while delegating coding and unit-test fixes.
- **Global Core AI hub: "Prompt Polish" & "3-Card Contextual Prediction"**: A lightweight built-in global AI control plane powers **in-place terminal Prompt Polish (`Ctrl+Alt+P`)**, **3-card simultaneous Contextual Prompt Prediction & wrapped Ghost Text (`Ctrl+Alt+G`)**, accurate semantic CLI status arbitration, live diff commit message generation, handoff summaries, and fault bisection.
- **Portable context, reversible edits, and a complete R&D panel suite**: Cross-agent / cross-model **Handoff, Fork, Side-chat, and Send Context**, per-turn **Checkpoints** backed by hidden Git refs, and **5+1 right-hand R&D panels (`Files` · `Changes` · `Checkpoints` · `Sessions` · `Tasks` + `Side-chat`)**.
- **From solo operator to agent squad, peer-connected across Local/WSL/SSH to mobile Feishu**: Peer-to-peer **CoreMux** connects local, WSL2, and remote SSH cores directly (with zero-path-translation native Channel-FS); built-in single-daemon orchestrator **Drove** dispatches heterogeneous-review squads; and the standalone persistent **Feishu / Lark gateway daemon (`h2 im daemon`)** keeps your bots online across core restarts so you can chat and tap interactive approval cards from your phone.

:::note
**First thing to do after launch: configure Global Core AI!**
Core AI is Herdr2's **central nervous system**, not an optional add-on. Without Core AI configured, core experiences—including **Prompt Polish (CLI / ACP / Flash Notes)**, **Contextual Prompt Prediction (`Ctrl+Alt+G`)**, **semantic CLI terminal status arbitration**, **AI-generated commit messages**, **scheduled-task schedule optimization**, **smart Handoff recommendations & summaries**, **Catch-up briefings**, **Checkpoint fault bisection**, and **Drove orchestration assistance**—will remain inactive. During the first-launch Welcome wizard (or under **Settings → AI Assistant**), simply enter any OpenAI-compatible API endpoint (we recommend the official DeepSeek API, or a local Ollama/vLLM server) to unlock every core capability at minimal cost.
:::

---

## Guide Contents & Reading Path

| Chapter | Document | Core Topics | Best For |
| --- | --- | --- | --- |
| **01** | [Installation, Quick Start & UI Tour](/en/guide/01-getting-started/) | Multi-platform install, 5 companion Skills injection, dual-plane architecture, **essential Core AI Welcome wizard**, 5 main UI regions, native CLI + Polish/Prediction & ACP hands-on loop | All new users |
| **02** | [Workspaces, Terminals & R&D Panels](/en/guide/02-workspaces-and-terminals/) | **Side-by-side terminal & chat**, **VS Code companion jump (`herdr2-vscode`)**, memory-aware LRU idle parking, **Channel-FS Files (Markdown split) / Changes (Git Log) / Sessions / multi-machine Tasks (Cron) panels** | Everyday developers |
| **03** | [Headless ACP Agents, Permission Control & Pair Sub-Agents](/en/guide/03-headless-acp-agents/) | **16 built-in Agent presets (incl. Qoder CN) & managed adapters**, structured chat & question cards, **`/pair` isolated-worktree candidate integration, optional independent Reviewer & Main takeover**, 11-tool MCP | AI-heavy coding workflows |
| **04** | [Global Core AI, Polish & Prediction, Handoff & Checkpoints](/en/guide/04-handoff-checkpoints-and-ai/) | **Essential Global Core AI setup**, **AI Prompt Polish (`Ctrl+Alt+P`)**, **ACP 3-card prediction banner & wrapped ghost text (`Ctrl+Alt+G`)**, Handoff / Fork / Side-chat / Send Context, hidden Git ref Checkpoints | All users (highly recommended) |
| **05** | [Drove Multi-Agent DAG Orchestration](/en/guide/05-drove-orchestration/) | One-click role setup, **`plan --dry-run` graph validation**, **`--candidate`-pinned approval & risk-graded batch approvals**, `goal.autoComplete`, `recap` recovery, review circuit breaker, and 7 Drove Web workbenches | Complex tasks & multi-agent collaboration |
| **06** | [Remote Hosts, Feishu IM Bots, Deep Customization & Automated QA](/en/guide/06-remote-customization-and-qa/) | **CoreMux Local/WSL/SSH direct connect & Channel-FS**, **standalone Feishu gateway (`h2 im daemon` + `$/im_uplink`)**, **`herdr2-vscode` companion extension**, 3 layouts & 29 hot-reloading Mods, sandboxed QA (22 features / 112 test cases) | Power users & contributors |

---

## Core Concepts Cheat Sheet

| Term | Identifier / Location | Description |
| --- | --- | --- |
| **`h2` (`herdr-core`)** | Background daemon + CLI | Hosts all PTY terminals, headless ACP agents, Pair workers & reviewers, multi-machine scheduled tasks, native Channel-FS, checkpoints, Core AI, and the Drove orchestration engine (150 OpenRPC methods), alongside the standalone persistent `h2 im daemon` gateway. |
| **`Herdr2` (`herdr-app`)** | Native desktop window (GPUI) | High-performance GPU desktop client for `h2` (111 window commands, 29 built-in Mods), peer-connecting to local, WSL2, and SSH cores via `CoreMux` to power Spaces, side-by-side terminal & chat splits, 5+1 R&D panels, and one-click VS Code jumps. |
| **Interactive Terminal** | `t1`, `t2`, ... | Real PTY terminal hosted in a `holder`, GPU-rendered on desktop via `libghostty-vt`, attachable (`Ctrl-\ d` to detach), viewable side-by-side with its structured chat, or controllable remotely. |
| **Headless ACP Agent** | `a1`, `a2`, ... | Structured agent communicating via stdio JSON-RPC (ACP v1, 16 built-in presets), with no PTY allocated and zero `TERM*` pollution. |
| **Pair Sub-Agent (Pair Mode)** | `/pair` / pane header `+ Sub-Agent` / `h2 pair` | Dedicated headless ACP (`a*`) or background CLI (`t*`, `--cli`) sub-agent bound 1-to-1 to a primary CLI or ACP session inside an isolated Git worktree, with disposable-worktree verification, optional independent read-only Reviewer, Main takeover, explicit candidate merges, and rollback previews. |
| **Space (Workspace)** | Top of left sidebar | An isolated working context scoped to a project directory and host (automatically hiding dedicated Pair worker spaces), containing multiple Tabs, Split Panes, and right-hand R&D panels. |
| **Checkpoint** | Right-hand `Checkpoints` panel / `h2 checkpoint` | Clean working-tree snapshot stored under hidden Git refs without modifying your regular Git branches or commit history. |
| **Tasks (`Cron`)** | Right-hand `Tasks` panel / `h2 cron` | Multi-machine aggregated headless ACP / CLI task scheduler supporting workspace grouping, run-target jumping, natural-language schedules, and 5-field Cron expressions. |
| **Drove** | `h2 drove` / `http://127.0.0.1:7799` | Native multi-agent DAG orchestrator supporting `plan --dry-run` graph validation, isolated worktree coding, disposable verification checkouts, heterogeneous reviews, and candidate-pinned / risk-graded batch approvals. |

---

## Recommended Learning Path

![Herdr2 recommended learning and onboarding roadmap](/images/docs/diagram-learning-roadmap.svg)

Ready to dive in? Start with **[Chapter 01: Installation, Quick Start & UI Tour](/en/guide/01-getting-started/)**.
