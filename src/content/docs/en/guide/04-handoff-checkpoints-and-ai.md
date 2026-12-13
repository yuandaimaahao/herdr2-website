---
title: "04. Global Core AI, Polish & Prediction, Handoff & Checkpoints"
description: "Essential Global Core AI hub, in-place AI Prompt Polish (Ctrl+Alt+P), Contextual Prompt Prediction (Ctrl+Alt+G 3-card prediction banner, wrapped ghost text & CLI prediction popup), cross-model Handoff/Fork/Side-chat/Send Context, and hidden Git-ref Checkpoints."
---
> This chapter covers Herdr2's core intelligence and engineering safety capabilities: the **Global Core AI Hub (essential setup)**, **AI Prompt Polish**, **Contextual Prompt Prediction & Draft Completion**, **Context Handoff / Fork / Side-chat / Send Context**, and **zero-pollution Checkpoints & One-Click Rollback** backed by hidden Git refs.

---

## 1. Global Core AI Assistant: The Essential Hub of Herdr2

:::note
**We strongly recommend configuring Core AI during your initial setup—AI capabilities are at the heart of Herdr2!**
Alongside your primary coding agents (Claude Code / Codex / Antigravity / ZCode, etc.), Herdr2 ships with a built-in global **Core AI control plane** dedicated to driving all high-frequency, low-latency collaborative actions across the UI and runtime. Without Core AI configured, Herdr2 falls back to an ordinary multi-terminal shell, and key differentiators—including **Prompt Polish, Contextual Prompt Prediction, accurate CLI terminal state arbitration, AI-generated commit messages, scheduled-task schedule optimization, handoff recommendations & summaries, catch-up briefings, checkpoint fault bisection, and Drove orchestration assistance**—will be unavailable.
:::

Press `Ctrl+,` to open Settings and switch to **AI Assistant** in the left sidebar to configure it (you can also set it up directly in the first-launch Welcome wizard):

![Settings -> AI Assistant configuration page](/images/docs/11-settings-ai.png)

### 1.1 One-Minute Setup

1. Toggle on **Enable Global AI Assistant** (supports independent configuration for your local machine and each connected SSH remote host).
2. Enter any **OpenAI-compatible API endpoint** and **API Key**:
   - **Recommended (great value, fast response)**: **Official DeepSeek API** (set Service URL to `https://api.deepseek.com/v1` and model to `deepseek-chat`);
   - **Also supported**: Any OpenAI-compatible proxy / internal enterprise model gateway, or a fully offline local **Ollama / vLLM** instance (such as `http://127.0.0.1:11434/v1`).
   - **Privacy & Security**: Your API Key is stored separately in a local `ai.key` file with `0600` permissions (never written to plaintext config). You can also enable **auto-redaction before sending**, which automatically replaces API keys, Bearer tokens, PEM private keys, and URL credentials with `<REDACTED>` before transmitting terminal logs, diffs, or conversation snippets.
3. Click **Test Connection** and then **Save**—Herdr2 automatically fetches the list of available models.
4. Keep **Thinking Effort** at `Low` or `Default`: Herdr2 automatically minimizes reasoning latency and reuses prefix KV caches for high-frequency lightweight tasks such as terminal state classification, prompt polishing, and prediction—delivering sub-second responses at minimal token cost.

### 1.2 Eight Core Capabilities Unlocked by Core AI

| Core Capability | How to Trigger | Pain Point Solved |
| --- | --- | --- |
| **✨ AI Prompt Polish (High-Frequency Essential)** | `Ctrl+Alt+P` (macOS `Cmd+Alt+P`) or click **Polish Input / Polish**; supports `Ctrl+Alt+U` undo | Uses current session context to rewrite fragmented shorthand into a structured, constraint-aware engineering prompt—replacing text in-place inside native CLI terminals! |
| **Contextual Prompt Prediction / Draft Completion** | `Ctrl+Alt+G` (macOS `Cmd+Alt+G`) or click **Predict** in the pane header | Predicts next instructions when the input is empty and autocompletes half-written drafts (3-card simultaneous prediction banner + wrapped inline ghost text accepted via `Tab` in ACP; zero-leakage popup filled via `Tab`/`Enter` without auto-send in CLI) |
| **AI-First Semantic CLI Status Arbitration** | Runs silently in the background (paired with `BlockedHold` anti-flicker lock) | When a CLI tool inside a terminal goes quiet without protocol reporting, AI-first classification accurately distinguishes `blocked` (waiting on a question/approval) from `done` (turn finished), lighting up the red sidebar badge so you never miss an alert |
| **One-Click Git Commit Message Generation** | Click **AI Generate** at the bottom of the right-hand **Changes** panel | Reads the real workspace Git diff and drafts a clean, accurate commit message |
| **Scheduled-Task Schedule AI Optimization** | Click **AI Optimize** in the right-hand **Tasks** panel / `h2 cron optimize-schedule` | Parses and validates conversational recurrence descriptions into accurate natural-language or Cron schedules and timezone rules |
| **Handoff/Fork Smart Recommendation & Summary** | Click **AI Recommend** at the top right of the Handoff dialog | Analyzes recent turns and code changes to recommend a complementary target agent and transfer mode while distilling a compact handoff bundle |
| **Semantic Agent Titles & Catch-up Briefing** | Runs automatically + `agent.briefing` in the Command Palette | Generates clear semantic session titles automatically; summarizes all pending blockers and completed work in one click when you return to your desk |
| **Checkpoint Bisection & Drove Assistance** | Click **Locate Fault** in Checkpoints / **AI One-Click Setup** in **Settings → Drove** | Pinpoints the culprit turn that introduced a bug using natural language, matches models to Drove roles, and generates live `RunBriefing` narrative summaries |

---

## 2. Deep Dive: AI Prompt Polish

When collaborating with AI coding tools, writing a prompt with complete context, clear constraints, and explicit output boundaries can raise first-try success rates from 40% to 90%—yet during fast-paced coding, nobody wants to manually type out a long structured specification every single time.

Herdr2's **Prompt Polish (`prompt.polish`)** is the killer high-frequency feature built for exactly this: **type your roughest conversational draft, hit a shortcut, and let lightweight Core AI expand it into a high-quality engineering instruction grounded in your project's live context.**

### 2.1 Why It Beats Copying Into a Web Chat to Rewrite

1. **Built-in live context awareness, not just text rephrasing**:
   When triggered, Core AI automatically reads the session's **working directory (`cwd`), recent conversation turns, recent tool outputs, and the tail of the native CLI terminal screen**.
   Even if you only type a vague half-sentence (such as *"fix that error from earlier and test the edge cases"*), it resolves the exact error and file paths from context instead of guessing.
2. **In-place polishing inside native CLI terminals—zero copy-paste, zero context switching**:
   This is one of Herdr2's most distinctive capabilities: even while typing inside a **native PTY terminal like Claude Code, Codex, Antigravity, or ZCode**, you never have to leave the terminal!
   Press the shortcut, and Herdr2 reads the unsent draft directly from the CLI input box (with full support for **multi-line input and numbered lists**), displays a lightweight floating progress bar at the bottom of the window (cancellable anytime), and **replaces the draft in-place** once ready—just review it and press Enter to send!
   > If you keep typing before the polish request returns, Herdr2 automatically detects the input change and **cancels the overwrite**, ensuring your latest keystrokes are never lost.
3. **One-second lossless Undo**:
   Feel the polished version is too verbose or prefer your original wording? Press **`Ctrl+Alt+U`** (macOS `Cmd+Alt+U`) or click the undo button in the top-right notification (`prompt.polish_undo`) to restore your exact original draft untouched.

### 2.2 Trigger Methods & Before / After Comparison

| Surface | How to Trigger | Best For |
| --- | --- | --- |
| **Native CLI Agent Terminal** (Claude Code / Codex / Antigravity / ZCode, etc.) | Click **✨ Polish Input** in the card header, or press **`Ctrl+Alt+P`** (macOS `Cmd+Alt+P`) | Everyday primary coding—polish unsent terminal drafts in-place |
| **Headless ACP Chat Box** | Click **✨ Polish** at the bottom right of the input box, or press **`Ctrl+Alt+P`** | Structuring requirements quickly before dispatching complex coding, review, or research tasks |
| **Flash Notes & Modal Inputs** | Click the polish button beside the input box, or press **`Ctrl+Alt+P`** | Turning a quick one-line note into a ready-to-dispatch task description |
| **CLI / Automation Scripts** | Run `h2 ai polish-prompt "your draft" --target t1` | Invoking the same Core AI polishing engine on demand from external scripts or terminals |

Suppose you just had Claude Code update `src/pricing.py` in `order-service`:
- **Your quick rough draft (3 seconds to type)**:
  ```text
  make pricing coupon codes case-insensitive, don't let negative amounts break the math, add unit tests and make sure they pass
  ```
- **After pressing `Ctrl+Alt+P` in-place (~1–2 seconds)**:
  ```text
  Please update `apply_coupon` and the amount calculation logic in `src/pricing.py`, and add corresponding unit tests:
  1. Normalize coupon codes with `strip().upper()` before matching to handle leading/trailing whitespace and mixed-case input;
  2. Add defensive validation for negative `subtotal_cents` or invalid quantities so discounts never produce invalid totals;
  3. Add boundary test cases in `tests/test_pricing.py` covering lowercase/whitespace-padded coupon codes and invalid amounts, then run `python3 -m unittest` to verify all tests pass.
  ```
- **Want your original back?** Press **`Ctrl+Alt+U`** to revert in one click.

:::tip
**What if another app already occupies the hotkey?**
On Windows, Linux, and macOS, `Ctrl+Alt+P` is sometimes claimed by screenshot tools, IMEs, or system shortcuts. At startup, Herdr2 automatically probes global hotkey availability—if a conflict is detected, it switches to an available fallback combination (such as `Ctrl+Alt+R` or `Ctrl+Alt+E`), syncs `keys.json`, and notifies you. You can also customize it anytime under **Settings → Shortcuts**.
:::

---

## 3. Deep Dive: Contextual Prompt Prediction & Draft Completion

If Prompt Polish (`Ctrl+Alt+P`) turns rough notes into complete specifications, **Contextual Prompt Prediction (`Ctrl+Alt+G` / macOS `Cmd+Alt+G`)** saves you half the effort of typing a draft in the first place.

### 3.1 Two Smart Modes Switched Automatically

When you press **`Ctrl+Alt+G`** (or click **Predict** in the pane header toolbar), Herdr2 automatically picks the right mode based on whether the input box currently has text:
1. **Next-prompt prediction (`Next prompt`, when the input is empty)**: Combines recent conversation turns, the latest test/error output, and uncommitted Git changes to suggest 1–3 natural next instructions (for example, suggesting *"Add boundary unit tests and run verification"* right after an edit, or *"Analyze the failing assertion and fix the regression"* right after a test failure).
2. **Context-aware draft completion (`Complete draft`, when a partial draft is present)**: Continues your half-typed sentence (e.g., `change the discount cap in pricing to`) using real symbols and context from the repository.

### 3.2 ACP 3-Card Prediction Banner + Wrapped Ghost Text vs. Native CLI Floating Popup

Because the two planes have fundamentally different input models, Herdr2 tailors the UX specifically to each:

| Plane | Interaction Surface | Keyboard Feel |
| --- | --- | --- |
| **Headless ACP Chat (`peek`)** | Displays all **up to 3 predicted prompt candidates simultaneously as full-width cards (`acp-predict-banner`, color-coded by intent such as `verify`, `fix`, `commit`)** alongside **multi-line wrapped Inline Ghost Text** after the cursor | Read and click any of the 3 candidate cards directly without cycling back and forth; press **`Tab`** to accept inline ghost completion, click Refresh or press **`Ctrl+Alt+G`** to regenerate, or press **`Esc`** to dismiss |
| **Native CLI Terminal (PTY)** | Opens a floating **`Prompt Predictions` menu** above the terminal (zero keystrokes leaked to the underlying PTY) | Use **`↑` / `↓`** or number keys **`1`–`3`** to pick; press **`Tab` or `Enter`** to **fill the CLI input box (never auto-submits, leaving you free to review and edit)**; press **`R`** to regenerate fresh candidates, or **`Esc`** to close |

You can also invoke the prediction engine directly from the CLI or scripts:

```bash
# Predict likely next prompts for active session a1 (empty draft)
h2 ai predict-prompt --target a1

# Complete a partial draft for terminal t1, bypassing cache to generate 3 fresh candidates
h2 ai predict-prompt "Add tests for the new NEW10 coupon code covering" --target t1 --max 3 --fresh
```

---

## 4. Context Handoff, Session Fork, Side-chat & Send Context

During deep development work, four recurring friction points come up constantly:
1. Your current agent conversation is getting long, approaching its context limit, or running out of quota—you want another model/tool to pick up the work without re-explaining the entire background.
2. Midway through a task, you see two possible designs and want to test Option A and Option B separately without disturbing the main session.
3. You want to ask a few conceptual questions about newly generated code without polluting your main task's context window.
4. You already have multiple live agents running (for example, a backend agent just updated an API while a frontend agent is waiting on the new fields)—you don't want to open a brand-new session; you just want to hand the latest context straight over.

Click **Side-chat / Fork / Handoff / Send Context** at the top of any ACP conversation or terminal (or run `herdr2 do agent.handoff`) to open the **context transfer dialog**:

![Context Handoff, Session Fork, and Side-chat dialog](/images/docs/09-handoff-dialog.png)

### 4.1 Comparing the Four Modes

| Mode | Target Session | What It Does | Typical Use Cases |
| --- | --- | --- | --- |
| **Handoff** | New session | Distills recent conversation progress + current Git workspace changes into a compact handoff bundle for **any new agent/model** to continue seamlessly | Finish architecture design in Claude, then hand off to Codex for low-level implementation; or "slim down and restart" an overly long thread |
| **Fork** | New parallel session | Copies context from the current turn (or click **Fork from this turn** beneath any historical message) to launch a parallel branch, optionally **auto-creating an isolated Git Worktree** | Explore two refactoring approaches in parallel; or keep the mainline intact while running bold experiments in a fork |
| **Side-chat** | Right-hand read-only sidebar | Opens a lightweight read-only discussion in the right panel (as the 6th auxiliary panel) sharing a background summary **without polluting main session history or modifying code** | Ask *"Could this lock ordering deadlock?"* while reading code, then close when done (or **Merge Back to Parent** to inject conclusions) |
| **Send Context** | **Existing live session** (CLI or ACP) | Sends a packaged summary of recent context directly to **another already-running live agent** without creating a new session, optionally with a note or follow-up instruction | Pass updated API contracts from a backend agent straight to a running frontend agent; or sync research findings to an active coding session (works across Spaces) |

### 4.2 Fine-Grained Controls & "Merge Back to Parent"

- **Handoff / Fork / Side-chat (new target)**:
  - **Target Agent & Model**: Freely switch across all 16 built-in presets; click **AI Recommend** at the top right to let Core AI suggest the best-fit agent and transfer mode for the current task.
  - **Runtime Mode & Placement**: Choose to launch as an `ACP Chat` or `CLI Terminal`, and open in a `New Tab` or `Right Split`.
  - **Collapse Original Split After Handoff**: When checked, the original session tucks away into the bottom-left agent list as an archive, and your workspace focuses immediately on the newly handed-off session.
- **Send Context (deliver to an existing session)**:
  - **Select Target Live Agent**: Automatically lists all currently active **CLI terminals** and **ACP sessions** (showing live status dots, type badges, and Space names; supports cross-Space delivery).
  - **Context Scope & Note**: Trim precisely to `Last 4 turns`, `Last 8 turns`, `Last 15 turns`, `All`, or a `Custom turn range`, and include a note or concrete instruction at the bottom.
- **Closing the Loop — Merge Back to Parent**:
  - Click **Merge Back to Parent** at the top of a forked or side-chat session to automatically distill your findings and inject them back into the original parent session. If the fork used an isolated Git Worktree, you can also check *"Notify main agent to merge the Worktree branch code (keeping the Worktree and branch)"*.

### 4.3 One-Line CLI Equivalents

```bash
# 1. Context Handoff: hand off a1's last 8 turns to codex and continue in a new session
h2 handoff a1 --preset codex --recent-turns 8 --prompt "Add integration tests covering the current changes"

# 2. Session Fork: fork a1 inside an isolated Git Worktree so workspace files don't collide
h2 handoff a1 --kind fork --worktree --prompt "Try rewriting the discount calculator as a state machine"

# 3. Send Context: forward a1's last 6 turns directly into another live session (CLI t2 or ACP a2)
h2 handoff a1 --kind send-context --into t2 --recent-turns 6 \
  --note "Backend added the NEW10 coupon code and validation error codes" \
  --prompt "Update the frontend checkout page to match the latest backend API contract"
```

---

## 5. Checkpoints & One-Click Rollback

When letting AI edit code directly, the scariest scenario isn't a single bad edit—it's realizing three turns later that Turn 1 introduced a subtle bug, now tangled up with your own manual edits, leaving you afraid to run `git reset --hard`.

Herdr2 includes a built-in **Checkpoints engine** backed by **hidden Git refs (`refs/herdr2/...`)**:
- **Zero Git history pollution**: All snapshots live strictly as hidden objects inside the Git object store—**no temporary commits are created, and your `HEAD` and branch history remain completely untouched**.
- **Automatic + manual dual-track snapshots**: ACP agents, supported CLI hooks, and `/pair` sub-agent dispatches (before and after) automatically record checkpoints; you can also click **+ Snapshot** in the top right or run `h2 checkpoint snap` anytime to bookmark the current workspace state.

Click **Checkpoints** in the top-right corner of the main window to open the full turn timeline:

![Right-side Checkpoints panel and clean per-turn diff](/images/docs/07-checkpoints-panel.png)

Core capabilities at a glance:
1. **Turn Timeline (`T0` / `T1` / `T2`…)**: Clearly lists each snapshot's bookmark label (e.g., `T1 Before refactoring discount logic`, `T2 Add discount cap and tests +12 -5`).
2. **Clean Per-Turn Diff**: Click any node to immediately inspect the **exact code delta introduced in that specific turn** (supports toggling between `Unified` and `Split` diff views), stripped of unrelated noise.
3. **Dual-Track One-Click Rollback**: Click **Restore…** to the right of any historical turn to either **roll back conversation memory only (`--no-files`)**, or **restore both conversation state and workspace files** to that turn's exact state.
4. **Natural-Language Fault Bisection (`Bisect`)**: Describe the failure in the top input bar (e.g., `Which turn caused the discount cap unit test to fail?`) and click **Locate Fault**—Herdr2 combines Core AI with each turn's clean diff to narrow down the exact culprit turn.

### Corresponding `h2 checkpoint` CLI Commands

```bash
# Manually take a labeled snapshot for the current terminal/agent
h2 checkpoint snap t1 --label "Before refactoring discount logic"

# List all turn checkpoints
h2 checkpoint ls t1

# Inspect the clean diff between any two turns
h2 checkpoint diff t1 --from 1 --to 2

# One-click rollback to Turn 1 (restores both conversation and workspace files; primary checkout requires --confirm)
h2 checkpoint rollback t1 --to 1 --confirm

# Roll back conversation memory only, leaving current workspace files untouched
h2 checkpoint rollback t1 --to 1 --no-files

# Run natural-language fault-turn bisection from the CLI
h2 checkpoint bisect t1 --query "VIP20 discount cap test failed"
```

---

**Previous**: [← 03. Headless ACP Agents, Permission Control & Pair Sub-Agents](/en/guide/03-headless-acp-agents/) | **Next**: [05. Drove Multi-Agent DAG Orchestration →](/en/guide/05-drove-orchestration/)
