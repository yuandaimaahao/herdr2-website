---
title: "Herdr2 架构与实现原理深度解析"
description: "深入解析双平面混合运行时、二进制多路复用协议、无头 ACP 引擎与跨机联邦工程实现。"
---
本文从设计决策、Core 双平面状态机、CoreMux 多节点平级直连与原生 Channel-FS、ACP 无头引擎、Pair 1v1 隔离候选与独立审查协同、Core AI 与独立 IM 守护网关、Ghostty/PTY 桌面工作区渲染及 Linux → Windows 交叉编译链路，完整解析 **Herdr2**（顶层共享协议库 `crates/herdr-proto` + `herdr-core/crates/herdr2` + `herdr-app` + `herdr-vscode`，`v2.0.44`）的内部工程原理。

---

## 1. 总体分层架构：双平面隔离 + CoreMux 多节点平级直连

在 Herdr2 架构演进过程中，纯无头版本曾将桌面端全部改成固定对话面板、移除了交互式终端，导致无法在工作区直接打开 Shell 或使用原生 CLI。最终定型的 **Herdr2 混合双平面架构（Hybrid Dual-Plane Architecture）** 在同一个守护进程（**150 个 OpenRPC 方法**）与原生桌面端（**111 条窗口命令、29 个内置 JS Mods、3 个 Frame 屏幕**）下，清晰划分两条正交职责边界，并通过顶层 **`crates/herdr-proto::mux::CoreMux`** 实现本机、WSL2 与远程 SSH 执行核的对等平级直连：

1. **人类工作区通道（PTY/ConPTY + `libghostty-vt`）**：面向需要人机实时交互的终端、Shell 与交互式编码 CLI（地址 `t1`, `t2`, ...），运行于持久化 `holder` 子进程中，桌面端通过 `ghostty-sys` 做硬件加速文本网格渲染与全功能键鼠编码。
2. **后台无头智能体通道（Headless ACP over stdio NDJSON）**：面向无头结构化对话、`/pair` 1v1 副手、定时任务与 Drove 车队派生的自主协作智能体（地址 `a1`, `a2`, ...），不分配 PTY/ConPTY、不注入任何 `TERM*` 变量，通过强类型 JSON-RPC 2.0 驱动并暴露内置 MCP 闭环。

![Herdr2 总体分层架构：双平面混合运行时](/images/docs/herdr2-architecture.svg)

---

## 2. Core 双平面运行时（`herdr-core/crates/herdr2`）

### 2.1 统一寻址键与分离注册表（`runtime.rs`, `runtime/pty.rs`）

为了在不互相污染的前提下允许同一状态机、等待队列、事件订阅、父子通知、快照与跨机联邦统一运作，Core 内部建立了明确的类型隔离：

- **`TargetKey::{Agent(u32), Terminal(u32)}`（`runtime.rs`）**：解析地址 `a*` 与 `t*`，作为 `waiting`、`notes`、通知队列、Pair 绑定与 `die_with_parent` 映射的统一索引键。
- **双注册表持久化**：
  - `State.reg`（`agents.json`）+ `transcripts/<addr>.jsonl`：存储所有无头 ACP Agent 记录与结构化会话历史；
  - `State.pty_reg`（`terminals.json`）+ `holder` 进程链接（`Link`）：存储工作区交互式终端、`screens`（`ghostty_vt::Terminal` 服务端镜像）及窗口状态。
- **API 层面严格分离、原生会话元数据直出与 Channel-FS（共 150 个 OpenRPC 方法）**：
  - `api/pty.rs` 服务 `terminal.*`，`api/run.rs` 与 `api.rs` 服务 `agent.*`，`api/fs.rs` 与 `fs_watch.rs` 服务原生零路径转换 `fs.{stat,list,read_bytes,write_bytes,watch_next}`，并扩展 `checkpoint.*`、`session.*`、`cron.*`、`pair.*`、`adapter.*`、`skill.*`、`ai.*`、`im.*`、`drove.*`、`machine.*`、`events.*`、`doc.*` 等领域接口；
  - `agent.list`、`terminal.list` 与 `events.subscribe` 在每个执行核本地直接附带已解析的 `agent_type`、`model`、`effort` 只读元数据（`meta_enrich.rs`），无需客户端二次反查；
  - `kept/idle.rs` 实现**内存感知渐进式 LRU 空闲会话休眠**：宿主机可用物理内存高于安全水位时跳过回收以保留热上下文，内存承压时优先按 LRU 休眠未挂载空闲会话；
  - 两类注册表均禁止在同一会话内抢占对方正在存活（`is_live()`）的 `--name` 别名，保证 `h2 get <name>`、`h2 read <name>` 无歧义；
  - `agent.{rm,read,send,interrupt,put}` 在遇到统一 CLI 地址时通过 `resolve_any` 判断 `TargetKey` 并准确路由到 `agent` 或 `pty` 分支，而 `terminal.list` 与 `agent.list` 始终严格隔离、互不泄漏。

### 2.2 二进制多路复用协议与流控（`wire.rs`, `viewers.rs`）

客户端与 Core 之间通过 Unix Domain Socket（`$XDG_RUNTIME_DIR/herdr2/<session>.sock`）、Windows Named Pipe 或 SSH stdio 连接，握手阶段走明文 NDJSON；当请求 `"hello"` 携带 `framed: true` 且回复确认后（`server.rs`），连接切换至 **9 字节小端二进制帧协议**（`wire::HEADER = 9`，`MAX_PAYLOAD = 16 MiB`）：

```text
 0       1       2       3   4   5       6       7       8   9 ... 9+len
+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+-------+
|      channel (u32 LE)     | k |       len (u32 LE)        | payload   |
+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+-------+
                              ^
                              kind: 0=DATA, 1=CREDIT, 2=CLOSE, 3=RESIZE,
                                    4=FOCUS, 5=FACTS, 6=AUTOMATIC_INPUT
```

- **Channel `0`（JSON-RPC 2.0 控制信道）**：承载请求/响应，积压上限 `MAX_CONTROL = 64 MiB`。
- **Channel `N > 0`（事件流与终端实时屏幕视图）**：
  - `events.subscribe` 分配专用通道广播 `agents` / `terminals` 状态快照与增量事件、ACP `transcript` 条目、`doc` 更新通知；通过 256 KiB 滑动信用窗口（`CREDIT`）与 `MAX_PENDING = 4 MiB` `missed` 重同步机制保护内存；
  - `terminal.attach`（含桌面端窗格和 CLI `h2 attach`）使用独立通道双向传输 VT 输出快照/字节流、窗口大小变化（`RESIZE`）、焦点同步（`FOCUS`）、主题字体指标（`FACTS`）与自动终端响应抑制（`AUTOMATIC_INPUT`），多客户端同时查看时通过 `foreground.rs` 与 `viewers.rs` 仲裁前台尺寸，避免后台小窗窃取窗口分辨率。

### 2.3 工作区 PTY 与环境准备（`api/pty.rs`, `holder.rs`, `runtime/pty.rs`）

每次桌面端创建 Space/Tab/Split 时：
1. `terminal_env` 注入 `H2_TERMINAL_ID=t*`、`H2_TERMINAL_SOCKET=<socket>`、隔离作用域令牌（`sweep::VAR`）和初始工作目录 `PWD`。
2. `pty_child_env` 移除 `IDENTITY_VARS`（`H2_AGENT_ID`, `H2_AGENT_SOCKET`, `H2_TERMINAL_ID`, `H2_TERMINAL_SOCKET`）后重新注入终端身份，并设置 `TERM=xterm-256color`、`COLORTERM=truecolor`、`TERM_PROGRAM=ghostty`。
3. 请求通过框架帧（`holder_proto::SPAWN`）发给常驻 `holder` 子进程拉起 PTY/ConPTY（Windows 借助 `programs/h2/conpty/{conpty.dll, x64/OpenConsole.exe}`）；所有原始终端输出回流至服务端 `ghostty_vt::Terminal`（解析光标、标题、状态与快照）并转发给所有订阅前端。

### 2.4 无头 ACP 引擎、16 预设托管适配器与热备池（`acp/*`, `warm_pool.rs`, `adapter.rs`）

当调用 `h2 run`、`h2 mcp` 内的 `h2_run`、Pair 副手或 Drove Worker 时，走完全独立的 ACP 路径：

1. **16 种内置预设与托管适配器注册表**：`BUILTIN_PRESETS` 内置 `claude`、`codex`、`agy`（别名 `antigravity`）、`cursor`（别名 `cursor-agent`，自动注入 `GLOBAL_AGENT_FORCE_GLOBAL_AGENT=false` 规避代理劫持）、`grok`、`opencode`、`copilot`、`kimi`、`qwen`、`pi`、`hermes`、`dsh`、`glm`、`zcode`、`trae`、`qodercn`（别名 `qoder-cn`，`qoderclicn --acp`）共 16 套预设；`h2 adapter` 支持从官方 ACP Registry 自动下载安装与升级托管适配器至 `~/.local/share/herdr2/adapters/`。
2. **热备待命池（`warm_pool.rs`）**：针对握手或运行时冷启动较慢的适配器（如 `agy`），守护进程在后台维护预完成协议握手的待命子进程池，新建 ACP 会话或绑定 Pair 副手时直接命中接管，显著降低首轮响应延迟。
3. **零终端进程环境（`api/run.rs`）**：`child_env` 清理掉任何继承自宿主 Shell 的 `TERMINAL_VARS`（`TERM`、`COLORTERM`、`TERM_PROGRAM`、`TERM_PROGRAM_VERSION`）与 `H2_TERMINAL_*`，仅保留业务所需 `H2_AGENT_ID`、`H2_AGENT_SOCKET`、`H2_SESSION`。
4. **协议握手屏蔽与配置能力协商（`acp/proto.rs`）**：发送 `InitializeParams::herdr2()`，显式声明 `ClientCapabilities::headless()`（`fs: { readTextFile: false, writeTextFile: false }`、`terminal: false`），并声明 `session.configOptions.boolean: {}` 支持模型、思考强度（`reasoning_effort` / `thought_level`）、`fast-mode` 与会话模式的实时协商（优先 `session/set_config_option`，不支持时回退 `session/set_model`）。
5. **三协程传输（`acp/transport.rs`）**：异步 piped stdin/stdout/stderr，单步握手超时 `HANDSHAKE_TIMEOUT = 30s`，保留最近 `64` 行 `stderr`（单行最多 `512` 字节）以便握手失败时给出精准诊断，并绑定平台 `AgentGuard` 防止孤儿进程。
6. **双 Profile 内置 MCP 自动注入（`acp/mod.rs`, `mcp.rs`）**：默认注入包含 **11 个标准工具**的 `herdr2` MCP（`h2_run`、`h2_send`、`h2_wait`、`h2_read`、`h2_handoff`、`h2_ls`、`h2_approve`、`h2_deny`、`h2_answer`、`h2_cron`、`h2_pair`）；Drove Worker 会话则按 `mcp_profile = "drove-worker"` 注入极简 **3 工具** MCP（`drove_finish`、`drove_ask`、`drove_context`）。

### 2.5 串行 Inbox、`--steer`、11 类强类型 Transcript 与权限/提问仲裁

- **串行 Inbox 状态机（`acp/mod.rs`）**：每个 ACP 会话由单 Actor 消费提示词队列（`QueuedPrompt`）。同一会话同时仅执行一个 `session/prompt`，消除并发乱序；发生 `--steer` 时将新提示词插队到队首，发送 `SessionCommand::Steer` -> ACP `session/cancel` 在干净边界终止当前回合，随即弹出队首继续执行。
- **11 类强类型 JSONL Transcript（`transcript.rs`）**：定义 `Entry::{User, Thought, Assistant, ToolCall, Plan, Permission, Error, Stderr, Checkpoint, Rewind, Handoff}`（受内存上限 `MAX_ENTRIES = 2000` / `MAX_BYTES = 2 MiB` 与磁盘 JSONL 持久化保护），同步向 `events.subscribe` 实时推送。
- **权限与交互提问仲裁（`permissions.rs`, `acp/mod.rs`）**：
  - `PermissionMode` 支持 `ApproveAll`、`ApproveReads`（默认放行只读工具，写/执行挂起为 `blocked` 暴露 `PendingPermission` 供 `approve` / `deny`）、`DenyAll` 与 `Ask`；
  - 原生支持 ACP `elicitation.form` 交互式提问挂起（`PendingQuestion`），前端 Peek 渲染蓝框交互卡片（`Asking "..."`），CLI / MCP 可通过 `h2 answer` / `h2_answer` 结构化或纯文本作答。

### 2.6 Pair Mode 隔离候选协同、独立审查与混合父子编排链路（`pair/*`, `worktree/*`, `mcp.rs`, `notes.rs`）

- **Pair Mode 主从 1v1 引擎（`pair/*` / `worktree/*` / `h2 pair` / `h2_pair`）**：
  - 允许主会话（`claude`、`codex`、`antigravity`、`cursor`、`qodercn`、`zcode`、`dsh-tui` 等 PTY 终端 `t*` 或无头 ACP `a*`）绑定一个专属**无头 ACP 副手 `a*`（默认）**或**后台 PTY CLI 副手 `t*`（`--kind cli` / `--cli`）**，并可按需启用**独立只读审查员（`--reviewer`，支持默认 `prompt` 检查或 Linux `bwrap` 只读挂载 `restricted` ACP 模式）**。
  - 副手始终在独立 Git Worktree（或 AOSP Harness 多仓工作树，直接从固定候选 Commit / 清单摘要生成审查差异，无需本地 `.patch` 中转）中编码，按 `herdr2.workspaceBase`（`auto` | `snapshot` | `head`）继承基线并跨任务原地刷新复用温热会话；Core 在一次性临时 Git 检出中独立实跑 `--verify`（默认带 1 轮 `--auto-fix` 重试与零测试过滤守卫）。
  - 支持 `--strict-files` 仅回退本轮越界修改而保留前序成果、2 轮返工/审查熔断、主会话保留副手与审查员存活的接管重验（`takeover` / `verify`）、显式候选合入（`merge --candidate` / `merged --commit` / `reject`）、冲突预检回滚预览（`rollback --dry-run` + `--expected-tree`）、`--compact` 精简输出与分段读取（`result --section`），以及分工建议（`plan`）、沙盒只读调查（`explore`）、增量已读复核（`inspect`）与按任务计量（`stats`）。
- **混合父子树与通知投递（`notes.rs`）**：
  - `h2 mcp` 与 `h2` CLI 通过 `client::agent_id().or_else(client::terminal_id)` 自动识别调用方是 `a*` 还是 `t*`；
  - `a*` -> `a*`：子状态变更通知直接排队入父 Agent 收件箱（带 `<h2 from="...">` 信封）；
  - `t*` -> `a*`：人类工作区终端派生的无头子 Agent 阻塞或退出时，遵守 `notes_quiet` 与 `draft_wait` 草稿避让安全回写父终端或唤醒 `h2 wait --children`；关闭 `t*` 时自动清理未声明 `--outlive-parent` 的下属子 Agent。

### 2.7 全局 Core AI、Cron 调度、CoreMux 与独立 IM 守护网关（`ai.rs`, `cron.rs`, `crates/herdr-proto/src/mux`, `im/*`）

- **Core AI 控制面（`ai.rs`）**：统一承载低延迟提示词润色（`polish_prompt`）、上下文下一步预测与草稿补全（`predict_prompt`）、非协议 CLI 终端 AI 优先状态仲裁、Git Commit 生成、接力推荐/蒸馏、快照故障二分定位（`checkpoint.bisect`）与 Drove 控制面决策；密钥以 `0600` 独立存放于 `ai.key` 并支持外发前凭据脱敏与前缀 KV 缓存自适应探测。
- **双平面跨机聚合任务调度器（`cron.rs`）**：支持跨已连接主机聚合任务与历史（`--on` / `--device`、`--here`）、手动任务、中英文自然语言时间计划（及 Core AI 优化）与 5 段式 Cron，以唯一 `#1`（或 `<machine>/#1`）短编号调度无头 ACP 或 CLI 会话，支持执行后自动推送 IM 通知（`--notify-im`），归档 Markdown 输出并提供运行历史回收站与空闲派生会话自动清理。
- **共享 `CoreMux` 与独立常驻 IM 网关守护进程（`crates/herdr-proto/src/{endpoints.rs,mux/*}`, `im/{daemon.rs,uplink.rs,bridge/*}`）**：
  - 共享用户级 `endpoints.json` 注册表（自动从旧 `machines.json` 迁移），由 `CoreMux` 同时对等直连 `local`、`wsl`（`wsl.exe -d <distro> -- h2 connect`）与 `ssh`（`ssh -T <target> h2 connect`）执行核，透明剥离/冠回 `<endpoint>/` 前缀并聚合 `events.subscribe`；
  - `h2 im daemon` 作为独立常驻进程监听 `im-daemon.sock`（配备 20s 周期监督、连接唤醒与 Mux 重试），将飞书/IM WebSocket 长连接与单侧 `h2` 执行核重启彻底解耦，配合 `im.inflight.json` 持久化在途流式卡片、`$/im_uplink` 反向 RPC 通道、PTY 实时进度桥接与终端交互提问解析（`pty_transcript::question`），并在每条飞书回复顶部输出含实时工作路径的固定 5 字段标头。

---

## 3. 原生桌面端（`herdr2` App / `herdr-app`）实现原理

### 3.1 `ghostty-sys` + GPUI 硬件加速工作区与 29 Mods 热重载架构

`herdr-app` 在保持全套隔离的同时，基于 GPUI 与 `gpui-kit` 构建了包含 **111 条窗口命令**、**29 个内置 JS Mods** 与 **3 个 Frame 屏幕**（`palette`、`settings`、`welcome`）的可热重载桌面工作台：

- **`crates/ghostty-sys`、`src/vt.rs` 与终端/对话并排双视图**：静态链接 `libghostty-vt` 并通过 `bindgen` 生成 FFI 绑定。前端每个 `TerminalView` 维护一个与 Core 同步的本地 `libghostty-vt` 状态机（接收 Channel N 增量屏幕字节与尺寸反馈），由 GPUI 执行合字、颜色对比度自适应（`minimum_contrast`）、平滑滚动与键鼠编码，并支持在同一窗格内**左侧实时终端、右侧结构化对话并排显示**（`terminal.view --view split`）。
- **交互入口统一与全权限启动（`defaults/mods/new-menu/main.js`、`defaults/programs.json`、`src/window.rs`）**：`+` 菜单保留 **`Terminal`** 以及预配置本地 CLI 工具的自动路径探测，各内置编码 Agent（`claude`、`codex`、`agy`、`cursor`、`grok`、`opencode`、`copilot`、`kimi`、`qwen`、`pi`、`hermes`、`dsh`、`glm`、`zcode`、`trae`、`qodercn` 等）均自带全权限参数，通过 `Core::run`（`terminal.run`）在真实 PTY 中运行；Windows 下自动附带 `-ExecutionPolicy Bypass` 确保 `.ps1` 垫片顺畅执行，优化 Git Bash 前台进程识别，并在工作区切换时保留未休眠 PTY Agent 视图与实时状态（`window/term_retention.rs`）。
- **双通道 `Agents` 侧栏、AI 优先状态仲裁与 Peek 视图**：
  1. **事件流双收**：`EventLines` 同时消费 `events.subscribe` 里的 `"terminals"` 与 `"agents"` 快照及增量事件，并对跨机 `parent` 地址统一标准化。
  2. **AI 优先 `blocked` vs `done` 状态机与 `BlockedHold`**：保留 `OSC 7501` 最高优先级；对于未发送 `7501` 的交互式 CLI Agent，结合 `TerminalView::inferred_agent_state` 与 Core AI 屏幕尾部语义分类，优先精准识别待人工确认（`blocked`）与本轮完工（`done`），通过 `BlockedHold` 抑制重绘抖动导致的红标闪烁；用户手动锁定状态后，在下一次实质输入交互时自动解锁恢复 `Auto detect`。
  3. **无头 ACP 集成与结构化对话视图**：`window.rs` 依据 `is_acp_addr` 精确路由无头 `a*` 地址。点击 `terminal.peek` 开启无外框大尺寸对话浮层，执行 `terminal.keep` 可将其作为 `Content::Mod { mod: "peek", props: { acp: true, tab: true, terminal } }` 持久化挂载进 Space 的 Tab/Split 树。前端由 `herdr-app/defaults/mods/peek/{acp_model.js,predict_banner.js,main.js}` 驱动，呈现结构化消息、全层级嵌套 Markdown 代码块一键 Copy 按钮、工具卡片、交互式 Mermaid 图表（`Ctrl+Shift+M`）、红框权限审批卡、蓝框提问卡片、三候选同屏预测横幅与跨行折行幽灵补全（`Ctrl+Alt+G` / `Tab`）及底部模型/思考强度/Fast/权限实时切换条。
  4. **原生 CLI 原地润色与零泄漏预测弹窗**：在 PTY 终端上层直接实现草稿读取与原地替换（`prompt.polish` / `prompt.polish_undo`），以及拦截键盘焦点的 `Prompt Predictions` 浮层（`Tab`/`Enter` 写入 CLI 输入框而不自动发送，零按键泄漏至底层 PTY）。
  5. **右侧 5+1 工作区研发面板、全通道 Remote-FS 与 `herdr2-vscode` 协同联动**：内置 `files`（通过 `remote_files.rs` 调用目标执行核原生 `fs.*` 管道读写与 `fs.watch_next` 实时目录监听，支持语法高亮编辑、行内批注卡、Markdown 双向同步分屏、交互式 Mermaid 及一键跳转 VS Code / Cursor / Windsurf / Trae `space.open_vscode` / `files.open_vscode`）、`changes`（实时 Diff、AI Commit 与分页完整 Git Log）、`checkpoints`、`sessions`（跨全部已安装 CLI 聚合历史会话并一键恢复）、`cron`（多机聚合与工作区分组的 `任务 / Tasks` 面板）与 `side-chat`（旁路讨论），自动隐藏 Pair 副手专用工作区并在工作区最后一个活跃 Agent 关闭时自动收起空工作区（`space_close.rs`）。
- **CoreMux 多线连接、跨架构并行升级与布局共享（`src/hc.rs`, `src/hc_mux.rs`, `src/control.rs`）**：桌面端底层委托给 `CoreMux` 平级直连本机、WSL2 与远程 SSH 执行核，将 Space/Tab/Pane 树持久化至 Core 文档键 `"herdr2-app"`，通过 `$HERDR2_APP_HOME/herdr2-app.sock` 响应 `herdr2 ls/status/do/shot` 控制请求，并按各端点握手上报的 `(os, arch)` 执行跨架构一键并行升级（含 Windows Inno Setup 安装包构建、`AI Update` 与自动 `h2 skill sync`）。

---

## 4. Linux → Windows 交叉编译关键技术突破

Herdr2 支持直接在 Linux / WSL2 宿主机完成同时包含 Rust、Direct3D 11、QuickJS、Zig 与 `libghostty-vt`（C/C++/Zig 混合编译）的 Windows `x86_64-pc-windows-msvc` 原生发布包交叉编译：

1. **Zig `translate-c` 显式透传 MSVC `--libc` 套件**：
   - 使用 `cargo-xwin` 挂载 `~/.cache/cargo-xwin/xwin/` 下的 MSVC CRT（`crt/include`、`crt/lib/x86_64`）与 Windows SDK UCRT/UM（`sdk/include/ucrt`、`sdk/lib/{ucrt,um}/x86_64`）。
   - 修复上游 `vendor/ghostty/pkg/wuffs/build.zig` 中 `translate_c.init` 未将 `b.libc_file` 传递给子步骤 `translate-c` 的问题，统一透传 `.libc_file = if (b.libc_file) |p| .{ .direct = .{ .cwd_relative = p } } else .detect_darwin,`，使 `simdutf`、`highway`、`wuffs_c` 与 `ghostty-vt` 在 `-Dcpu=baseline` 下一次编译链接通过。
2. **GPUI Direct3D 11 运行时 HLSL 编译（`vendor/gpui-pre-windows`）**：
   - Release 构建跳过 Windows 原生 `fxc.exe`，在 `build.rs` 自动注入 `gpui_runtime_d3dcompile` 条件编译标志；启动阶段直接从内存调用 Windows 系统组件 `D3DCompile`（`d3dcompiler_47.dll`，`D3DCOMPILE_OPTIMIZATION_LEVEL3`）现场编译内置 HLSL 着色器。
3. **ConPTY 运行时随附与进程守卫**：
   - 将兼容版本 `conpty.dll` 与 `x64/OpenConsole.exe` 随附于 `Programs/h2/conpty/`，保证 Windows 10/11 下无论系统 ConPTY 版本如何都能稳定拉起 `powershell.exe` 等交互终端，并向子进程注入 `H2_TERMINAL_ID`。

---

## 5. 双版本彻底隔离边界表

| 隔离边界 | 原版 Herdr | Herdr2 |
|---|---|---|
| Core 二进制与命令名 | `herdr-core` / `hc` | `herdr2` / `h2`（Windows 含 `h2.exe` & `herdr2-core.exe`） |
| Desktop 二进制与窗口标题 | `herdr-app` / `"Herdr"` | `herdr2`（含 `herdr2-app.exe`） / `"Herdr2"` |
| Core 版本协商前缀 | `"hc "` | `"h2 "` |
| Core 环境变量前缀 | `HC_*`（`HC_SESSION`, `HC_AGENT_ID`, `HC_TERMINAL_ID`, `HC_SOCKET`） | `H2_*`（`H2_SESSION`, `H2_AGENT_ID`, `H2_TERMINAL_ID`, `H2_SOCKET`） |
| App 环境变量前缀 | `HERDR_APP_HOME`, `HERDR_TEST_WINDOW`, `HERDR_TELEMETRY` | `HERDR2_APP_HOME`, `HERDR2_TEST_WINDOW`, `HERDR2_APP_ID`, `HERDR2_TELEMETRY` |
| 控制本地套接字 | `~/.config/herdr-app/herdr-app.sock` | `~/.config/herdr2-app/herdr2-app.sock` |
| Core 布局同步文档键 | `"herdr-app"` | `"herdr2-app"` |
| Core 运行时状态目录 | `~/.local/state/herdr-core/` / `%LOCALAPPDATA%\herdr-core\` | `~/.local/state/herdr2/` / `%LOCALAPPDATA%\herdr2\` |
