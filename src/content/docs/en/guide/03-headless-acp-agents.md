---
title: "03. Headless ACP Agents, Permission Control & Pair Sub-Agents"
description: "16 built-in ACP presets (including Qoder CN), managed adapter installation & updates (h2 adapter), Pair Mode (/pair isolated-worktree candidate commits, optional independent read-only Reviewer, Main takeover & explicit candidate merge), interactive question cards (h2 answer), serial Inbox, and 4-tier permission policies."
---
> This chapter covers Herdr2's signature agent capabilities: mastering the 16 headless ACP agent presets and managed adapters, using the structured conversation view, driving the serial Inbox and live interruption (`--steer`), approving permissions and interactive question cards, running **`/pair` 1-to-1 Master/Sub-Agent & Independent Reviewer collaboration**, and orchestrating parent-child agent trees via the 11-tool built-in MCP.

---

## 1. What Is a Headless ACP Agent?

Herdr2 introduces a **headless ACP (Agent Client Protocol v1) runtime**:
- **Pure structured NDJSON transport**: `h2` exchanges structured JSON-RPC messages with agents directly over stdio (text blocks, tool-call cards, image/file attachments, configuration options, permission requests, and interactive question forms)—**allocating no PTY and injecting zero `TERM*` environment variables**, completely eliminating terminal escape-sequence pollution.
- **Dedicated addresses & precise state machine**: Each headless agent receives its own address (`a1`, `a2`, ...) with a precise lifecycle state machine (`starting` → `working` / `blocked` / `idle` / `done` / `exited`). Under the hood, a **Warm Standby Pool (`warm_pool.rs`)** pre-warms slower-starting adapters (such as `agy`) so new chats open in seconds.
- **16 built-in agent presets out of the box**:

| Preset | Tool / Ecosystem | Preset | Tool / Ecosystem |
| --- | --- | --- | --- |
| `claude` | Claude Code | `codex` | OpenAI Codex |
| `agy` | Antigravity (alias `antigravity`) | `cursor` | Cursor Agent (alias `cursor-agent`) |
| `grok` | Grok CLI | `opencode` | OpenCode |
| `copilot` | GitHub Copilot CLI | `kimi` | Kimi CLI |
| `qwen` | Qwen Code | `pi` | Pi Agent |
| `hermes` | Hermes | `dsh` | DeepSeek Harness |
| `glm` | GLM Agent | `zcode` | ZCode |
| `trae` | TRAE CLI | `qodercn` | Qoder CN (`qoderclicn`, alias `qoder-cn`) |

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

**Pair Mode (1-to-1 Master/Sub-Agent collaboration)** is built specifically for this: you keep **one single human conversation window**, while binding a dedicated **headless ACP sub-agent (`a*`, default)** or **background PTY CLI sub-agent (`t*`, via `--cli` / `--kind cli`)**—plus an optional **independent read-only Reviewer agent**—with no hard execution timeout while active, forming a **"Lead Architect + Isolated-Worktree Worker + Disposable Verification/Review + Explicit Owner Merge"** workflow.

### 6.1 How to Enable & Use a Pair Sub-Agent

1. **One-click desktop bind**: In the top bar of any supported native CLI primary session (`claude`, `codex`, `antigravity`, `cursor`, `qodercn`, `zcode`, `dsh-tui`) or headless ACP primary pane, click **`+ Sub-Agent`** to open the scrollable `PairDialog`—pick the sub-agent plane (headless ACP or background CLI), preset, model, reasoning effort, Fast mode toggle, and optional **Reviewer Configuration Card**. The dialog separates **worker process status** from **active task progress**, tracks worker and reviewer elapsed time, Tokens, and estimated USD cost live in the pane pill, and nests both child nodes beneath the primary session in the left `Agents` list.
2. **Drive via `/pair` in chat**: After running `h2 skill install --all` to inject the `pair` skill, simply type `/pair` in your primary session (or ask your main agent to delegate via its sub-agent). Your main agent automatically steps into the "Architect + Integration Owner" role and dispatches complete, verifiable coding and unit-test slices through `h2 pair dispatch` / `h2_pair`.

### 6.2 Five Core Engineering Mechanisms of Pair Mode

- **Warm start & memory-aware idle hibernation**: Binding spawns the worker process immediately and allocates an `a*` (or `t*`) address by default (reusing `WarmPool` when available; pass `--lazy` to defer until first dispatch), injecting implicit `<h2-pair>` state and protocol hints into the primary session on each turn. Idle workers and reviewers hibernate after **30 minutes** by default when memory is constrained, or keep running when host RAM is abundant (`--idle-ttl 0` disables hibernation). Subsequent dispatches wake hibernated agents transparently, and closing the main session tears down both child sessions together.
- **Workers always run in an isolated worktree**: New tasks inherit the owner workspace's current files by default (staged, unstaged, and regular untracked files), while rework continues on the original task baseline. After a merge, rollback, or cancellation, healthy workers and reviewers are reused in place by refreshing their isolated checkout (set `git config --local herdr2.workerCache true` beforehand to persist private Cargo, Go, and npm caches across refreshes). Pending unmerged candidates block unrelated new tasks from overwriting work. Inspect `subAddr` and `reviewerAddr` via `h2 pair status`. Before running Verify, Core pins a candidate Git commit, runs independent verification and optional review, and returns `pending` so the main agent can inspect the diff and decide whether to integrate.
- **Independent `--verify` gate in a disposable checkout**: Pass an independent verification command (e.g., `--verify "cargo test rate_limit"`, with optional `--verify-timeout` and zero-test filter protection). Core runs it in a fresh disposable Git checkout created from the pinned candidate commit (with 1-round `--auto-fix` retry enabled by default), marking `verify_failed` (or `workspace_changed` if verification mutates tracked non-cache files) and returning full diagnostics to the main agent.
- **Rework & review circuit breaker**: Two consecutive verification failures, timeouts, or execution errors prompt the main agent to take over. Once independent review reaches its configured round limit (`--review-rounds 1..=5`, default 2), Core blocks further re-dispatches of that subtask (`review_handoff`)—sending another user message, changing `--files`, or resetting the worker will not bypass it. Resolve any pending candidate first and pass `--new-task` only when switching to unrelated work.
- **Safe rollback & preview**: Discard unmerged candidates before integration, or undo applied changes safely. Snapshot merges write back only the worker's delta while preserving `HEAD` and the real Git index; if affected files were modified afterward, Core refuses rollback rather than clobbering newer edits. Clean isolated commits revert via `git revert`, while manual mixed commits must be undone manually by the main agent (`--force` is reserved for legacy pre-worktree snapshot records).

Pair and Drove share the repository Git setting `herdr2.workspaceBase`: `auto` (default: snapshot when dirty, `HEAD` when clean), `head` (committed files only—recommended for sensitive repos), or `snapshot` (always snapshot). Snapshots read on-disk working files (overriding staged versions of the same path) while excluding Git-ignored untracked files, locally added/modified symlinks, common secret filenames, selected caches, and local file edits over 16 MiB.

#### How Pair Delivers Code on Local Git & Remote AOSP

Standard Git tasks read review diffs directly from pinned candidate commits without writing local `.patch` files. For multi-repository **AOSP Harness & Buildlink** workspaces, verify `./bin/harness candidate --help` in a trusted Harness root and launch your main session there after binding local AOSP or Buildlink sources. Pair automatically prepares isolated worktrees for each feature sub-repository while keeping remote Git objects on the source host:

```bash
h2 pair dispatch --verify harness:check "Fix sidebar state restoration and add tests"
h2 pair diff --id "$ID" --path frameworks/base
h2 pair diff --id "$ID"
h2 pair merge --id "$ID" --candidate "$DIGEST"
```

`ID` is the returned `dispatchId`, and `DIGEST` is the full manifest digest in `candidate.commit` (per-repo commits live in `candidate.harnessRepos`). On rework, inspect `diff --attempt` first, then review the cumulative diff. Under `--strict-files`, paths start with the repository prefix, and cumulative out-of-scope edits block delivery while preserving edits for repair. `harness:check` validates candidate and worktree integrity; after a clean merge, run authorized Buildlink builds from the owner Harness root via `./bin/harness candidate build --id "$DIGEST" --run debug --command "$BUILD_CMD"` (resumable via `candidate job` and `candidate logs`).

#### Reviewer Access & External Patches

In Desktop Pair settings (or CLI), you can select reviewer permissions:
- **Prompt read-only (`prompt`, default)**: Uses read-only instructions and checks for local mutations after review (tools can still execute).
- **Restricted ACP (`--reviewer-access restricted`)**: Requires an ACP reviewer, `--sandbox true`, and `bwrap` on a Linux target host. Core approves only read, search, and thinking ACP permission requests—rejecting edits, command execution, and unknown tools—while mounting both the owner repo and isolated checkout read-only. You can also bind via chat: `/pair bind codex --reviewer claude --reviewer-access restricted`.

Local edits are pinned automatically by Core. When external repositories are involved, the worker exports per-repo unified diffs using labels matching its receipt's `repos` list (adding `--append` after the first batch):

```bash
h2 pair patch export --id "$ID" --source remote/api --from-file api.patch
h2 pair patch export --id "$ID" --source remote/ui --from-file ui.patch --append
h2 pair diff --id "$ID" --external-repo remote/api
```

The main session audits `externalPatches` (source, baseline, files, SHA-256, truncation) and `evidenceIssues`. Missing, truncated, or mutated evidence blocks approval until re-exported and re-reviewed. Local Verify, merge, and rollback apply only to the managed local repository; external repositories must be verified and integrated separately.

#### Preserving Prior Edits Across Rework

The top of the Pair dialog separates **worker process status** from **task delivery stage** (`binding.activeTask` in `h2 --json pair status`, exposing `phase`, `round`, and `nextActions`). Use `h2 pair steer --id "$ID" "extra guidance"` while a turn is running.

The first `dispatchId` of a task becomes its `taskId`; subsequent rework rounds receive new `dispatchId`s while sharing that `taskId`. Under `--strict-files`, **only out-of-scope edits introduced during the current round are restored** to the round's starting tree—preserving valid changes from earlier rounds (`pair diff --attempt` shows the current round's delta; `pair diff --id "$ID"` shows cumulative task changes). If all edits in a round were out of scope and reverted without other errors, status returns `workspace_changed` with `revertedUnhintedFiles`.

#### Main Session Takeover & Re-Verification

When review trips its round limit, verification fails, or you reject a candidate, the main session can take over the latest dispatch in place—**retaining the isolated checkout while keeping both the worker and reviewer processes alive and idle** so you can still read their transcripts under the expanded main session and reuse them on subsequent tasks:

```bash
h2 --json pair takeover --id "$LAST_DISPATCH_ID"
# Edit directly inside the returned execCwd, then re-verify under the same taskId:
h2 --json pair verify --id "$LAST_DISPATCH_ID" --task-id "$TASK_ID" --verify 'cargo test rate_limit'
h2 pair diff --id "$NEW_DISPATCH_ID"
h2 pair merge --id "$NEW_DISPATCH_ID" --candidate "$CANDIDATE_SHA"
```

Re-verification runs in a fresh disposable checkout and produces a new `pending` candidate (without fabricating a reviewer verdict). To abandon a takeover instead, preview first with `h2 pair rollback --dry-run` and confirm with `h2 pair rollback --id "$DISPATCH_ID" --expected-tree "$TREE"`.

#### Trimming Main Session Context (`--compact` & `result`)

Pass `--compact` (MCP `compact: true`) on coding dispatches and status polls to omit long worker replies, diffs, and logs from the main session's context window, then inspect specific retained sections on demand without rerunning the task:

```bash
h2 pair dispatch --compact --verify 'cargo test rate_limit' 'Add boundary tests for rate_limit'
h2 pair status --compact
h2 pair result --id "$ID" --section verify
h2 pair result --id "$ID" --section review
h2 pair result --id "$ID" --section files
h2 pair result --id "$ID" --section evidence
h2 pair diff --id "$ID"
```

#### Delegation Advice & Read-Only Exploration (`plan` & `explore`)

```bash
h2 pair plan --risk normal --files src/lib.rs,tests/check.rs --verify 'cargo test check'
h2 pair explore 'Which functions do requests pass through before rate-limit checks? List entry points and key branches.'
```

- `plan` inspects live binding state and recommends direct editing, scope discovery, delegation, independent review (`needsReviewer`), or takeover based on `--risk <low|normal|high|unknown>` without executing commands.
- `explore` spawns a fresh, ephemeral ACP process in a read-only worktree against the owner baseline (requires Linux `bwrap`, ACP binding, and `--sandbox true`), denying all write/exec requests and returning `baseCommit`, summary, call chains, validated file/line citations, and open questions without touching worker history or pending candidates.

#### Tracking Read Receipts & Task Usage (`inspect` & `stats`)

```bash
h2 pair inspect --id "$ID"
# Record examined candidate SHA (add --evidence-digest "$DIGEST" when external patches exist)
h2 pair inspect --id "$ID" --candidate "$SHA"
h2 pair stats --task-id "$TASK_ID"
```

- `inspect` returns `full` on first read of an unmerged candidate, `incremental` across rework rounds (comparing against the previously recorded tree), or `unchanged` if nothing changed. Read receipts never grant merge approval—always inspect cumulative diffs and merge explicitly.
- `stats` aggregates deduplicated per-task input/output/cache-read tokens, peak & positive-delta context usage, reported USD subtotals, and `missing` / `missingRate` coverage across Main, Worker, Reviewer, and Core AI (MCP actions: `plan`, `explore`, `inspect`, `stats`).

### 6.3 Common `h2 pair` CLI Reference

```bash
# Bind a headless Codex ACP sub-agent (with Fast mode and an optional pre-spawned Claude reviewer)
h2 pair bind --agent codex --fast true --reviewer claude --spawn-reviewer

# Or bind a background PTY CLI sub-agent (t*)
h2 pair bind --agent claude --cli

# Inspect active task and latest compact summary
h2 pair status --compact

# Delegate a concrete coding & unit-test slice with independent verification
h2 pair dispatch "Implement token-bucket rate-limiting middleware and add boundary unit tests" \
  --files src/rate_limit.rs,tests/rate_limit_test.rs \
  --acceptance "All rate-limit unit tests pass without breaking existing middleware signatures" \
  --verify "cargo test rate_limit"

# Inspect live edits in the worker's active checkout (optional --path filter)
h2 pair diff --live

# Inspect the pinned candidate diff, then choose an explicit integration decision
h2 pair diff
h2 pair merge --candidate <CANDIDATE_SHA>                # Integrate while preserving unrelated local edits
h2 pair reject                                           # Keep checkout for rework next round
h2 pair merged --commit <LANDED_SHA>                     # Record a manually resolved & verified commit
h2 pair rollback --dry-run                               # Preview affected files, conflicts, and warnings
h2 pair rollback --id "$ID" --expected-tree "$DIGEST"    # Confirm discard using previewed expectedTree
h2 pair rollback --id "$ID"                              # Revert a clean landed candidate after preview

# Clear sub-agent context (keeps binding) or unbind (optionally keeping an idle worker alive)
h2 pair reset
h2 pair unbind
h2 pair unbind --keep-sub                                # Keep live worker & checkout until exit; stop reviewer
```

When `--keep-sub` is used on an idle running worker, closing the main session no longer terminates that worker; once the detached worker eventually exits, Core saves eligible edits under `refs/herdr2/recovery/kept_*` before cleaning up its directory.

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
The left **Spaces** list automatically hides dedicated workspaces used solely by a Pair worker (or shared only with its reviewer); as soon as a regular terminal or pane is opened there, the Space becomes visible.

In **Agents**, Herdr2 automatically tracks `parent` lineage and folds child agents neatly underneath their parent node (showing a child-count badge). **Click the disclosure arrow on the left of the parent node** to expand the full parent-child agent tree, then click any child agent to Peek at its structured conversation.
:::

---

**Previous**: [← 02. Workspaces, Terminals & R&D Panels](/en/guide/02-workspaces-and-terminals/) | **Next**: [04. Global Core AI, Polish & Prediction, Handoff & Checkpoints →](/en/guide/04-handoff-checkpoints-and-ai/)
