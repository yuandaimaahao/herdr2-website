---
title: "03. Headless ACP Agents, Permission Control & Pair Sub-Agents"
description: "15 built-in ACP presets, managed adapter installation & updates (h2 adapter), Pair Mode (/pair 1-to-1 dual-plane ACP & CLI sub-agent collaboration), interactive question cards (h2 answer), serial Inbox, and 4-tier permission policies."
---
> This chapter covers Herdr2's signature agent capabilities: mastering the 15 headless ACP agent presets and managed adapters, using the structured conversation view, driving the serial Inbox and live interruption (`--steer`), approving permissions and interactive question cards, running **`/pair` 1-to-1 dual-plane Master/Sub-Agent collaboration**, and orchestrating parent-child agent trees via the 11-tool built-in MCP.

---

## 1. What Is a Headless ACP Agent?

Herdr2 introduces a **headless ACP (Agent Client Protocol v1) runtime**:
- **Pure structured NDJSON transport**: `h2` exchanges structured JSON-RPC messages with agents directly over stdio (text blocks, tool-call cards, image/file attachments, configuration options, permission requests, and interactive question forms)—**allocating no PTY and injecting zero `TERM*` environment variables**, completely eliminating terminal escape-sequence pollution.
- **Dedicated addresses & precise state machine**: Each headless agent receives its own address (`a1`, `a2`, ...) with a precise lifecycle state machine (`starting` → `working` / `blocked` / `idle` / `done` / `exited`). Under the hood, a **Warm Standby Pool (`warm_pool.rs`)** pre-warms slower-starting adapters (such as `agy`) so new chats open in seconds.
- **15 built-in agent presets out of the box**:

| Preset | Tool / Ecosystem | Preset | Tool / Ecosystem |
| --- | --- | --- | --- |
| `claude` | Claude Code | `codex` | OpenAI Codex |
| `agy` | Antigravity (alias `antigravity`) | `cursor` | Cursor Agent (alias `cursor-agent`) |
| `grok` | Grok CLI | `opencode` | OpenCode |
| `copilot` | GitHub Copilot CLI | `kimi` | Kimi CLI |
| `qwen` | Qwen Code | `pi` | Pi Agent |
| `hermes` | Hermes | `dsh` | DeepSeek Harness |
| `glm` | GLM Agent | `zcode` | ZCode |
| `trae` | TRAE CLI | | |

### One-Stop CLI & Managed Adapter Hub in "Settings → Agents & ACP"

No need to wrestle manually with ACP bridge packages or login flows across different agents—open **`Settings → Agents & ACP`**:
- **Four-state filter**: Filter by `All / Installed / Not Installed / Action Needed` to spot missing dependencies or unauthenticated tools immediately;
- **One-click install & sign-in**: Supports one-click **Install CLI / AI Install**, and when an adapter reports `auth_required`, click **Sign In** directly to complete authentication;
- **Managed ACP Adapters**: Centrally manages official registry adapters under `~/.local/share/herdr2/adapters/`, with one-click **Check Updates / Install / Update / Reinstall**, plus **Fix with AI** whenever an environment issue arises.

You can also inspect and update managed adapters directly from the CLI with `h2 adapter`:

```bash
h2 adapter status               # Check CLI and managed ACP adapter status & versions across all presets
h2 adapter install --detected   # Automatically download and install managed ACP adapters for detected CLIs
h2 adapter update               # Refresh the official registry and upgrade managed adapters to the latest version
```

---

## 2. Two Ways to Launch: Desktop & CLI

### Option A: One-Click Launch on Desktop
1. Click **`+`** on the right of the top Tab Bar (or press `Ctrl+Alt+N`), pick any installed agent preset from the menu, and launch it in **ACP Chat** mode.
2. You can also specify the initial model and Reasoning Effort right at launch.

### Option B: Spawn via `h2 run` from the CLI or Scripts

```bash
# Run a one-shot task in the foreground and print the final reply when finished
h2 run --agent claude --cwd /path/to/repo --prompt "Analyze the discount edge cases in src/pricing.py"

# Launch persistently in the background (recommended for parallel work); immediately returns an address like a1
h2 run --bg --name coder-pricing --agent codex --cwd /path/to/repo \
  --permissions approve-reads \
  --prompt "Add unit tests for MAX_DISCOUNT_CENTS and make pytest pass"

# Inspect detailed agent state, latest reply, or wait for completion
h2 get a1
h2 read --last a1
h2 wait a1
```

:::tip
Any agent spawned from the CLI with `h2 run --bg` **automatically appears in the desktop app's bottom-left Agents list**. You can click it anytime to **Peek**, or click **Keep as Tab (`terminal.keep`)** to promote it into the main workspace Tab Bar for full-screen conversation.
:::

---

## 3. Inside the Structured ACP Chat View

Opening an ACP agent tab in the main workspace presents a clean, structured conversation view:

![Headless ACP structured conversation view and Agents list](/images/docs/08-acp-chat-and-agents.png)

This screenshot highlights the 4 highest-frequency interaction areas of the ACP view:

1. **Top session toolbar**:
   - The left displays the `ACP` badge, agent address (e.g., `a1`), and working directory, with a live summary and Git branch change count right below.
   - The right provides **`+ Sub-Agent` (Pair)** alongside four context collaboration actions—**Side-chat** (ask a quick follow-up without polluting the main thread), **Fork** (clone an independent session from the current progress), **Handoff** (pass the baton across agents or models), and **Send Context**—plus a timer, trash, and close buttons.
2. **Structured messages, nested code-block Copy, tool cards & interactive Mermaid**:
   - User prompts and agent responses are cleanly separated; every fenced Markdown code block—including blocks nested inside lists, blockquotes, or alert banners—includes a one-click **Copy** button; tool executions (such as `>_ git status -s` above) render as collapsible cards, and file paths (such as `src/pricing.py`) are clickable links that open directly in the right-hand **Files** panel. Whenever a reply contains Mermaid diagrams, press **`Ctrl+Shift+M`** to toggle interactive zoom/pan preview.
   - Beneath every turn you get quick **Copy** and **Fork from this turn** buttons, letting you branch off from any historical turn at any time!
3. **Rich bottom composer, 3-card prediction banner & live parameter bar**:
   - Without restarting the session, switch **Model**, **Reasoning Effort (`Low / Medium / High / Max`)**, **Fast mode**, and **Permission policy** directly from the bottom-left selectors.
   - Inside the input box, press **`Ctrl+Alt+G`** to display **up to 3 predicted prompt cards simultaneously (`acp-predict-banner`)** alongside **multi-line wrapped inline ghost-text completion** (`Tab` to accept); on the bottom right, paste or attach **images and files** and click **Polish** (`Ctrl+Alt+P`).
4. **Bottom-left "Agents" monitor rail**:
   - Synchronizes live status, elapsed time, and blocked alerts across all sessions; click any status dot to lock a manual status override (which automatically unlocks back to smart detection as soon as you send the next substantive action in that session).

### Hot-Switching Config via CLI

The exact same live parameter switches can be scripted with `h2 config`:

```bash
# List all adjustable config options supported by this agent (model, reasoning effort, mode, etc.)
h2 config a1 --list

# Switch model, reasoning effort, and fast mode live
h2 config a1 --id model --value claude-sonnet-4-5
h2 config a1 --id reasoning_effort --value high
h2 config a1 --id fast-mode --bool true
```

---

## 4. Serial Inbox & Live Interruption (`--steer`)

When an ACP agent is busy executing a long-running task (status `working`), you don't have to wait for it to finish before sending your next instruction:

- **Default queueing (Serial Inbox)**: Simply send another message (from the desktop input box or via `h2 send a1 "Also check the README"`). It automatically enters the agent's **serial Inbox**; once the current turn finishes, `h2` delivers the next message in order, preventing concurrent state corruption.
- **Urgent interruption (`--steer` preemption)**: If you spot the agent heading in the wrong direction and need to cancel the current turn immediately and redirect it, run:

```bash
# Inspect queued messages in the agent's Inbox
h2 inbox ls a1

# Cancel the active turn immediately and preempt with a new instruction
h2 send --steer a1 "Hold on—don't change the function signature in pricing.py; keep it backward-compatible!"
```

---

## 5. Fine-Grained Permission Arbitration & Interactive Question Cards (`approve` / `deny` / `answer`)

Clear safety boundaries matter whenever an AI autonomously edits code or runs commands. Herdr2 offers 4 configurable permission policies per ACP agent (set via `--permissions` at launch):

| Policy | Behavior | Best For |
| --- | --- | --- |
| `approve-all` | Automatically approves all read, write, and execute requests | Isolated Worktrees, trusted sandbox tasks |
| `approve-reads` | Automatically approves read-only operations; **blocks and awaits human approval before writing files or running commands** | Everyday local development (recommended default) |
| `ask` | Blocks and asks for approval on every tool call | High-sensitivity directories or trying a new tool |
| `deny-all` | Automatically rejects all tool calls requiring permission | Pure Q&A, read-only analysis, and security audits |

### 5.1 Permission Blocks & Red-Bordered Inline Approval Cards

When an agent triggers an operation requiring human approval (for example, requesting to edit `output.txt` under `approve-reads`), it immediately enters the **`blocked`** state, lighting up red **`Blocked`** badges in both the bottom-left Agents list and the Tab Bar, while displaying a red-bordered **inline approval card** inside the chat stream:

![ACP permission blocked state with inline approval card](/images/docs/10-acp-permission-blocked.png)

Choose your trust level with a single click—**`Allow once`**, **`Allow always`**, **`Reject once`**, or **`dangerously-skip-permissions`**—or approve remotely from the CLI or an interactive Feishu card:

```bash
h2 get a2        # Inspect pending permission request details
h2 approve a2    # Approve
h2 deny a2       # Deny
```

### 5.2 ACP Interactive Question Cards (`elicitation.form` / `h2 answer`)

Beyond tool permission approvals, whenever an ACP agent asks you a clarifying question mid-planning or mid-coding via standard `elicitation.form` (such as confirming an API shape or boundary behavior):
- The session likewise enters `blocked`, with the sidebar summary clearly labeled **`Asking "..."`**;
- Inside the chat view, Herdr2 renders a prominent **blue-bordered interactive question card** supporting single/multi-choice options as well as free-text notes;
- From the CLI, a parent agent script, or an automation pipeline, answer directly via **`h2 answer`** (or the built-in `h2_answer` MCP tool):

```bash
# Pass an option label, index, or custom free-text reply directly
h2 answer a2 --answer "Keep legacy JSON fields backward-compatible and add optional new fields"

# For multi-field structured forms, pass JSON—or cancel the question
h2 answer a2 --content '{"strategy":"backward_compatible"}'
h2 answer a2 --cancel
```

---

## 6. Pair Mode: 1-to-1 Master/Sub-Agent Collaboration (`/pair` / `h2 pair`)

In solo day-to-day engineering, many developers love using a frontier reasoning model (such as Claude Opus, Antigravity, or high-reasoning Codex) to discuss architecture and review code—yet forcing that same primary session to churn through boilerplate, multi-file mechanical refactors, unit tests, and compile-fix loops quickly bloats its context window and burns expensive quota.

**Pair Mode (1-to-1 Master/Sub-Agent collaboration)** is built specifically for this: you keep **one single human conversation window**, while binding a dedicated **headless ACP sub-agent (`a*`, default)** or **background PTY CLI sub-agent (`t*`, via `--cli` / `--kind cli`)** behind your primary session to form a **"Lead Architect/Reviewer + Hands-On Coding Sub-Agent"** duo.

### 6.1 How to Enable & Use a Pair Sub-Agent

1. **One-click desktop bind**: In the top bar of any supported native CLI primary session (`claude`, `codex`, `antigravity`, `zcode`, `dsh-tui`) or headless ACP primary pane, click **`+ Sub-Agent`** to open `PairDialog`—pick the sub-agent plane (headless ACP or background CLI), preset, model, reasoning effort, and **Fast mode toggle**. Once bound, the pane header tracks elapsed time plus cumulative **Tokens and estimated USD cost** live, and the sub-agent node nests cleanly beneath the primary session in the left `Agents` list.
2. **Drive via `/pair` in chat**: After running `h2 skill install --all` to inject the `pair` skill, simply type `/pair` in your primary session (or ask your main agent to delegate via its sub-agent). Your main agent automatically steps into the "Architect + Reviewer" role and dispatches complete, verifiable coding and unit-test slices through `h2 pair dispatch` / `h2_pair`.

### 6.2 Six Engineering Mechanisms Behind Pair Mode

- **Dual-plane ACP (`a*`) & background CLI (`t*`) sub-agents with warm start & idle hibernation**: Supports both terminal-free headless ACP sub-agents (`a*`, reusing `WarmPool` whenever available) and background PTY CLI sub-agents (`t*`, via `--cli` / `--arg`), while automatically injecting invisible per-turn `<h2-pair>` status and protocol hints into the primary session. After **`1800s` (30 minutes)** of inactivity, the sub-agent hibernates to free memory and wakes transparently on the next `dispatch`; closing the main session automatically tears down its bound sub-agent.
- **No hard wall-clock execution timeout**: As long as the paired sub-agent is actively working (streaming tokens/thoughts, invoking tools, printing build output, or running child test processes), Herdr2 waits until completion without prematurely killing long builds or test suites.
- **Automatic hidden Git Ref snapshots & `--strict-files` scope guardrails**: Every `dispatch` captures zero-pollution hidden snapshots before and after execution; passing `--strict-files` automatically reverts any files modified outside `--files` back to the pre-dispatch checkpoint before verification.
- **Pre-verify `--check` + independent `--verify` gate with 1-round `--auto-fix` retry**: Provide a fast syntax/type check command (`--check "cargo check --tests"`) alongside an independent `--verify` command run by the daemon after the sub-agent finishes; if `--verify` fails, Herdr2 automatically runs **1 auto-fix retry round (`--auto-fix true` by default)** before marking `verify_failed` and returning failure diagnostics to the main agent.
- **2-round rework Circuit Breaker**: If the same subtask fails verification across **2 consecutive delegated rounds**, Pair Mode automatically trips the circuit breaker and escalates back to the main agent to fix directly (or roll back and re-slice the plan)—preventing endless back-and-forth loops.
- **Surgical `rollback`**: Unhappy with the sub-agent's latest round of edits? A single `h2 pair rollback` restores the exact workspace snapshot captured right before that `dispatch`.

### 6.3 Common `h2 pair` CLI Reference

```bash
# Bind a headless Codex ACP sub-agent (with Fast mode enabled) to the current primary session
h2 pair bind --agent codex --fast true

# Or bind a background PTY CLI sub-agent (t*)
h2 pair bind --agent claude --cli

# Check current pairing status, cumulative usage, and recent dispatch history
h2 pair status

# Delegate a concrete coding & unit-test task with pre-check, strict file scope, and independent verification
h2 pair dispatch "Implement token-bucket rate-limiting middleware and add boundary unit tests" \
  --files src/rate_limit.rs,tests/rate_limit_test.rs \
  --acceptance "All rate-limit unit tests pass without breaking existing middleware signatures" \
  --check "cargo check --tests" \
  --verify "cargo test rate_limit" \
  --strict-files

# Inspect the full diff from the latest dispatch, steer mid-turn, or roll back to the pre-dispatch snapshot
h2 pair diff
h2 pair steer "Use monotonic Instant instead of wall clock when computing token refill intervals"
h2 pair rollback

# Reset sub-agent context (keeps the binding so the next dispatch starts fresh) or unbind
h2 pair reset
h2 pair unbind
```

---

## 7. Built-In `h2 mcp` & Parent-Child Subagent Trees

Herdr2 ships with a built-in standard MCP server: **`h2 mcp`**. When `inject_mcp = true` (enabled by default), every agent launched by `h2` automatically receives a standard **11-tool** collaboration suite (note: specialized Workers spawned by Drove automatically switch to a minimal 3-tool `drove-worker` profile: `drove_finish`, `drove_ask`, and `drove_context`):

| MCP Tool | Purpose |
| --- | --- |
| `h2_run` | Spawn a headless child ACP agent, automatically recording the current session as its `parent` |
| `h2_send` | Send a message to a subagent or terminal (supports queueing or `steer` preemption) |
| `h2_wait` | Block until a target or child agent completes its current turn or enters `blocked` |
| `h2_read` | Read a subagent's structured replies (supports turn-range slicing) or terminal output |
| `h2_handoff` | Handoff, fork, open a side-chat, or forward context to another agent |
| `h2_ls` | List active terminals and subagents in the current scope |
| `h2_approve` / `h2_deny` | Approve or deny pending tool permission requests on a `blocked` subagent |
| `h2_answer` | Answer or cancel an interactive question form raised by a `blocked` subagent |
| `h2_cron` | Create, query, trigger, or manage scheduled and manual Agent tasks |
| `h2_pair` | Bind, `dispatch`, diff-review, or roll back a 1-to-1 Pair sub-agent from inside an ACP lead session |

:::tip
**Why don't I immediately see newly spawned subagents or Pair sub-agents in the left sidebar?**
Herdr2 automatically tracks `parent` lineage and folds child agents neatly underneath their parent node (showing a child-count badge). **Click the disclosure arrow on the left of the parent node** to expand the full parent-child agent tree, then click any child agent to Peek at its structured conversation.
:::

---

**Previous**: [← 02. Workspaces, Terminals & R&D Panels](/en/guide/02-workspaces-and-terminals/) | **Next**: [04. Global Core AI, Polish & Prediction, Handoff & Checkpoints →](/en/guide/04-handoff-checkpoints-and-ai/)
