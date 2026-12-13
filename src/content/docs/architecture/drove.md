---
title: "Drove 编排引擎架构说明"
description: "Drove 原生多智能体 DAG 编排器在 herdr-core、herdr-app 与 drove-web 中的架构设计（v2.0.44）。"
---
**Drove** 是内置于 `herdr2`（[`herdr-core/crates/herdr2/src/drove/`](https://github.com/yuandaimaahao/herdr2/tree/main/herdr-core/crates/herdr2/src/drove)）的原生多智能体 DAG 编排引擎，将单守护进程 Rust 执行内核、Herdr2 桌面端控制面（`herdr-app`）与只读宏观观测工作台（`drove-web/`）融为一体。

---

## 1. 单守护进程设计（零外部 Node / acpx 进程）

所有编排逻辑直接运行在现有 `herdr2` 后台守护进程（`DroveRuntime`）内部：

- **状态与密钥目录（`~/.local/state/herdr2/<session>/drove/`）**：
  - `state.json`：原子持久化的编排状态，涵盖 Runs、Tasks、Workers、Attempts、ContractPosts、Messages 与 DaemonEvents（`store.rs`）。
  - `items/<worker_id>.jsonl`：仅追加写入的 Worker 实时事件流，通过 SSE 推送到前端。
  - `secrets/`（权限 `0700`）：保存 `ai.key`（`0600`）和 `coordinator.token`（`0600`）；另有 `artifacts/` 目录存放 `verify-*` 验收日志与 `review-*.patch` 审查补丁。
- **配置文件与默认 AI 策略（`~/.config/herdr2/drove.json`）**：
  - 存储角色绑定（`coder`、`tester`、`writer`、`reviewer`、`researcher` 及自定义角色）、极简 AI 助手配置（`enabled`、`baseUrl`、`model` 与策略开关——原始 API Key 绝不写入此文件），以及可选的 `magpie` 额度查询开关（默认 `enabled: false`）。
  - 内置开箱即用的默认智能守护策略：`conflictPolicy: "auto_worktree"`（当存在 ≥2 个并发可写任务时自动升级为隔离 Git Worktree）、`questionMode: "draft"`（AI 为 Worker 提问预拟回答草稿）、`loopDetect: "steer_once"`（检测到空转循环时自动排队投递一次纠偏提示），并默认启用 `runNarrator`、`autoTitle`、`verifyDigest`、`handoverCompact` 与 `taskEnrich`。
- **Worker 进程池、`drove-worker` 精简 MCP 与左下角智能体树（`pool.rs`、`api/run.rs`、`mcp.rs`）**：
  - 每个 Drove Worker 均通过 `Core` 直接派生为无头 ACP `a*` 子智能体（`name: None`、`notify: false`、`mcp_profile: Some("drove-worker")`、`parent` 指向编排者 `t*` 或 `a*`），自动注入仅含 **3 个工具**的精简 MCP 协议面（带动态 `outputSchema` 校验的 `drove_finish`、`drove_ask`、`drove_context`），同时完整保留 `h2 drove worker` CLI 回退通道。
  - 仅对 `writable` 全写角色开启 `dangerously_skip_permissions`；`readonly` 与 `scoped_write` 受限角色的权限请求统一路由至 `decide_drove_worker_permission`（`acp/mod.rs`），自动放行只读工具与 `drove_*` 工具，并在落盘修改前以 **`<0.1ms`** 延迟先发拒止越界写入。
  - **温热上下文分叉（`forkFrom: coordinator | <task_key>`）与 429 原地模型热切**：复用 `api/handoff.rs`，同 Provider 下执行原生 JSONL 分叉 + `session/load`，跨 Provider 下注入重写工作区路径的 `<herdr2-handoff kind="fork">` 上下文包；当运行中遇到 `429` 或额度耗尽错误时，`try_in_place_model_failover` 会对健康存活会话（上下文占用 `< 75%`）通过 `apply_warm_config` 原地切换至同一适配器的备选模型，不丢弃 Worktree 内尚未提交的改动。
  - 实时展示文本结合 `a.title` 与 `labels["drove.display"]`（忙碌时显示 `"<role> · <task_key>"`，热待命时显示 `"<role> · idle"`），使 `herdr-app` 左下角 **智能体（Agents）** 树能够原生分组呈现 Worker 车队，同时避免触发 `Agent.name` 的唯一性或字符集限制。
  - 任务完成及 `h2 drove complete` 后，作者、Worktree 与审查员 Worker 会保持 `idle` 热待命状态（对应的 Git Worktree 会完成合并并重置干净），便于通过 `h2 drove add` 秒级复用上下文。仅当编排者会话退出/移入回收站、用户在 Drove Web 中删除/回收该 Run，或显式停止 Worker 时才会关闭回收。
  - `Core` → `DroveRuntime` 的生命周期事件通过无锁 `mpsc::UnboundedSender<PoolSignal>` 传递，从根源避免锁顺序死锁，并保证外部 `h2 kill <a*>` 与编排者关闭/回收钩子与 Drove Worker/Attempt 生命周期完全同步。
- **操作系统级进程沙盒（`sandbox.rs`）**：
  - **Linux（`bwrap`）**：在支持用户命名空间的环境下，Worker 启动时以只读方式挂载 `<state>/drove`，用 `--tmpfs` 遮蔽 `<state>/drove/secrets` 与 `<state>/secrets`，当 `<cwd>` 位于 `<state>/drove/worktrees` 下时重新绑定为可写，对 `readonly` 角色则强制 `--ro-bind <cwd>`（对外部 AOSP 源码符号链接同样强制只读绑定）。
  - **macOS（`sandbox-exec`）**：当 `/usr/bin/sandbox-exec`（Seatbelt）可用时，通过内联 SBPL 策略禁止写入 `<state>/drove`、`drove.json` 和 `ai.json`（仅对 `<state>/drove/worktrees` 下的工作树重新放行写入），禁止 `readonly` 角色写入 `<cwd>` 及外部 AOSP 符号链接目标，并彻底禁止读写 `<state>/drove/secrets` 与 `<state>/secrets`。
  - **Windows（`restricted-token`）**：通过 `herdr2 __drove-sandbox -- <argv>` 调用 Win32 `CreateRestrictedToken`（`DISABLE_MAX_PRIVILEGE` + `NT AUTHORITY\RESTRICTED` `S-1-5-12`）与 `CreateProcessAsUserW` 及 `KILL_ON_JOB_CLOSE` Job Object 托管，同时为 `S-1-5-12` 幂等设置 NTFS Deny ACE，阻止读写 `<state>/drove/secrets` 和 `<state>/secrets`、阻止写入 `<state>/drove`、`drove.json` 和 `ai.json`（对 `<state>/drove/worktrees` 设置受保护 DACL 以保持 Worktree 可写且不修改用户仓库 ACL；`readonly` 角色越界编辑同时受工具前拦截与 `roles.rs` Diff 护栏双重保护）。

---

## 2. 界面职责拆分：Herdr2 桌面端（设置 → Drove）vs 只读 `drove-web`

- **`herdr-app`（`defaults/frame/settings/main.js` → `Drove` 标签页）**：
  - 统一配置本机与已配对 SSH 远程主机的唯一控制面：
    - **角色配置（Roles）**：配置 `Agent`、`Model`、思考强度（`Thinking Effort`）、多候选备选顺延（`Fallback`）与新增自定义角色（`+ Add role`）。
    - **全局 AI 助手（AI Assistant）**：配置 `enabled`、服务地址（`Service URL`）、掩码 `API Key`、保存与连通性测试（不绑定特定厂商预设）。
    - **Magpie 额度监控（可选）**：默认关闭，按需配置网关地址与连通性测试。
  - 写入密钥时先落盘到本机临时 JSON 文件，并立即通过 `--file <tmp> --consume` 消费删除，确保 API Key 永不出现在进程命令行 `argv` 中。
- **`drove-web/`（`127.0.0.1:7799` / `H2_DROVE_PORT`）**：
  - 由 `herdr2` 内置的本机 HTTP/1.1 + SSE 服务（`http.rs`、`routes.rs`）直接托管，自动注入 `window.__DROVE_TOKEN__`。
  - 专注全局只读观测与诊断：顶部 `OverviewBar` 实证简报、实时 DAG 编排画布、Worker 流式输出、审查 Diff 补丁、Verify 验收日志及只读角色矩阵画像（`PUT /api/agents` 与 `PUT /api/ai/config` 返回 `405 configured_in_app`）。

---

## 3. 执行调度、双重护栏、实证战报与多机 SSH 联邦

- **DAG 调度器、整图预检、持续恢复与路由器（`scheduler.rs`、`router.rs`、`protocol.rs`）**：
  - 提交或批量追加（`h2 drove plan [--dry-run]`、`h2 drove add`）前先对整张依赖图做原子校验，拦截重复任务键、缺失引用及跨 `deps` / `when` / `foreachFrom` 的循环依赖；支持静态 `foreach`、基于 JSON 产物的动态 `foreachFrom` 展开、`when` 条件表达式、`triggerRule`（`all_success` / `any_success`）、带 `outputSchema` JSON 校验与内联 `review` 的 `kind: exec` Shell 步骤、就地编辑未启动任务（`h2 drove edit`）、运行中原地模型热切（`h2 drove route --in-place`）、同角色热 Worker 复用（上下文 `< 65%`）以及静默停滞看门狗。
  - 支持 `goal.autoComplete: true` 自动 Run 级验收、有界增量恢复快照与成本/P95 指标统计（`h2 drove recap`）、跨重启持久化决策提醒与确认（`goal.reminders` + `h2 drove ack-notice`）、主控关闭后的会话接管（`h2 drove resume --takeover`），以及面向幂等任务的有界自愈授权（`goal.recovery.<task>`：`retryOnce`、`repairHint`、`after`、`split`）。
  - 编排者唤醒（`notify.rs`）在 `t*` 空闲时通过 `Core::pty_send`、或向 `a*` 通过 `Core::send` 投递精炼状态摘要与改动路径重叠提示。
- **质量门禁、一次性临时检出验收、固定候选合入与实证简报引擎（`roles.rs`、`verify.rs`、`integrate.rs`、`delivery.rs`、`review.rs`、`ai.rs`）**：
  - **双层角色写范围护栏与审查员只读约束**：`researcher`（`readonly`）与 `scoped_write` 在工具调用前即时拦截越界编辑（ACP `decide_drove_worker_permission` + `guard-hook`）并结合 OS 沙盒与基线 Diff 校验（`422 role_scope_violation`）；`reviewer` 采用 `prompt-readonly` 机制审阅可插拔 `PatchProvider`（含 `worker patch-init/patch-export` 多仓与截断标记）产出的候选补丁并实施本地改动回退校验。
  - **指针优先 `#ref` 与 `#contract` 共享契约板（`protocol.rs`、`store.rs`）**：当上游依赖 `dep.result.data > 512 B` 时自动折叠为 `@task:<key>#data` 轻量指针并附带 JSON 结构摘要（支持 `h2 drove worker read --path <jsonPath>` 按需切片读取）；同时维护 Run 级严格递增的 `ContractPost` 共享接口契约板（`#contract:<seq>`）。
  - **一次性临时 Git Worktree 验证门禁（Disposable Verify Gates）**：单任务 `spec.verify`、并行候选合并前的重放验证及 Run 级 `verify` 均在全新的临时 Git 工作树中独立执行并在结束后销毁临时产物；若验证期间修改了受控源文件或 `HEAD`，立即返回 `workspace_changed` 阻止放行（通过后记录 `run.finalization.verifiedTreeSha`）。
  - **全员隔离 Worktree、候选绑定显式合入与风险分级批审（`worktree/*`、`integrate.rs`、`delivery.rs`）**：所有 `writable`、`scoped_write` 与 `exec` 任务均在独立 Git Worktree（或新版 AOSP `./bin/harness candidate` 多仓工作树，使用清单摘要 `delivery.harnessHash`）中运行，同批并行任务共享不可变基线（`herdr2.workspaceBase`），失败时保存 `refs/herdr2/recovery/<attempt_id>` 快照并支持 `herdr2.workerCache` 独立构建缓存；任务验收通过后进入 `awaiting_approval`，`merge`、`merged --commit`、`reject` 与 `rollback` 均强制绑定已审阅的 `--candidate`（回滚已合入任务时清除旧 Run 验收记录、级联标记失效下游并保留独立任务成果），同时支持受 `goal.batchApproval`（`off` | `low` | `medium`）与 `goal.individualPaths` 约束的 1–8 项显式批量审批与断点续办（`h2 drove candidates` / `h2 drove approve [--resume]`）。
  - **三模对抗审查（`static | breaker | hybrid`）与三级熔断器（`ReviewCircuit`）**：
    - `static`：只读 `reviewer` 对不可变候选补丁（首轮完整 Diff，后续轮次增量 Delta Diff）进行静态代码审查；
    - `breaker`：在一次性隔离 Git Worktree 中派生 `ScopedWrite` 破坏者（Breaker）在限定 `testPaths` 内编写边界证伪测试，并由守护进程独立复现 `verifyCmd` 失败以坐实缺陷；
    - `hybrid`：先执行 `breaker` 证伪测试，通过后再执行 `static` 静态审查；
    - 全流程受三级审查熔断器（`ReviewCircuit`）管控，超出预算自动进入 `awaiting_user_decision` 等待人工裁决（支持 `h2 drove retry --user-override` 审计放行）。
  - **基于事实校验的实时运行简报（Grounded `RunBriefing`）**：事件驱动去抖触发 Core AI（`run_briefing`）提炼全局战况，并通过 `sanitize_and_verify_run_briefing` 与 `Store` 中的真实任务 Key / Worker ID 做确定性交叉核验，杜绝幻觉引用，同步呈现在 `Drove Web` 顶部 `OverviewBar` 与 `h2 drove show` 输出中。
- **多机 SSH 联邦（`http.rs`、`remote.rs`、`mod.rs`）**：
  - 本地 `h2`（`:7799`）自动聚合已连接 SSH 远程主机上的 `<machine>/<run_id>`，通过 `drove.http_proxy` 转发 `<machine>/*` 与 `?on=<machine>` 接口请求，通过分帧 `drove.subscribe` 中继实时 SSE 事件，并处理 `$/drove_open_web` 通知，让你在 SSH 会话里执行 `h2 drove web` 也能直接唤起本机浏览器。
