---
title: "05. Drove Multi-Agent DAG Orchestration"
description: "One-click desktop role configuration, plan --dry-run graph validation, isolated-worktree candidate approval & risk-graded batch approvals, autoComplete & Run recaps, /drove-add hot-appending, review circuit breakers, and 7 Drove Web workbenches."
---
> When a requirement spans multiple modules and calls for coordinated coding, testing, documentation, and heterogeneous review, single-agent serial development quickly hits context limits and blind spots. **Drove** is the native multi-agent DAG orchestration engine built right into `h2`—you don't need to hand-write config files or memorize CLI flags. Just **align on a plan with your main agent as usual, then type `/drove`** to direct a specialized, permission-isolated, self-verifying AI engineering squad working in parallel.

---

## 1. Configure Your Team Once: Desktop Drove Roles

Before using `/drove` for the first time, complete two quick one-time setup steps (under 1 minute total):

1. **Ensure companion Skills are installed**: Verify you have run `h2 skill install --all` (or one-click installed them in **Settings → Skills**) so your primary coding agent (Claude Code / Codex / Antigravity / Cursor / Grok / OpenCode / Qoder CN / TRAE CLI / ZCode, etc.) has the `/drove`, `/drove-add`, and `/drove-setup` skills.
2. **Configure your role roster in Settings → Drove**: Press `Ctrl+,` to open Settings and open the **Drove** section on the left:

![Settings -> Drove roles and multi-candidate configuration page](/images/docs/12-settings-drove.png)

### The Fastest Way to Configure
- **AI One-Click Setup (Strongly Recommended)**: With Global Core AI configured, click **Refresh Agents** at the top to scan locally installed coding CLIs, then click **AI One-Click Setup**—Herdr2 automatically pairs each role with the best-fit agent, model, thinking effort, and specialty tags.
- **Multi-Candidate Priority & 429 Session-Preserving In-Place Model Switching**: As shown above, you can assign `#1 Primary → #2 → #3` candidates to `coder` (dispatched in priority order when no specialty tag or note overrides routing). If a Worker hits a 429 rate limit or quota exhaustion—and the next candidate uses the same ACP adapter while context utilization is healthy (`< 75%`)—Drove **hot-switches the model in place while preserving uncommitted Worktree progress**; across different adapters, it fails over seamlessly while carrying forward the prior execution trajectory.
- **Specialty Tags & Routing Notes**: Tag candidate models with strengths (e.g., *"Backend Architecture"*, *"Frontend UI"*, *"Quick Fix"*) or add routing notes (such as avoiding high-multiplier models during peak hours). Drove automatically routes tasks by domain and time-of-day—so `#2` and `#3` candidates are preferentially selected whenever their tags match.
- **Built-in Roles & Write-Permission Guardrails**:

| Role ID | Display Name | Write Permission Level | Typical Responsibilities |
| --- | --- | --- | --- |
| `coder` | Coder | `writable` | Core feature implementation, module refactoring, and bug fixes |
| `tester` | Tester | `scoped_write` | Unit/integration test authoring, bug reproduction, and regression verification |
| `writer` | Technical Writer | `writable` | Technical documentation, architecture guides, and diagram explanations |
| `illustrator` | Illustrator | `writable` | Architecture diagrams, flowcharts, sequence diagrams, and SVG vector graphics |
| `reviewer` | Reviewer | `readonly` | Heterogeneous code review, concurrency safety checks, and architectural audits |
| `researcher` | Researcher | `readonly` | Cross-repo source search, architecture discovery, and log analysis |

---

## 2. Everyday Core Workflow: Plan First, Then `/drove`

In day-to-day development, you rarely need to type `h2 drove` commands manually—**treat your main agent as the Coordinator and converse in plain natural language**. The recommended four-step cadence is:

### Step 1: Align on a Plan with Your Main Agent

Open your go-to primary agent in Herdr2 (Claude Code CLI / ACP, Codex, Antigravity, etc.) and discuss the requirement and plan just like you normally do:
- Clarify which modules to touch, how interfaces should look, and what edge cases matter;
- Decide on verification commands (e.g., `cargo test`, `pytest`, `npm run build`) and whether you want documentation or heterogeneous code review;
- **Wait until the plan is agreed upon in chat before kicking off execution**—aligning direction in a single thread is cheap, and a crisp plan keeps parallel agents from drifting and reworking each other's changes.

### Step 2: Launch Parallel Multi-Agent Execution with `/drove`

Once the plan is confirmed, send `/drove` with a brief directive right inside the same conversation:

```text
/drove Split the confirmed plan into tasks and execute in parallel. Isolate core module changes in separate Worktrees, make sure unit tests pass, and assign a heterogeneous model for independent code review.
```

After you send that message, **your main agent takes over the entire orchestration automatically—no manual `plan.yaml` editing or scheduling commands needed**:
1. The main agent decomposes the plan into a task Directed Acyclic Graph (DAG) with dependencies, optionally using **`forkFrom`** to pass warm context already explored in your main session straight to downstream Workers so they don't re-read the repo cold;
2. Drove automatically injects a minimal, schema-enforced **3-tool `drove-worker` MCP** (`drove_finish`, `drove_ask`, `drove_context`) into each Worker, eliminating shell-quoting bugs and forgotten task submissions;
3. Every `writable`, `scoped_write`, and `exec` task always runs inside an isolated **Git Worktree**. Standard Git tasks share [Pair Mode's workspace baseline rules](/en/guide/03-headless-acp-agents/#62-five-core-engineering-mechanisms-of-pair-mode). Parallel tasks ready in the same batch share one immutable baseline, while downstream tasks recapture accepted upstream changes when they start. Whenever a task produces changes, `h2 drove wait` returns `awaiting_approval` and holds dependent tasks until the Coordinator decides;
4. When a sub-worker asks a blocking question, the control plane drafts a suggested reply by default (`questionMode: "draft"`) so your main agent can answer routine technical questions first; for genuine product or architectural trade-offs that require your call, your main agent summarizes the context and asks you directly in chat.

:::note
**Dead-Loop Protection (Three-Stage Review Circuit Breaker)**: If a task fails code review twice in a row, Drove automatically trips the circuit breaker and hands the fix directly to your **main agent**, allowing only 1 final re-review afterward. If disagreements remain after that final check, Drove hard-trips immediately and reports the full history of findings and recommended options for your decision (targeted fix or wrap up)—never burning quota in an endless background loop.
:::

#### Validating Plans Before Submission

When submitting a plan file, update Core on the target machine first, then preview tasks and dependencies before launching (`--validate-only` is an alias for `--dry-run`):

```bash
h2 drove plan --file plan.yaml --dry-run
h2 drove plan --file plan.yaml
```

Dry-run validates the workspace and dependency graph without creating a Run, changing the active Run, or starting tasks. Forward references within the same batch are supported; static `foreach` expands during preview (referencing a group name waits for every expanded task), while dynamic `foreachFrom` previews the template and expands once its source task succeeds.

- `when: {task: check, path: ok, equals: true}` automatically waits for `check` without duplicating `deps`, marking the task `skipped` unless `check` succeeds with boolean `ok == true`.
- Duplicate keys, unknown roles, missing references, or dependency cycles reject the entire submission (reporting the cycle path, e.g., `build -> test -> build`). Batch `h2 drove add` likewise validates the combined existing + new graph atomically.
- Declaring `outputSchema` on `kind: exec` requires stdout to emit valid matching JSON before verification or candidate pinning proceeds. Exec tasks also support inline `review` (receiving the candidate patch plus up to 4096 chars of stdout—keep secrets out of stdout); omit `keepRegressionTests` on exec tasks.

#### Automatic Run Verification on Completion

By default, the Coordinator finishes a Run via `h2 drove complete RUN`. To have Core verify and finalize automatically once all tasks and approvals settle, set a Run-level `verify` command and opt into `goal.autoComplete`:

```yaml
verify: npm test
goal:
  autoComplete: true
  autoRepair: true
  maxRounds: 2
```

- Enabling `autoComplete: true` requires a non-empty top-level `verify` command and runs independently of any active `wait` client once at least one task succeeded, remaining tasks succeeded or conditionally skipped, and no messages, review disputes, or candidate approvals remain open.
- With `autoRepair: true`, verification failures can spawn up to `maxRounds` (default 2) repair tasks whose candidates still require normal approval. If repair rounds exhaust, verification is interrupted, or the graph mutates mid-check, inspect `lastFailure` and run `h2 drove complete RUN` explicitly.
- Use `h2 drove wait RUN` between decisions, or `h2 drove wait RUN --now --json` immediately after reconnecting, and always check `run.status`, `run.pauseReason`, and `run.verifiedAt`:

| `nextActions[].kind` | Coordinator Action |
| --- | --- |
| `reply`, `inspect_message` | Inspect or reply to a question/notification by `messageId` |
| `inspect_integration` | Interrupted merge—compare `HEAD`, working tree, and pinned candidate diff before acting |
| `inspect_candidate` | Run `h2 drove diff TASK` and verify target branch state before merging or rejecting |
| `takeover`, `resolve_review`, `user_decision` | Take over rework in the isolated checkout, resolve review, or escalate to the user |
| `inspect_task`, `retry_reverted`, `inspect_run` | Diagnose failed tasks, reverted landings, or cancellation records |
| `inspect_verification` | Inspect Run verification failure details, fix, and run `h2 drove complete RUN` |
| `wait`, `verifying` | Continue waiting for tasks or Run verification to settle |
| `complete` | Run manual finalization via `h2 drove complete RUN` |
| `paused`, `inactive`, `done` | Check pause reason, cancellation/archive state, or final outcome |

#### Recovering Long Runs & Handling Failures

Use `h2 drove recap RUN --limit 12 --json` (`1..=50`, prioritizing user decisions and Coordinator takeovers) to recover the objective, task summaries, open questions, verification state, and `nextActions`. Check `omitted` counts and call `h2 drove wait RUN --now --json` whenever items were truncated. Failed attempts attach `attemptId`, `failureKind`, summary,verify log ID, and a `recommendation`:

| Recommendation | Handling |
| --- | --- |
| `retry` | Verify side effects after timeouts/crashes, then run `h2 drove retry TASK --from-attempt ATTEMPT` (stale attempts are rejected) |
| `repair` | Inspect verification or schema errors and pass `--hint` guidance for the next Worker |
| `replan` | On recurring failures, quota exhaustion, or reported blockers, adjust dependencies/scope with `edit`, `add`, or model routing |
| `inspect` | Inspect the retained checkout, conflicts, and side effects before acting |

#### Continuous Scheduling & Opt-In Recovery

Core schedules in the background even if `wait` exits. You can opt into durable decision reminders and bounded idempotent failure recovery in your plan:

```yaml
goal:
  reminders: true
  recovery:
    build:
      idempotent: true
      retryOnce: true
    fix:
      idempotent: true
      repairHint: "Check interface invariants first, then fix the failing validation fields."
      after: [prepare]
      split:
        - "Reproduce the failure and add a regression test."
        - "Fix the field mapping."
```

- With `reminders: true`, unacknowledged decisions trigger reminders starting after ~15s (backing off up to 5m, persisted across Core restarts). Acknowledge the current notice after reviewing `recap` via `h2 drove ack-notice RUN NOTICE` (acknowledging does not approve or answer anything).
- If the original Coordinator closes and pauses the Run with `coordinator_closed`, a new live local session can take over via `h2 drove resume RUN --takeover`.
- Only tasks explicitly marked `idempotent: true` may declare `goal.recovery.<task>`: after normal Worker retries exhaust, the scheduler can add at most one `retryOnce`, one `repairHint` (Agent tasks only), and one `after` / `split` decomposition (up to 4 serial subtasks inheriting scope, verify, and review gates).
- Incremental polling via `h2 drove recap RUN --since-ms 0 --budget-bytes 32768 --json` (`4096..=131072`) returns `cursorMs` alongside `metrics` (duration, P95, retries, dependency wait, queue time, token usage, and `pricedAttempts` known cost).

#### Risk-Graded Batch Review & Approval

`h2 drove candidates RUN --json` displays up to 8 pinned candidates per page with diffs, risk reasons, and batch eligibility (`--offset` paginates via `nextOffset`). Batch approval is controlled by `goal.batchApproval`:

| Policy | Eligible for Explicit Batch Approval |
| --- | --- |
| `off` (default) | Inspect pages together, but approve each candidate individually |
| `low` | Task-verified plain Markdown or text edits whose paths were explicitly listed in `files` |
| `medium` | Also allows common verified source files (e.g., Rust, TypeScript, Python) within declared scope |

Use `goal.individualPaths: [finance, docs/release.md]` (repo-relative, no trailing slash or globs) to force individual review on sensitive paths. Deletions, suspected credentials/permissions/dynamic-exec changes, agent instruction files (`AGENTS.md`, `CLAUDE.md`), binaries, mode changes, unverified or out-of-scope edits, non-Git candidates, and patches exceeding 8 files or 64 KiB always require individual approval. After reading each eligible patch, write 1–8 selected `{taskId, candidate, reviewId}` entries to a Coordinator-owned file and run:

```bash
h2 drove approve RUN --file reviewed.json
# If a batch stops mid-way on an error, refresh candidates and resume remaining items:
h2 drove approve RUN --resume BATCH --file remaining.json
```

#### Disposable Verification Worktrees

Task verification (against the pinned candidate), parallel replay verification (against the combined tree before merge), and Run verification all execute inside **fresh disposable Git worktrees** preserving project subdirectories, then discard temporary build outputs afterward. If a verification command mutates tracked inputs or `HEAD`—or if workspace sources change while `h2 drove complete` is running—Drove fails with `workspace_changed` rather than marking a drifted tree verified (`run.finalization.verifiedTreeSha` records the verified Git tree on success).

### Step 3: Add Work Mid-Flight with `/drove-add`

A Drove Run is still running—or just entered Completed state—and you suddenly realize you need one more test, a doc tweak, or a small lint fix?

No need to start a new Run. Just send `/drove-add` in the main agent conversation:

```text
/drove-add Also update the corresponding section in the user guide, and have the tester add a regression test for invalid inputs.
```

Drove hot-appends the new tasks into the current Run and **directly reuses warm-idle Workers of the matching role**, skipping cold starts while preserving their loaded context.

### Step 4: Visual Supervision — Desktop Sidebar Tree + Drove Web Canvas

Throughout execution, you have two zero-friction live observation surfaces:
- **Bottom-left Agents Tree in Herdr2 Desktop**: Every Worker (`a*`) spawned by Drove nests neatly under its parent Coordinator agent, displaying live status and elapsed time; click any sub-worker to **Peek** at the exact files it is reading and the lines it is changing.
- **Drove Web Visual Orchestration Canvas**: Click **Open Drove Web** at the top right of **Settings → Drove** (or open `http://127.0.0.1:7799` directly in your browser) for a bird's-eye view of the entire DAG.

---

### Multi-Repository AOSP Harness Tasks

When a task populates `delivery.harnessBase`, `delivery.harnessHash` is the pinned multi-repository manifest digest required for approval. Inspect the pinned diff via `h2 drove diff`, then approve with that digest—Harness verifies every repository before fast-forwarding each one to its reviewed commit, and records per-repository pre/post commits in `harnessReverts` on rollback.

## 3. Drove Web Visual Orchestration Workbench

Drove ships with a lightweight, zero-intrusion Web orchestration workbench (listening on `http://127.0.0.1:7799` by default; customize the port via `H2_DROVE_PORT`; when connected to SSH remote hosts, it also aggregates remote `<machine>/<run_id>` runs and forwards live SSE event streams). The Web UI focuses on **observability, diagnostics, and targeted controls (such as pausing/resuming a Run or stopping a misbehaving Worker)**, while keeping core business decisions and replies anchored in your main agent conversation.

### 3.1 Global Chrome & 7 Dedicated Workbench Views

Opening Drove Web presents a three-part fixed layout:
- **Left Run List & Trash**: Switch between all Running and Completed Runs (including remote-host Runs), with support for renaming, drag-and-drop reordering, and moving to Trash (restorable anytime).
- **Top Global Navigation & Overview Bar (with `RunBriefing` Global Narrative Briefing)**:
  - Row 1 holds the **7 dedicated workbench tabs** (with live count badges), plus a top-right bilingual toggle (`中文 / EN`) and theme switcher (`System / Light / Dark`);
  - Row 2 is the **Live Run Overview Strip & `RunBriefing`**: alongside total tasks, dependencies, Workers/Reviewers, active alerts, and the global **Pause / Resume** button, it renders a live narrative briefing generated on debounced events by control-plane Core AI with **server-enforced validation of real entity references** (a one-line progress headline, parallel workstreams, risks & items needing attention—click any entity badge to jump straight to that Task, Worker, or Message);
  - Row 3 provides **dual-row smart filter pills**: on the left, filter by `Needs Review / No Review`, the 6 lifecycle stages (`design` / `core` / `ui` / `verify` / `docs` / `cleanup`), and `Auto-Repairing`; on the right, jump straight to active anomalies (`Review Rejected` / `Verify Failed` / `Task Failed` / `Unanswered Questions`) to pinpoint problem tasks immediately.

| Tab | Role | When to Open It |
| --- | --- | --- |
| **Graph** | Live global DAG topology canvas | Get a bird's-eye view of squad assignments, upstream/downstream dependencies, and current bottlenecks |
| **Coordinator** | Master architect workbench | Track global token/cost budget progress, host interaction stream, message threads, and stall diagnostics |
| **Tasks** | Task spec & verification workbench | Inspect a single task's acceptance criteria, AI-compressed summary / full report, Verify logs, and AI deep diagnostics |
| **Workers** | Live execution fleet workbench | Monitor each Worker's model, context usage, write-permission boundaries, and live tool-call stream |
| **Reviews** | Heterogeneous code review view | Compare author vs. independent reviewer models (`static / breaker / hybrid`), round-by-round timelines, diffs, and circuit-breaker state |
| **Daemon** | Daemon & control-plane audit console | Check Daemon health, control-plane AI connectivity, 7 policy switches, separate AI billing, and the live event stream |
| **Roles** | Role routing matrix & profiles | Audit `Architect` and specialist permission boundaries, candidate model chains, specialty tags, and historical success-rate profiles |

---

### 3.2 Graph: Live DAG Topology Canvas

In **Graph**, both the orchestration fleet and the task pipeline share a single zoomable canvas:

![Drove Web live DAG orchestration canvas](/images/docs/15-drove-web-dag.png)

Key highlights and interaction tips:
- **Three functional zones**:
  - **Left Orchestration & Execution Fleet Zone**: Anchored on the far left by the single global **Architect · Coordinator** node, fanning out rightward to role-grouped Worker fleets (Coders, Testers, Technical Writers, Researchers, etc.);
  - **Bottom-Left Independent Review Zone**: Groups independent reviewers (`R#`), physically separated from task authors;
  - **Right Task Pipeline Zone**: Arranges all task cards by topological layer, showing each task's live sub-stage (`Coding` / `Verifying` / `Reviewing R 1/2` / `Reworking` / `Merging`) and resource consumption.
- **Reading the bottom edge legend**:
  - `Gray arrow` = upstream incomplete, downstream waiting; `Green arrow` = upstream complete and unblocked; `Dashed data branch` = depends on upstream task outputs (outputs > 512 B automatically convert to `@task:<key>#data` `#ref` pointers sliced on demand);
  - `Blue dashed line` = dispatched by Coordinator; `Fork dashed line` = warm context fork inheritance (`forkFrom`); `Execution edge` / `Review edge` link specific Workers and Reviewers to tasks.
- **High-frequency interactions**:
  - Top toolbar supports **Horizontal / Vertical** orientation toggles, **Re-layout**, and visibility toggles for `Workers`, `Reviewers`, `Execution edges`, and `Review edges`;
  - Click any Worker or task node to highlight its connected upstream/downstream chain and open a quick-inspect drawer; click a stage pill to spotlight only nodes in that stage;
  - When an issue occurs, a red **`! Action Needed`** alert bar appears above the canvas—click any item to jump straight to the failing source.

---

### 3.3 Coordinator Workbench: Budgets, Comms & Stall Diagnostics

Switch to **Coordinator** to monitor overall Run health from the orchestrator's perspective:

![Drove Web Coordinator workbench](/images/docs/17-drove-web-coordinator.png)

- **Left Budget & Pending Panel**: Top progress bars track the current Run's **token usage and estimated cost** against budget caps (separating Worker spend from control-plane AI spend); the bottom **Pending Items** queue aggregates all failed reviews, failed verifications, failed tasks, and unanswered questions.
- **Four switchable sub-views**:
  1. **Host Interaction Stream**: Replays the main agent's session log; toggle **Full Details** in the top right (off by default to hide verbose tool calls and surface only key human-agent decisions, or expand on demand for deep inspection);
  2. **Orchestration Comms**: Threads together all Worker questions, Coordinator replies, shared contract slot publications (`#contract:<seq>`), and system escalations;
  3. **Stall & Pending Diagnostics**: Automatically flags zero-progress stalls and long-unanswered blockers;
  4. **Final Verification & Config**: Inspects the Run goal, concurrency cap, final Verify status, and Auto-Repair turn consumption.

---

### 3.4 Tasks Workbench: Spec, Verify Logs & AI Deep Diagnostics

Click any task card on the canvas, or switch to the top **Tasks** tab, to enter the per-task inspection and troubleshooting view:

![Drove Web Tasks detail workbench](/images/docs/16-drove-web-tasks.png)

- **Left Status-Filtered List**: Quickly filter by `All` / `Running` / `Pending` / `Completed` / `Failed & Blocked`; each card displays its stage, assigned Worker (`W#`), tokens, and cost.
- **Right Structured Details**:
  - **Five-Part Spec**: Clearly presents the task's `Goal`, `Changes`, `Constraints`, `Ownership`, and `Acceptance` criteria;
  - **Dual Result View**: Defaults to **Compact Summary (AI Compressed)** so you grasp the outcome in 3 seconds, with a one-click **Full Report** toggle for the raw delivery write-up;
  - **Topology Dependencies, Branches & Rules**: Lists Worktree isolation policy, upstream dependencies, and all downstream cascading tasks;
  - **Attempt History & Troubleshooting**: Scroll down to inspect each Attempt's execution trace and **raw Verify gate logs**. If a task fails, click **AI Deep Diagnose** to pinpoint root causes, or click **Locate in Graph** at the top right to jump back to its position in the DAG.

---

### 3.5 Workers Workbench: Live Fleet Status & Layered Permission Guardrails

Switch to **Workers** to monitor every sub-agent like a live production line:

![Drove Web Workers workbench](/images/docs/18-drove-web-workers.png)

- **Two-Dimensional Filters**: Filter on the left by both status/identity (`All / Active / Ended / Author (W#) / Reviewer (R#)`) and specific role (`Coder / Tester / Technical Writer / Reviewer / Researcher`); a progress bar at the bottom of each card shows that Worker's context-window utilization percentage.
- **Runtime & Permission Transparency**: The right-hand **Runtime & Context** card shows the bound agent, model, thinking effort, cumulative tokens, Attempt count, working directory, and—most importantly—the **Allowed Write Scope** (enforced jointly by **pre-tool path interception + submission baseline diff validation + OS sandboxing**).
- **Associated Tasks & Live Interaction Stream**: The upper-right section lists all tasks handled by this Worker along with its **context fingerprint** (code domain tags + key files); below, switch between **Orchestration Comms / Attempts / Interaction Stream** (streaming every reasoning step and tool call live). If an active Worker goes off the rails, click **Stop** directly to cut losses immediately.

---

### 3.6 Reviews Tab: `static | breaker | hybrid` Heterogeneous Cross-Review Loop

Switch to **Reviews** to supervise every critical task gated by independent code review:

![Drove Web Reviews page](/images/docs/19-drove-web-reviews.png)

- **Three Heterogeneous Review Modes**:
  - **`static` (Read-Only Static Review)**: An independent heterogeneous model audits candidate diffs and architectural invariants inside a read-only sandbox snapshot;
  - **`breaker` (Destructive Falsification Review)**: Spawns a `scoped_write` heterogeneous Breaker Worker inside a disposable isolated Worktree (restricted strictly to `testPaths` while production source files remain locked read-only) to write adversarial boundary/concurrency tests, then runs `verifyCmd` independently in the daemon—if a real assertion failure is triggered, the patch is rejected with the failing reproducer attached;
  - **`hybrid` (Falsification + Static Dual Review)**: Runs `breaker` destructive falsification first, followed by `static` architectural review.
- **Author vs. Reviewer Side-by-Side Comparison**: The right side places the **Author (`W#`)** and **Reviewer (`R#` independent review)** cards next to each other so you can verify **heterogeneous models** at a glance (for example, `antigravity · gemini-4-carbon` authoring and `codex · gpt-6.1-sol` reviewing with a green `Heterogeneous Review` badge), alongside submission and rework counts and the current round (e.g., `Round 1/2`).
- **Complete Review Timeline & Diffs**: Below, switch between **Review Loop Timeline (Process & Diff)** and **Reviewer Session Stream** to trace each round's candidate submission, Findings list, code diff slices, rework commits, and any **Review Circuit Breaker** handoffs to the Coordinator and final re-review records.

---

### 3.7 Daemon Control Plane & Role Routing Matrix

Switch to **Daemon** and **Roles** to inspect every runtime detail of the scheduling engine and control-plane AI:

![Drove Web Daemon control plane](/images/docs/20-drove-web-daemon.png)

- **Four-Panel Daemon Control Plane**:
  1. **Daemon Process Status**: Real-time monitoring of the background daemon PID, version, and uptime;
  2. **Control-Plane AI Assist**: Shows the active Core AI model, thinking effort, endpoint URL, key source, and **circuit-breaker state (Closed Healthy / Open Cooling Down)**, with an on-demand **Test Connection** button;
  3. **7 Control-Plane AI Policy Switches (with Default Engineering Values)**: Verify `Verify Failure Summary`, `Handoff Context Compression`, `Auto Run Naming`, `Task Semantic Enrichment`, `Write-Conflict Policy (default auto_worktree)`, `Question Triage Mode (default draft)`, and `Loop Detection (default steer_once)` at a glance;
  4. **Current Run Control-Plane AI Usage**: Tracks control-plane AI calls, cache-hit tokens, and cost separately so they never mix with Worker coding spend.
- **Live Control-Plane Workflow Event Stream**: Chronologically logs every AI decision, gate verdict, write-conflict check, Worktree integration, and review circuit-breaker event with multi-dimensional filters and direct jump links to the associated `Task`, `Worker`, or `Message`.
- **Roles Tab (Role Routing Matrix)**: Summarizes the single host `Architect` and every specialist role's permission boundaries, default thinking effort, candidate model priority chains, specialty tags, and historical metrics (success rate, average duration, retry rate).

:::tip
**Explore the Entire UI Risk-Free First**: Want to tour all 7 Drove Web workbenches before launching a real multi-agent run? Open `http://127.0.0.1:7799/?mock=1` in your browser to load built-in **demo data** (indicated by a green `Demo Data` badge in the top right)—Graph, Coordinator, Tasks, Workers, Reviews, Daemon, and Roles are all fully interactive!
:::

---

## 4. Under the Hood: Drove's Six Core Engineering Safeguards

To see everything `/drove` orchestrates behind the scenes, here is the end-to-end workflow diagram:

![Drove multi-agent DAG orchestration and gate loop](/images/docs/diagram-drove-dag-workflow.svg)

Six core safeguards:
1. **Minimal 3-Tool `drove-worker` MCP**: Dynamically injects `drove_finish` (with the task's `outputSchema` inlined), `drove_ask`, and `drove_context` into every specialist Worker—eliminating complex JSON shell-escaping errors and forgotten submissions.
2. **Dual-Layer Pre-Execution Permission Guards + OS Process Sandboxing**: `readonly` and `scoped_write` roles intercept out-of-bounds write paths in milliseconds at both the ACP permission layer and CLI `PreToolUse` hooks, reinforced by OS sandboxes (Linux `bwrap` / macOS `sandbox-exec` / Windows Restricted Token) and baseline tree diff validation upon submission.
3. **`forkFrom` Warm Context Inheritance & In-Place Model Failover**: Clones session context from the Coordinator or an upstream task with automatic Worktree path rewriting; on 429 rate limits, supports same-adapter `h2 drove route --in-place` live model switching without losing progress, or cross-adapter trajectory handover.
4. **`#ref` Pointer-First Context & `#contract` Shared Contract Slots**: Large upstream outputs fold automatically into `@task:<key>#data` pointers sliced on demand via `jsonPath`, while concurrent tasks align on shared interface definitions through ordered `#contract:<seq>` slots.
5. **Coordinator-Approved Candidate Integration**: On each turn, the Coordinator receives a concise summary of worktree paths, task states, changed files, and advisory overlap warnings.
   - Use `h2 drove diff --all --run RUN` to summarize active, pending, and retained worktrees across the Run, and `h2 drove diff TASK --live` to inspect live edits (including untracked files) without mutating the pinned candidate.
   - Always inspect `h2 drove diff TASK` before integrating. `merge`, `merged`, `reject`, and `rollback` all require `--candidate <SHA|DIGEST>` matching the inspected diff (`merged` also requires `--commit <LANDED_SHA>`).
   - `h2 drove merge TASK --candidate SHA` integrates the candidate while preserving unrelated staged, unstaged, and untracked files (snapshot merges apply only the Worker delta without moving `HEAD` or touching the Git index; when parallel landings advance the baseline, Core replays the delta and reruns task verification in an isolated worktree first).
   - `h2 drove reject TASK --candidate SHA --reason "..."` sends the retained checkout back for rework. `h2 drove rollback TASK --candidate SHA` discards pending candidates, reverses snapshot deltas, or reverts isolated Git commits—requiring active or landed downstream dependents to be resolved/reverted in reverse dependency order first (`downstream_busy`), clearing stale Run verification proofs, and returning the `invalidated` dependent list while preserving independent tasks.
   - Post-verify/review drift blocks integration, and cancellation is refused (`merge_in_progress`) once integration begins. Reused Workers whose context reaches 65% are rotated to a fresh or healthier session; failed Git attempts save filtered snapshots under `refs/herdr2/recovery/<attempt_id>`; and `git config --local herdr2.workerCache true` persists per-worktree Cargo, Go, and npm caches.
6. **`static | breaker | hybrid` Heterogeneous Review & Three-Stage Circuit Breaker**: Combines heterogeneous read-only code review with destructive falsification testing, backed by a hard three-stage circuit breaker to protect token budgets.

---

## 5. Appendix: Common `h2 drove` CLI Quick Reference (Troubleshooting & Scripting)

> In normal daily use, your main agent invokes these commands automatically behind `/drove` and `/drove-add`—**ordinary users never need to type them by hand**. Keep this reference handy for pure-SSH troubleshooting, editing unstarted tasks, or scripting automation.

```bash
h2 drove plan --file plan.yaml --dry-run            # Validate full task graph, refs, and cycles without creating a Run
h2 drove ls                                         # List all Runs
h2 drove show                                       # Show task states, RunBriefing, circuit-breaker stage, and warm Workers
h2 drove wait <run_id> --now --json                 # Immediately read outstanding nextActions and status after reconnect
h2 drove recap <run_id> --limit 12                  # Bounded recovery snapshot of blockers, recommendations, and metrics
h2 drove diff --all --run <run_id>                  # Summarize changed paths and overlaps across isolated worktrees
h2 drove diff <task_key>                            # Inspect pinned candidate patch (add --live for current worktree)
h2 drove merge <task_key> --candidate <sha>         # Explicitly integrate the reviewed candidate SHA or Harness digest
h2 drove reject <task_key> --candidate <sha> --reason "..."  # Return retained checkout for rework
h2 drove rollback <task_key> --candidate <sha>      # Discard pending work or revert landing and list invalidated dependents
h2 drove candidates <run_id> --json                 # Paginate pinned patches, risk reasons, and batch eligibility
h2 drove approve <run_id> --file reviewed.json      # Batch-merge 1–8 explicitly reviewed low/medium-risk candidates
h2 drove web                                        # Open or print the Drove Web URL (http://127.0.0.1:7799)
h2 drove inspect <task_key_or_id>                   # Inspect detailed execution and review history for a task
h2 drove edit <task_key> --verify "cargo test"      # Edit spec, deps, Worktree policy, or timeout on an unstarted task in-place
h2 drove route <task_key> --model <m> --in-place    # Hot-switch an active Worker to a fallback model in-place on rate limits
h2 drove pause <run_id>                             # Pause scheduling of new tasks
h2 drove resume <run_id> --takeover                 # Resume execution (or take over a coordinator_closed Run)
h2 drove retry <task_key_or_id> --from-attempt <a>  # Safely retry a specific failed attempt identified by recap
h2 drove cancel <task_key> --skip-ok                # Cancel a single task and unblock downstream dependents instead of cascading skip
h2 drove cancel <run_id>                            # Cancel an entire Run
```

---

**Previous**: [← 04. Global Core AI, Polish & Prediction, Handoff & Checkpoints](/en/guide/04-handoff-checkpoints-and-ai/) | **Next**: [06. Remote Hosts, Feishu IM Bots, Deep Customization & Automated QA →](/en/guide/06-remote-customization-and-qa/)
