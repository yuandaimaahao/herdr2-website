---
title: "Drove Architecture Inside Herdr2"
description: "Architecture of Drove (v2.0.44), the native single-daemon multi-agent DAG orchestrator inside Herdr2."
---
Drove is the multi-agent DAG orchestrator built natively inside `herdr2` (`herdr-core/crates/herdr2/src/drove/`), combining single-daemon Rust execution with the Herdr2 Desktop UI (`herdr-app`) and the 7-tab observability workbench (`drove-web/`).

---

## 1. Single-Daemon Design (Zero External Node/acpx Processes)

All orchestration runs inside the existing `herdr2` daemon (`DroveRuntime`):

- **State & Secrets (`~/.local/state/herdr2/<session>/drove/`)**:
  - `state.json`: atomic persisted state for Runs, Tasks, Workers, Attempts, Messages, `ContractPost` entries, `RunBriefing`, and DaemonEvents (`store.rs`).
  - `items/<worker_id>.jsonl`: append-only worker transcript items streamed over SSE.
  - `secrets/` (`0700`): `ai.key` (`0600`) and `coordinator.token` (`0600`), plus `artifacts/` (`verify-*` logs and `review-*.patch` diffs).
- **Config (`~/.config/herdr2/drove.json`)**:
  - Stores role bindings (`coder`, `tester`, `writer`, `illustrator`, `reviewer`, `researcher`, plus custom roles), control-plane AI Assistant settings (`enabled`, `baseUrl`, `model`, and policy switches defaulting to `conflictPolicy: "auto_worktree"`, `questionMode: "draft"`, `loopDetect: "steer_once"` — raw API key never written here), and optional `magpie` quota toggle (default `enabled: false`).
- **Worker Pool & Bottom-Left Agents Tree (`pool.rs`, `api/run.rs`, `mcp.rs`)**:
  - Every Drove worker spawns directly via `Core` as a headless ACP `a*` sub-agent (`name: None`, `notify: false`, `mcp_profile: Some("drove-worker")`, `parent` = coordinator `t*` or `a*`), injecting a minimal **3-tool MCP surface** (`drove_finish` with dynamic `outputSchema` inlined into `inputSchema.properties.data`, `drove_ask`, `drove_context`) while keeping `h2 drove worker` CLI fallback.
  - `dangerously_skip_permissions` is enabled only for `writable` roles; `readonly` and `scoped_write` workers route permission requests through `decide_drove_worker_permission` (`acp/mod.rs`) to auto-approve reads/`drove_*` tools and pre-emptively deny out-of-scope edits in `<0.1ms` before disk mutation.
  - **Warm Context Fork (`forkFrom: coordinator | <task_key>`)** reuses `api/handoff.rs` for same-provider native JSONL fork + `session/load` or cross-provider path-rewritten `<herdr2-handoff kind="fork">` packages.
  - **In-Place 429 Model Failover (`h2 drove route --in-place`)**: On 429/quota errors (or explicit `h2 drove route <task> --model <m> --in-place`), `try_in_place_model_failover` switches healthy live sessions (`< 75%` context) to a same-adapter fallback model via `apply_warm_config` without discarding uncommitted worktree changes.
  - Live display text uses `a.title` + `labels["drove.display"]` (`"<role> · <task_key>"` while busy, `"<role> · idle"` when warm idle) so the bottom-left **Agents** tree in `herdr-app` displays worker teams natively without running into `Agent.name` uniqueness/charset rules.
  - Completed author, worktree, and reviewer workers stay `idle` (and Git worktrees are merged and reset clean) across task completion and `h2 drove complete` for warm reuse via `h2 drove add`. Workers are closed only when the Coordinator session exits/is trashed, the user deletes/trashes the Run in Drove Web, or explicitly stopped.
  - `Core` -> `DroveRuntime` lifecycle events flow lock-free over `mpsc::UnboundedSender<PoolSignal>`, preventing lock-order deadlocks and keeping external `h2 kill <a*>` and coordinator close/trash hooks synchronized with Drove worker/attempt lifecycle.
- **Process Sandboxing (`sandbox.rs`)**:
  - **Linux (`bwrap`)**: When `bwrap` user namespaces are available, worker launches bind `<state>/drove` read-only, shadow `<state>/drove/secrets` and `<state>/secrets` with `--tmpfs`, re-bind `<cwd>` writable when it is a worktree under `<state>/drove/worktrees`, and `--ro-bind <cwd>` for `readonly` roles.
  - **macOS (`sandbox-exec`)**: When `/usr/bin/sandbox-exec` (Seatbelt) is available, worker launches run with an inline SBPL profile that denies writes to `<state>/drove`, `drove.json`, and `ai.json` (re-allowing writable worktrees under `<state>/drove/worktrees`), denies writes to `<cwd>` for `readonly` roles, and denies all reads & writes to `<state>/drove/secrets` and `<state>/secrets`.
  - **Windows (`restricted-token`)**: Worker launches run through `herdr2 __drove-sandbox -- <argv>` using Win32 `CreateRestrictedToken` (`DISABLE_MAX_PRIVILEGE` + `NT AUTHORITY\RESTRICTED` `S-1-5-12` in `SidsToRestrict`) + `CreateProcessAsUserW` + `KILL_ON_JOB_CLOSE` Job Object containment, paired with idempotent NTFS Deny ACEs for `S-1-5-12` blocking read/write on `<state>/drove/secrets` & `<state>/secrets` and blocking write on `<state>/drove`, `drove.json`, and `ai.json` (with a protected DACL on `<state>/drove/worktrees` so worktrees stay writable without mutating user repo ACLs; `readonly` workspace edits continue to be caught by `roles.rs` diff guardrails).

---

## 2. UI Split: Herdr2 App (`Settings -> Drove`) vs `drove-web`

- **`herdr-app` (`defaults/frame/settings/main.js` -> `Drove` tab)**:
  - Single control plane for configuring Drove across `This computer` and SSH-paired machines:
    - **Roles** (`Agent`, `Model`, `Thinking Effort`, `Strengths`, routing `Note`, multi-candidate Fallback chain, `Refresh Agents`, `AI Auto-Configure`, `+ Add role`).
    - **Control-Plane AI** (reuses global Core AI or overrides endpoint/model; raw secrets written to temporary local JSON files and deleted via `--file <tmp> --consume` so API keys never appear on CLI `argv`).
    - **Magpie Quota (Optional)** (`enabled` default OFF, optional gateway URL + `Test`).
- **`drove-web/` (`127.0.0.1:7799` / `H2_DROVE_PORT`)**:
  - Served directly by `herdr2`'s localhost HTTP/1.1 + SSE server (`http.rs`, `routes.rs`) from built `drove-web/dist` assets with injected `window.__DROVE_TOKEN__` (also supports standalone `?mock=1` interactive demo mode).
  - Provides 7 specialized tabs (**DAG Graph**, **Coordinator**, **Tasks**, **Workers**, **Reviews**, **Daemon Control Plane**, **Roles Matrix**) while keeping configuration writes strictly in `herdr-app` (`PUT /api/agents` & `PUT /api/ai/config` return `405 configured_in_app`).

---

## 3. Execution, Guardrails & SSH Federation

- **DAG Scheduler, Graph Validation, Continuous Recovery & Router (`scheduler.rs`, `router.rs`, `protocol.rs`)**:
  - Atomically pre-validates the complete task graph on `h2 drove plan [--dry-run]` and batch `h2 drove add` (rejecting duplicate keys, missing references, and cycles across `deps`, `when`, and `foreachFrom`); supports static `foreach`, dynamic `foreachFrom` JSON artifact expansion, `when` conditions, `triggerRule` (`all_success` / `any_success`), `kind: exec` shell steps with `outputSchema` JSON validation and inline `review`, warm same-role worker reuse (`< 65%` context threshold), and silence stall watchdogs (`loopDetect: "steer_once"`).
  - Supports `goal.autoComplete: true` automatic Run verification, bounded incremental recovery snapshots and latency/retry/cost `metrics` (`h2 drove recap`), durable across-restart reminders (`goal.reminders` + `h2 drove ack-notice`), Coordinator session takeover (`h2 drove resume --takeover`), and opt-in idempotent recovery steps (`goal.recovery.<task>`: `retryOnce`, `repairHint`, `after`, `split`).
  - Live DAG surgery via CLI/RPC: `h2 drove edit <task>` mutates unstarted (`pending`/`ready`/`skipped`/`failed`) task specs, dependencies, worktree flags, or timeouts in place; `h2 drove cancel <task> --skip-ok` detaches a cancelled task from downstream pending tasks so downstream nodes are not cascade-skipped; `h2 drove route <task> [--in-place]` overrides pending routing or hot-switches a running worker's model.
  - Coordinator wakeups (`notify.rs`) deliver terse summaries, changed-path overlap hints, and optional `questionMode: "draft"` draft replies to `t*` via `Core::pty_send` (when idle) or `a*` via `Core::send`.
- **Quality Gates, Disposable Verification, Candidate-Pinned Integration & Grounded Narrator (`roles.rs`, `verify.rs`, `integrate.rs`, `delivery.rs`, `review.rs`, `ai.rs`)**:
  - **Two-Layer Role Scope & Reviewer Isolation**: Intercepts out-of-scope writes pre-tool (`acp/mod.rs` + `h2 drove worker guard-hook`) and diffs touched workspace paths against an attempt baseline on completion (`422 role_scope_violation`), while `reviewer` uses `prompt-readonly` checks over pluggable `PatchProvider` diffs (including `worker patch-init/patch-export` multi-repo capture and truncation markers).
  - **Pointer-First `#ref` & Shared Contract Board (`protocol.rs`, `store.rs`)**: Collapses upstream `dep.result.data > 512 B` into `@task:<key>#data` pointers with JSON shape summaries + `jsonPath` slicing, and maintains Run-scoped sequenced `ContractPost` entries (`#contract:<seq>`) filtered by `channels`.
  - **Disposable-Worktree Verify Gates**: Executes task `spec.verify`, pre-merge parallel replay verification, and Run `verify` inside fresh disposable Git worktrees—discarding temporary build artifacts afterward and failing with `workspace_changed` if tracked inputs or `HEAD` mutate during verification (recording `run.finalization.verifiedTreeSha` on success).
  - **Mandatory Isolated Worktrees, `--candidate`-Pinned Approval & Risk-Graded Batch Merge (`worktree/*`, `integrate.rs`, `delivery.rs`)**: Every `writable`, `scoped_write`, and `exec` task runs in an isolated Git worktree (or multi-repo AOSP `./bin/harness candidate` checkout pinned by manifest digest `delivery.harnessHash`), sharing an immutable baseline across parallel batches (`herdr2.workspaceBase`), saving `refs/herdr2/recovery/<attempt_id>` snapshots on failure, and supporting per-worktree `herdr2.workerCache` build caches. Verified deliveries enter `awaiting_approval`: `merge`, `merged --commit`, `reject`, and `rollback` require the reviewed `--candidate` (reverting a landing clears Run verification proofs and lists `invalidated` dependents while preserving independent tasks), complemented by risk-graded 1–8 item batch approvals and `--resume` recovery (`h2 drove candidates` / `h2 drove approve` under `goal.batchApproval` and `goal.individualPaths`).
  - **Adversarial Review (`static | breaker | hybrid`)**: Supports read-only diff review (`static`), throwaway Git worktree falsification where a `ScopedWrite` Breaker writes edge-case tests inside `testPaths` and the daemon independently reproduces `verifyCmd` failures (`breaker`), or `hybrid` (Breaker followed by Static review), all governed by the 3-stage `ReviewCircuit`.
  - **Grounded Run Narrator (`RunBriefing`)**: Event-driven debounced Core AI (`run_briefing`) synthesis verified deterministically against real `Store` IDs/keys (`sanitize_and_verify_run_briefing`), surfaced in `Drove Web` (`OverviewBar`) and `h2 drove show`.
- **Multi-Machine SSH Federation (`http.rs`, `remote.rs`, `mod.rs`)**:
  - Local `h2` (`:7799`) aggregates `<machine>/<run_id>` from connected SSH daemons, proxies `<machine>/*` and `?on=<machine>` API calls via `drove.http_proxy`, relays SSE events via framed `drove.subscribe` streams, and handles `$/drove_open_web` notifications so `h2 drove web` inside SSH sessions opens the user's local browser cleanly.
