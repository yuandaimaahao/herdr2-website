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
- **Terminals, structured chats, and Pair sub-agents—each at its best**: Use **Ghostty real terminals (`t*`)** when you want native TUI feel, interactive shells, or Claude Code / Codex / Antigravity / ZCode CLI; use **headless ACP agents (`a*`)** when you want structured conversations, inline approvals, and automation; and turn on **`/pair` 1-to-1 sub-agent pairing** whenever you want your main agent focused on architecture and review while delegating coding and unit-test fixes.
- **Global Core AI hub: "Prompt Polish" & "Contextual Prediction"**: A lightweight built-in global AI control plane powers **in-place terminal Prompt Polish (`Ctrl+Alt+P`)**, **Contextual Prompt Prediction / Draft Completion (`Ctrl+Alt+G`)**, accurate semantic CLI status arbitration, live diff commit message generation, handoff summaries, and fault bisection.
- **Portable context, reversible edits, and a complete R&D panel suite**: Cross-agent / cross-model **Handoff, Fork, Side-chat, and Send Context**, per-turn **Checkpoints** backed by hidden Git refs, and **5+1 right-hand R&D panels (`Files` · `Changes` · `Checkpoints` · `Sessions` · `Tasks` + `Side-chat`)**.
- **From solo operator to agent squad, seamlessly from desktop to phone**: Built-in single-daemon orchestrator **Drove** (Plan first, then `/drove`) dispatches heterogeneous-review engineering squads; built-in **Feishu / Lark QR-code bridging (`h2 im`)** lets you exchange messages and tap interactive approval cards right from your phone when away from your desk.

:::note
**First thing to do after launch: configure Global Core AI!**
Core AI is Herdr2's **central nervous system**, not an optional add-on. Without Core AI configured, core experiences—including **Prompt Polish (CLI / ACP / Flash Notes)**, **Contextual Prompt Prediction (`Ctrl+Alt+G`)**, **semantic CLI terminal status arbitration**, **AI-generated commit messages**, **scheduled-task schedule optimization**, **smart Handoff recommendations & summaries**, **Catch-up briefings**, **Checkpoint fault bisection**, and **Drove orchestration assistance**—will remain inactive. During the first-launch Welcome wizard (or under **Settings → AI Assistant**), simply enter any OpenAI-compatible API endpoint (we recommend the official DeepSeek API, or a local Ollama/vLLM server) to unlock every core capability at minimal cost.
:::

---

## Guide Contents & Reading Path

| Chapter | Document | Core Topics | Best For |
| --- | --- | --- | --- |
| **01** | [Installation, Quick Start & UI Tour](/en/guide/01-getting-started/) | Multi-platform install, 5 companion Skills injection, dual-plane architecture, **essential Core AI Welcome wizard**, 5 main UI regions, native CLI + Polish/Prediction & ACP hands-on loop | All new users |
| **02** | [Workspaces, Terminals & R&D Panels](/en/guide/02-workspaces-and-terminals/) | Spaces / Tabs / Splits, shortcut cheat sheet, Ghostty real terminals & `h2` hosting, **Files (Markdown split + Mermaid) / Changes (Git Log) / Sessions / Tasks (Cron) panels**, Flash Note Groups & Convert to Task | Everyday developers |
| **03** | [Headless ACP Agents, Permission Control & Pair Sub-Agents](/en/guide/03-headless-acp-agents/) | **14 built-in Agent presets & managed adapters**, structured chat & interactive question cards, serial Inbox & `--steer`, permission approvals, **`/pair` 1-to-1 Master/Sub-Agent collaboration**, built-in 11-tool MCP | AI-heavy coding workflows |
| **04** | [Global Core AI, Polish & Prediction, Handoff & Checkpoints](/en/guide/04-handoff-checkpoints-and-ai/) | **Essential Global Core AI setup**, **AI Prompt Polish (`Ctrl+Alt+P`)**, **Contextual Prompt Prediction & Draft Completion (`Ctrl+Alt+G`)**, Handoff / Fork / Side-chat / Send Context, hidden Git ref Checkpoints & fault bisection | All users (highly recommended) |
| **05** | [Drove Multi-Agent DAG Orchestration](/en/guide/05-drove-orchestration/) | One-click desktop role setup, **Plan first then `/drove` orchestrate**, `/drove-add` live task injection, `static \| breaker \| hybrid` heterogeneous review & circuit breaker, all 7 Drove Web workbenches | Complex tasks & multi-agent collaboration |
| **06** | [Remote Hosts, Feishu IM Bots, Deep Customization & Automated QA](/en/guide/06-remote-customization-and-qa/) | SSH multi-machine federation & parallel upgrades, **Feishu / Lark QR-code bridging (`h2 im`)**, 3 built-in layouts & 29 hot-reloading Mods, sandboxed AI-driven automated QA (20 features / 98 test cases) | Power users & contributors |

---

## Core Concepts Cheat Sheet

| Term | Identifier / Location | Description |
| --- | --- | --- |
| **`h2` (`herdr-core`)** | Background daemon + CLI | Hosts all PTY terminals, headless ACP agents, Pair sub-agents, scheduled tasks, IM bots, checkpoints, Core AI, and the Drove orchestration engine (130 OpenRPC methods). |
| **`Herdr2` (`herdr-app`)** | Native desktop window (GPUI) | High-performance GPU desktop client for `h2` (108 window commands, 29 built-in Mods), providing Spaces, Splits, right-hand 5+1 R&D panels, and structured chat rendering. |
| **Interactive Terminal** | `t1`, `t2`, ... | Real PTY terminal hosted in a `holder`, GPU-rendered on desktop via `libghostty-vt`, and attachable (`Ctrl-\ d` to detach) or controllable remotely at any time. |
| **Headless ACP Agent** | `a1`, `a2`, ... | Structured agent communicating via stdio JSON-RPC (ACP v1, 14 built-in presets), with no PTY allocated and zero `TERM*` pollution. |
| **Pair Sub-Agent (Pair Mode)** | `/pair` / pane header `+ Sub-Agent` / `h2 pair` | Dedicated headless ACP sub-agent bound 1-to-1 to a primary CLI or ACP session, with automatic pre/post-dispatch snapshots, independent verification, and a 2-round rework circuit breaker. |
| **Space (Workspace)** | Top of left sidebar | An isolated working context scoped to a project directory (and host), containing multiple Tabs, Split Panes, and right-hand R&D panels. |
| **Checkpoint** | Right-hand `Checkpoints` panel / `h2 checkpoint` | Clean working-tree snapshot stored under hidden Git refs without modifying your regular Git branches or commit history. |
| **Tasks (`Cron`)** | Right-hand `Tasks` panel / `h2 cron` | Headless ACP / CLI task scheduler supporting manual triggers, natural-language schedules, and 5-field Cron expressions (with `#1` short IDs and a run-history Trash). |
| **Drove** | `h2 drove` / `http://127.0.0.1:7799` | Native multi-agent DAG orchestrator that dispatches multi-role Workers, enforces verification gates, and runs heterogeneous destructive/static code reviews. |

---

## Recommended Learning Path

![Herdr2 recommended learning and onboarding roadmap](/images/docs/diagram-learning-roadmap.svg)

Ready to dive in? Start with **[Chapter 01: Installation, Quick Start & UI Tour](/en/guide/01-getting-started/)**.
