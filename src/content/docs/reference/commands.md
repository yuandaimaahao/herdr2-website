---
title: "h2 CLI 命令完整参考"
description: "Herdr2（h2 v2.0.44）命令行工具的完整中文参考手册，涵盖智能体与终端管理、Pair 1v1 隔离候选结对与独立审查、多机聚合 Cron 定时任务、独立飞书 IM 守护网关、托管 ACP 适配器、历史会话恢复、上下文交接、检查点回滚、Drove 多智能体 DAG 编排与候选批审、多端点联邦及 Core AI 助手的全部命令与选项。"
---

`h2` 是 **Herdr2** 混合运行时（工作区 PTY 终端 + 后台无头 ACP 多智能体）的命令行入口，可直接在本地终端、脚本或跨机 SSH 联邦中编排智能体与工作区。

[返回仓库首页](https://github.com/yuandaimaahao/herdr2) · [OpenRPC 协议定义](https://github.com/yuandaimaahao/herdr2/tree/main/herdr-core/schema)

### 基本约定与全局说明

- **目标地址 `<a|t>`**：支持无头 ACP 智能体地址（如 `a1`）、交互式 PTY 终端地址（如 `t1`）、远端机器地址（如 `machine/a7`）或当前存活节点中的唯一 `--name` 名称。
- **内置 16 种 `--agent` 预设**：`agy`、`claude`、`codex`、`cursor`、`grok`、`dsh`、`opencode`、`copilot`、`kimi`、`qwen`、`pi`、`hermes`、`glm`、`zcode`、`trae`、`qodercn`。
- **通用全局选项**：
  - `--json`：即使在交互式终端中也强制输出 JSON（管道重定向时除 `read`、`file read`、`exec` 外默认输出 JSON）。
  - `-V` / `--version`：查看 `h2` 版本号。
  - `--licenses`：查看第三方开源许可证信息。
  - `-h` / `--help`：查看任意命令或子命令的实时帮助（`h2 <command> --help`）。
- **配置文件**：`~/.config/herdr2/config.toml`（Windows：`%APPDATA%\herdr2\config.toml`；可配置 `default_permissions`、`inject_mcp`、`[agents]` 等）。
- **面向 AI Agent 的操作手册**：执行 `h2 --skill` 获取内置精简说明。

---

## 命令分类速查表

### 智能体与终端生命周期

| 命令 | 用途说明 | 关键选项 / 参数 |
|---|---|---|
| [`h2`](#h2) | 不带子命令时列出当前存活的智能体与终端 | `--json`, `-V`, `--skill` |
| [`h2 run`](#h2-run) | 启动无头 ACP 子智能体（预设、自定义命令或模板） | `--agent`, `--prompt`, `--bg`, `--name`, `--cwd`, `--model`, `--effort`, `--permissions`, `--on`, `--keep` |
| [`h2 ls`](#h2-ls) | 列出当前存活的终端与 ACP 智能体 | `--all`（含已结束）, `--label <K=V>`, `--here-only`, `--json` |
| [`h2 get`](#h2-get) | 查看单个智能体或终端的完整状态记录 | `<a\|t>`, `--compact`, `--json` |
| [`h2 read`](#h2-read) | 输出 ACP 结构化会话记录或 PTY 屏幕/滚动历史 | `--last`, `--lines <N>`, `--wait`, `--from-turn`, `--to-turn` |
| [`h2 attach`](#h2-attach) | 在当前 Shell 中实时接管/观察交互式 PTY 终端（`Ctrl-\` 后按 `d` 脱离） | `<t>`, `--observe`, `--history <N>` |
| [`h2 keys`](#h2-keys) | 向存活的 PTY 终端发送命名按键序列 | `<t> <KEYS>...`（如 `enter`, `esc`, `ctrl+c`） |
| [`h2 kill`](#h2-kill) | 终止 ACP 智能体或 PTY 终端进程 | `<a\|t>` |
| [`h2 rm`](#h2-rm) | 删除已结束的智能体或终端记录 | `<a\|t>` |
| [`h2 label`](#h2-label) | 为智能体或终端设置或清除键值标签（`key=` 表示清除） | `<a\|t> <K=V>...` |
| [`h2 keep`](#h2-keep) | 开启/关闭崩溃或重启后的自动恢复（ACP `session/load` 或终端保活） | `<a\|t>`, `--off` |

### 通信、控制、结对协同与定时调度

| 命令 | 用途说明 | 关键选项 / 参数 |
|---|---|---|
| [`h2 send`](#h2-send) | 向 ACP 收件箱排队发送提示词/多模态附件，或向 PTY 粘贴输入 | `--steer`（抢占打断）, `--image`, `--resource`, `--resource-link`, `--if`, `--wait` |
| [`h2 inbox`](#h2-inbox) | 查看、编辑、删除或立即发送 ACP 串行收件箱中的排队提示词 | `ls`, `edit`, `rm`, `send`, `resume`, `clear-paused` |
| [`h2 approve`](#h2-approve) | 批准处于 `blocked` 状态的 ACP 权限请求 | `<a>`, `--option <ID>` |
| [`h2 deny`](#h2-deny) | 拒绝处于 `blocked` 状态的 ACP 权限请求 | `<a>`, `--option <ID>` |
| [`h2 answer`](#h2-answer) | 回答或取消处于 `blocked` 状态的 ACP 交互式提问卡片 | `<a>`, `--answer <TEXT>`, `--content <JSON>`, `--cancel` |
| [`h2 config`](#h2-config) | 运行中动态修改 ACP 会话配置（模型、思考强度、快速模式、会话模式） | `<a> --id <K> (--value <V> \| --bool <B>)` |
| [`h2 interrupt`](#h2-interrupt) | 发送 ACP `session/cancel` 或 PTY 中断控制干净终止当前轮 | `<a\|t>`, `--timeout <S>` |
| [`h2 wait`](#h2-wait) | 等待目标退出 `working` 状态、出现特定输出或等待子代变化 | `<a\|t>`, `--children any\|all`, `--output <TEXT>`, `--timeout`, `--no-timeout` |
| [`h2 put`](#h2-put) | 将本地文件暂存到目标智能体/终端所在机器并打印远端路径 | `<a\|t> <FILE>` |
| [`h2 handoff`](#h2-handoff) | 跨 ACP/PTY 智能体执行上下文接力、分支分叉、旁路讨论或合入回传 | `--kind`, `--preset`, `--pty`, `--into`, `--worktree`, `--merge-worktree`, `--prompt` |
| [`h2 checkpoint`](#h2-checkpoint) | 隐藏 Git ref 检查点快照、纯轮次 Diff、双向回滚与回归二分定位 | `ls`, `snap`, `diff`, `rollback`, `bisect` |
| [`h2 pair`](#h2-pair) | 1v1 主从双 Agent 结对协同（隔离 Worktree 候选提交、可选独立审查员、分工/调查、主会话接管与显式合入） | [`bind`](#h2-pair-bind), [`unbind`](#h2-pair-unbind), [`status`](#h2-pair-status), [`plan`](#h2-pair-plan), [`stats`](#h2-pair-stats), [`result`](#h2-pair-result), [`ls`](#h2-pair-ls), [`explore`](#h2-pair-explore), [`dispatch`](#h2-pair-dispatch), [`steer`](#h2-pair-steer), [`inspect`](#h2-pair-inspect), [`diff`](#h2-pair-diff), [`takeover`](#h2-pair-takeover), [`verify`](#h2-pair-verify), [`merge`](#h2-pair-merge), [`merged`](#h2-pair-merged), [`reject`](#h2-pair-reject), [`rollback`](#h2-pair-rollback), [`reset`](#h2-pair-reset), [`patch`](#h2-pair-patch), [`config`](#h2-pair-config), [`config-set`](#h2-pair-config-set) |
| [`h2 session`](#h2-session) | 浏览工作区历史 CLI 会话并生成全权限恢复命令与对话读取 | [`ls`](#h2-session-ls), [`read`](#h2-session-read) |
| [`h2 cron`](#h2-cron) | 创建并管理周期性、一次性或手动触发的 ACP / CLI 任务 | [`status`](#h2-cron-status), [`ls`](#h2-cron-ls), [`get`](#h2-cron-get), [`create`](#h2-cron-create), [`edit`](#h2-cron-edit), [`pause`](#h2-cron-pause), [`resume`](#h2-cron-resume), [`run`](#h2-cron-run), [`cancel`](#h2-cron-cancel), [`rm`](#h2-cron-rm), [`runs`](#h2-cron-runs), [`output`](#h2-cron-output), [`run-trash`](#h2-cron-run-trash), [`run-restore`](#h2-cron-run-restore), [`run-purge`](#h2-cron-run-purge), [`runs-empty-trash`](#h2-cron-runs-empty-trash), [`optimize-schedule`](#h2-cron-optimize-schedule), [`tick`](#h2-cron-tick) |

### 非智能体执行与文件操作

| 命令 | 用途说明 | 关键选项 / 参数 |
|---|---|---|
| [`h2 exec`](#h2-exec) | 在本机或远端直接执行普通命令，返回精确 stdout/stderr 与退出码 | `--on <MACHINE>`, `--cwd`, `--env`, `--timeout`, `-i/--stdin` |
| [`h2 file`](#h2-file) | 在本机或远端读取、从 stdin 原子写入或精准编辑文件 | `read`（`--offset`/`--limit`）, `write`, `edit`（`--old`/`--new`）, `--on` |

### Core AI 共享助手（`h2 ai`）

| 命令 | 用途说明 | 关键子命令 |
|---|---|---|
| [`h2 ai`](#h2-ai) | 管理与调用 Core 内置共享 AI 助手（状态、模型、润色、预测、摘要与简报） | [`status`](#h2-ai-status), [`settings-set`](#h2-ai-settings-set), [`models`](#h2-ai-models), [`test`](#h2-ai-test), [`probe-prompt-mode`](#h2-ai-probe-prompt-mode), [`handoff-recommend`](#h2-ai-handoff-recommend), [`briefing`](#h2-ai-briefing), [`summarize-agent`](#h2-ai-summarize-agent), [`commit-message`](#h2-ai-commit-message), [`polish-prompt`](#h2-ai-polish-prompt), [`predict-prompt`](#h2-ai-predict-prompt) |

### Drove 多智能体 DAG 编排（`h2 drove`）

| 命令分组 | 用途说明 | 子命令 |
|---|---|---|
| 运行、候选审批与调度 | 计划预检/创建、追加、编辑、速启、等待、恢复摘要、候选审查/合入/批审与收尾 | [`plan`](#h2-drove-plan), [`add`](#h2-drove-add), [`edit`](#h2-drove-edit), [`quick`](#h2-drove-quick), [`use`](#h2-drove-use), [`wait`](#h2-drove-wait), [`recap`](#h2-drove-recap), [`ack-notice`](#h2-drove-ack-notice), [`diff`](#h2-drove-diff), [`merge`](#h2-drove-merge), [`merged`](#h2-drove-merged), [`reject`](#h2-drove-reject), [`rollback`](#h2-drove-rollback), [`candidates`](#h2-drove-candidates), [`approve`](#h2-drove-approve), [`pause`](#h2-drove-pause), [`resume`](#h2-drove-resume), [`cancel`](#h2-drove-cancel), [`complete`](#h2-drove-complete) |
| 状态、收件箱与干预 | 查看 Run/Task/Message、处理 Worker 提问、下发指导、重试与原地改派路由 | [`status`](#h2-drove-status), [`web`](#h2-drove-web), [`runs`](#h2-drove-runs), [`show`](#h2-drove-show), [`inbox`](#h2-drove-inbox), [`ack`](#h2-drove-ack), [`reply`](#h2-drove-reply), [`send`](#h2-drove-send), [`inspect`](#h2-drove-inspect), [`retry`](#h2-drove-retry), [`route`](#h2-drove-route) |
| 角色、探测与配置 | 探测已装 ACP 智能体、配置角色与 AI/Magpie 网关、安装技能 | [`roles`](#h2-drove-roles), [`settings`](#h2-drove-settings), [`settings-set`](#h2-drove-settings-set), [`probe`](#h2-drove-probe), [`ai-test`](#h2-drove-ai-test), [`roles-ai-config`](#h2-drove-roles-ai-config), [`magpie-test`](#h2-drove-magpie-test), [`install`](#h2-drove-install) |
| Worker 协议（`h2 drove worker`） | 由 Drove 派生的 Worker ACP 会话内部调用的协议、多仓补丁采集与预检钩子命令 | [`context`](#h2-drove-worker-context), [`inbox`](#h2-drove-worker-inbox), [`ask`](#h2-drove-worker-ask), [`note`](#h2-drove-worker-note), [`read`](#h2-drove-worker-read), [`contract`](#h2-drove-worker-contract), [`check-path`](#h2-drove-worker-check-path), [`guard-hook`](#h2-drove-worker-guard-hook), [`patch-init`](#h2-drove-worker-patch-init), [`patch-export`](#h2-drove-worker-patch-export), [`done`](#h2-drove-worker-done) |

### 原生 IM 机器人、托管适配器、跨机联邦与守护进程工具

| 命令 | 用途说明 | 关键子命令 / 选项 |
|---|---|---|
| [`h2 im`](#h2-im) | 管理独立常驻原生 IM 机器人网关（飞书扫码建应用、长连接、主动推送与远程操控） | [`status`](#h2-im-status), [`add`](#h2-im-add), [`update`](#h2-im-update), [`rm`](#h2-im-rm), [`start`](#h2-im-start), [`stop`](#h2-im-stop), [`login`](#h2-im-login), [`login-status`](#h2-im-login-status), [`login-cancel`](#h2-im-login-cancel), [`allowlist`](#h2-im-allowlist), [`test`](#h2-im-test), [`send`](#h2-im-send), [`logs`](#h2-im-logs), [`daemon`](#h2-im-daemon), [`restart`](#h2-im-restart) |
| [`h2 adapter`](#h2-adapter) | 查看、从官方 ACP Registry 自动安装或升级托管 ACP 适配器 | [`status`](#h2-adapter-status), [`install`](#h2-adapter-install), [`update`](#h2-adapter-update), [`config`](#h2-adapter-config) |
| [`h2 machine`](#h2-machine) | 管理通过 SSH 或 `--via` 接入的远端机器 | [`add`](#h2-machine-add), [`ls`](#h2-machine-ls), [`login`](#h2-machine-login), [`update`](#h2-machine-update), [`rename`](#h2-machine-rename), [`rm`](#h2-machine-rm) |
| [`h2 skill`](#h2-skill) | 检测已安装的编码智能体并安装/同步 5 个内置 Herdr2 配套技能 | [`status`](#h2-skill-status), [`install`](#h2-skill-install), [`sync`](#h2-skill-sync), [`ai-install`](#h2-skill-ai-install) |
| [`h2 server`](#h2-server) | 启动、停止、查询或平滑重启后台 Core 守护进程 | [`start`](#h2-server-start), [`stop`](#h2-server-stop), [`status`](#h2-server-status), [`restart`](#h2-server-restart) |
| [`h2 templates`](#h2-templates) | 列出 `~/.config/herdr2/templates` 中可按名称运行的任务模板 | `--json` |
| [`h2 mcp`](#h2-mcp) | 启动内置 stdio MCP 服务器（支持 `default` 与 `drove-worker` 工具集） | `--profile`, `--json` |
| [`h2 events`](#h2-events) | 实时订阅有序生命周期与状态变更事件流（NDJSON） | `--agent`, `--terminal`, `--children-of`, `--label`, `--doc`, `--here-only` |
| [`h2 connect`](#h2-connect) | 通过 stdin/stdout 直接承载底层 JSON-RPC 协议（如 `ssh box herdr2 connect`） | `--session <SESSION>` |
| [`h2 update`](#h2-update) | 更新 `h2` 二进制、平滑重启守护进程并并行同步远端机器与技能 | `--version <X.Y.Z>`, `--from <FILE>`, `--force` |
| [`h2 schema`](#h2-schema) | 打印完整 OpenRPC 1.3.2 JSON Schema（供客户端与集成开发者使用） | `--json` |

---

## h2

Herdr2 混合 PTY 工作区与无头 ACP 多智能体运行时的主命令行入口；不带子命令直接运行 `h2` 将列出当前所有存活的智能体与终端。

```text
Usage: h2 <command> [options]
       h2
```

- **智能体与终端**：`run`、`ls`、`get`、`read`、`attach`、`keys`、`kill`、`rm`、`label`、`keep`
- **通信与控制**：`send`、`inbox`、`approve`、`deny`、`answer`、`config`、`interrupt`、`wait`、`put`、`handoff`、`checkpoint`、`pair`、`session`、`cron`
- **非智能体与文件**：`exec`、`file`
- **更多能力**：`templates`、`mcp`、`events`、`server`、`update`、`machine`、`connect`、`drove`、`skill`、`adapter`、`ai`、`im`、`schema`
- **全局选项**：`--json`（管道模式下默认开启，除 `read`/`file read`/`exec` 外）、`-V`/`--version`、`--licenses`、`--skill`

## h2 adapter

检查、自动下载安装或升级来自官方 ACP Registry 的托管 ACP 适配器（安装目录：`~/.local/share/herdr2/adapters/`）。

```text
Usage: h2 adapter [OPTIONS] <COMMAND>
```

**子命令**：
- `status`：查看托管 ACP 适配器、对应伴生 CLI、安装来源与最新版本状态
- `install`：从官方 ACP Registry 下载并安装缺失的托管 ACP 适配器
- `update`：刷新官方 ACP Registry 索引并将托管 ACP 适配器升级至最新版本
- `config`：修改 `config.toml` 中的 ACP 探测与运行时配置

**选项**：
- `--json`：在终端中也以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 adapter config

更新 `config.toml` 中的 ACP 托管适配器自动安装、Registry 地址、默认权限与 MCP 注入配置。

```text
Usage: h2 adapter config [OPTIONS]
```

**选项**：
- `--auto-install <BOOL>`：是否自动安装缺失的托管 ACP 适配器（`true` 或 `false`）
- `--json`：强制以 JSON 格式输出
- `--registry-url <URL>`：自定义 ACP Registry 索引 URL
- `--clear-registry-url`：将 `acp_registry_url` 重置回官方 ACP Registry 默认地址
- `--default-permissions <MODE>`：默认 ACP 权限策略（可选：`approve-all`、`approve-reads`、`deny-all`、`ask`）
- `--inject-mcp <BOOL>`：是否向 ACP 会话自动注入内置 `herdr2` MCP 服务器（`true` 或 `false`）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 adapter install

从官方 ACP Registry 下载并安装缺失的托管 ACP 适配器。

```text
Usage: h2 adapter install [OPTIONS] [PRESETS]...
```

**参数**：
- `[PRESETS]...`：指定要安装的预设适配器（如 `claude`、`codex`、`pi`、`glm`）

**选项**：
- `--all`：安装全部受支持的托管 ACP 适配器
- `--json`：强制以 JSON 格式输出
- `--detected`：仅为当前 `PATH` 中已检测到伴生 CLI 的智能体安装适配器
- `--force`：即使已安装也强制重新下载安装
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 adapter status

检查托管 ACP 适配器、伴生 CLI 检测状态、安装来源以及当前/最新版本对比。

```text
Usage: h2 adapter status [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--refresh`：汇报最新版本前先刷新官方 ACP Registry 在线索引
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 adapter update

刷新官方 ACP Registry 索引并将已安装的托管 ACP 适配器更新到最新版本。

```text
Usage: h2 adapter update [OPTIONS] [PRESETS]...
```

**参数**：
- `[PRESETS]...`：指定要升级的预设适配器（如 `claude`、`codex`、`pi`、`glm`）

**选项**：
- `--all`：升级所有托管 ACP 适配器
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 ai

查看、测试或配置共享 Core AI 助手，以及调用基于 Core AI 的智能辅助能力（简报汇总、提交信息生成、提示词润色、上下文提示词预测、接力推荐等）。

```text
Usage: h2 ai [OPTIONS] <COMMAND>
```

**子命令**：
- `status`：查看共享 Core AI 助手状态、配置与 KV-cache 指标
- `settings-set`：从 JSON 文件更新共享 Core AI 助手配置
- `models`：从 AI 服务端点（`/models`，兼容 OpenAI 或 Claude 协议）拉取可用模型列表
- `test`：测试共享 Core AI 助手的 URL 与 API Key 连通性
- `probe-prompt-mode`：清除历史 prompt-cache 探测记录，设为 `auto` 并重新探测 `shared-prefix` 与 `compact` 模式
- `handoff-recommend`：为上游会话推荐互补的目标 Provider、交接模式与交接备注
- `briefing`：聚合本地与远端智能体及 Drove 运行记录，生成按优先级排序的复工简报
- `summarize-agent`：为指定智能体或终端生成/刷新简明语义标题与进度微摘要
- `commit-message`：使用 Core AI 为当前未提交改动生成简洁的 Git 提交信息
- `polish-prompt`：将草稿提示词润色为更清晰、结构化的 ACP/CLI 智能体指令
- `predict-prompt`：结合会话上下文预测下一轮后续提示词或补全未写完的行内输入草稿

**选项**：
- `--json`：在终端中也以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 ai briefing

聚合本机与远端机器的智能体以及 Drove 运行状态，生成按优先级排列的快速追赶简报。

```text
Usage: h2 ai briefing [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <ON>`：指定目标远端机器（参见 `h2 machine ls`）
- `--lang <LANG>`：首选输出语言（`zh-CN` / `en`）
- `--away-minutes <AWAY_MINUTES>`：离开时长（分钟），作为生成总览标题的可选上下文
- `--no-ai`：仅返回确定性聚合结果，不调用 Core AI
- `-h, --help`：显示帮助信息

## h2 ai commit-message

利用共享 Core AI 为指定 Git 仓库中尚未提交的改动生成简洁规范的提交信息。

```text
Usage: h2 ai commit-message [OPTIONS]
```

**选项**：
- `--cwd <CWD>`：Git 仓库目录（默认当前工作目录）
- `--json`：强制以 JSON 格式输出
- `--on <ON>`：指定目标远端机器（参见 `h2 machine ls`）
- `--lang <LANG>`：首选输出语言（`zh-CN` / `en`）
- `--no-ai`：不调用 Core AI，仅返回确定性回退结果
- `-h, --help`：显示帮助信息

## h2 ai handoff-recommend

结合上游会话上下文与目标机器已安装预设，推荐最互补的目标 Provider、交接模式及交接备注。

```text
Usage: h2 ai handoff-recommend [OPTIONS] <SOURCE>
```

**参数**：
- `<SOURCE>`：源智能体或终端（`a1`、`t1`、名称或 `machine/a1`）

**选项**：
- `--installed <INSTALLED>`：目标机器上已安装的预设列表（可重复传入或用逗号分隔）
- `--json`：强制以 JSON 格式输出
- `--lang <LANG>`：调用方界面语言（`zh` / `en`）
- `-h, --help`：显示帮助信息

## h2 ai models

从 AI 服务端点（`/models`，兼容 OpenAI 或 Claude 协议）获取可用模型列表。

```text
Usage: h2 ai models [OPTIONS]
```

**选项**：
- `--file <FILE>`：包含端点与凭据配置的输入 JSON 文件路径
- `--json`：强制以 JSON 格式输出
- `--url <URL>`：自定义 API 端点 URL
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `--consume`：读取 `--file` 后立即删除该临时文件
- `-h, --help`：显示帮助信息

## h2 ai polish-prompt

将用户粗略的提示词草稿润色为面向 ACP 或 CLI 编码智能体的清晰结构化提示词。

```text
Usage: h2 ai polish-prompt [OPTIONS] <PROMPT>
```

**参数**：
- `<PROMPT>`：待润色的提示词草稿文本

**选项**：
- `--json`：强制以 JSON 格式输出
- `--target <TARGET>`：可选目标智能体或终端（`a1`、`t1`、名称或 `machine/a1`）
- `--kind <KIND>`：目标智能体类型（`acp` 或 `cli`）
- `--context <CONTEXT>`：可选附加背景提示（如工作区或任务概述）
- `--lang <LANG>`：首选输出语言（`zh-CN` / `en`）
- `--on <ON>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 ai predict-prompt

结合当前会话与工作区上下文，为 ACP 或 CLI 智能体预测下一轮候选后续提示词，或对输入到一半的草稿执行行内幽灵补全（桌面端快捷键 `Ctrl+Alt+G`）。

```text
Usage: h2 ai predict-prompt [OPTIONS] [DRAFT]
```

**参数**：
- `[DRAFT]`：可选的部分输入草稿（传入时执行行内续写补全；省略时预测下一轮后续提示词）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--target <TARGET>`：可选目标智能体或终端（`a1`、`t1`、名称或 `machine/a1`）
- `--kind <KIND>`：目标智能体类型（`acp` 或 `cli`）
- `--context <CONTEXT>`：可选附加背景提示（如工作区或任务概述）
- `--lang <LANG>`：首选输出语言（`zh-CN` / `en`）
- `--max <MAX>`：返回的最大候选建议条数（范围 `1..=3`）
- `--fresh`：跳过本地预测缓存，强制重新生成全新候选建议
- `--on <ON>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 ai probe-prompt-mode

清空此前的 prompt-cache 探测记录，将提示词模式重置为 `auto`，并重新检测端点适用 `shared-prefix` 还是 `compact` 模式。

```text
Usage: h2 ai probe-prompt-mode [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 ai settings-set

从指定的 JSON 文件更新共享 Core AI 助手配置。

```text
Usage: h2 ai settings-set [OPTIONS] --file <FILE>
```

**选项**：
- `--file <FILE>`：包含 Core AI 配置的 JSON 文件路径（必填）
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `--consume`：读取后立即删除输入 JSON 文件（保护 API Key 不落盘残留）
- `-h, --help`：显示帮助信息

## h2 ai status

查看共享 Core AI 助手的当前状态、生效配置以及 KV-cache 命中统计指标。

```text
Usage: h2 ai status [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 ai summarize-agent

为指定智能体或终端生成或刷新简洁的语义标题与进度微摘要。

```text
Usage: h2 ai summarize-agent [OPTIONS] <TARGET>
```

**参数**：
- `<TARGET>`：目标智能体或终端（`a1`、`t1`、名称或 `machine/a1`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--lang <LANG>`：首选输出语言（`zh-CN` / `en`）
- `--no-ai`：不调用 Core AI，仅返回确定性规则摘要
- `-h, --help`：显示帮助信息

## h2 ai test

测试共享 Core AI 助手所配置的 URL、模型与 API Key 是否可用。

```text
Usage: h2 ai test [OPTIONS]
```

**选项**：
- `--file <FILE>`：包含测试参数的临时 JSON 文件路径
- `--json`：强制以 JSON 格式输出
- `--url <URL>`：覆盖测试用的端点 URL
- `--model <MODEL>`：覆盖测试用的模型名称
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `--consume`：读取 `--file` 后立即删除该文件
- `-h, --help`：显示帮助信息

## h2 answer

回答或取消处于 `blocked` 状态的 ACP 智能体当前挂起的结构化交互提问卡片。

```text
Usage: h2 answer [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体地址（`a7`、名称或 `machine/a7`）

**选项**：
- `-a, --answer <TEXT>`：纯文本回答（支持传入选项编号、选项标签文本或自定义自由回复）
- `--json`：强制以 JSON 格式输出
- `--content <JSON>`：结构化 JSON 对象，将各问题字段 ID 映射到所选值或自定义输入值
- `--cancel`：取消/关闭当前挂起的提问卡片而不作答
- `-h, --help`：显示帮助信息

## h2 approve

批准处于 `blocked` 状态的 ACP 智能体当前挂起的权限请求。

```text
Usage: h2 approve [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体地址（`a7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--option <OPTION>`：显式指定要选择的 ACP 权限 `optionId`（默认选择首个匹配的允许选项）
- `-h, --help`：显示帮助信息

## h2 attach

实时附着到正在运行的交互式 PTY 终端以查看输出并进行键盘交互（按 `Ctrl-\` 再按 `d` 安全脱离）。

```text
Usage: h2 attach [OPTIONS] [TERMINAL]
```

**参数**：
- `[TERMINAL]`：目标终端地址（`t7`、名称或 `machine/t7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--observe`：只读观察模式，不转发输入也不触发窗口尺寸变更
- `--history <HISTORY>`：附着时先回放的历史滚动行数（仅主屏幕生效，默认 `0`）
- `-h, --help`：显示帮助信息

## h2 checkpoint

管理隐藏 Git ref 检查点快照、纯轮次改动 Diff、会话与工作区双向回滚以及回归定位。

```text
Usage: h2 checkpoint [OPTIONS] <COMMAND>
```

**子命令**：
- `ls`：列出目标的隐藏 Git ref 检查点及工作区隔离状态
- `snap`：为智能体或终端手动拍摄检查点快照（默认当前窗格/智能体）
- `diff`：查看两个检查点之间的纯改动 Diff
- `rollback`：将会话状态（以及可选的工作区文件）回滚到更早轮次
- `bisect`：定位最可能引入某个缺陷或回归的检查点轮次

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 checkpoint bisect

结合检查点记录与问题现象描述，定位最可能引入 Bug 或回归的会话轮次。

```text
Usage: h2 checkpoint bisect [OPTIONS] --query <QUERY> <TARGET>
```

**参数**：
- `<TARGET>`：智能体（`a1`）、终端（`t1`）、远端目标（`machine/t1`）或唯一名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `--query <QUERY>`：缺陷现象或回归查询描述（例如 `"哪一轮破坏了 auth 测试？"`）
- `--lang <LANG>`：调用方界面语言（`zh` / `en`）
- `-h, --help`：显示帮助信息

## h2 checkpoint diff

查看两个检查点轮次之间由智能体实际产出的纯代码 Diff。

```text
Usage: h2 checkpoint diff [OPTIONS] <TARGET>
```

**参数**：
- `<TARGET>`：智能体（`a1`）、终端（`t1`）、远端目标（`machine/t1`）或唯一名称

**选项**：
- `--from <FROM>`：起始检查点轮次（默认为 `to` 之前的最近一次快照）
- `--json`：强制以 JSON 格式输出
- `--to <TO>`：结束检查点轮次（默认为最新检查点）
- `-h, --help`：显示帮助信息

## h2 checkpoint ls

列出指定智能体或终端的所有隐藏 Git ref 检查点以及当前工作区隔离状态。

```text
Usage: h2 checkpoint ls [OPTIONS] <TARGET>
```

**参数**：
- `<TARGET>`：智能体（`a1`）、终端（`t1`）、远端目标（`machine/t1`）或唯一名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 checkpoint rollback

将指定智能体或终端的对话状态（以及默认包含的工作区文件）回滚到目标轮次。

```text
Usage: h2 checkpoint rollback [OPTIONS] --to <TO> <TARGET>
```

**参数**：
- `<TARGET>`：智能体（`a1`）、终端（`t1`）、远端目标（`machine/t1`）或唯一名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `--to <TO>`：目标检查点轮次（`0` 表示第 1 轮之前的基线）
- `--no-files`：仅回退对话记忆，保持当前工作区文件不变
- `--confirm`：确认在主检出目录或存在同目录空闲 Shell 时执行破坏性文件还原
- `-h, --help`：显示帮助信息

## h2 checkpoint snap

手动为智能体或终端拍摄一次检查点快照（省略目标时默认指向当前窗格或智能体）。

```text
Usage: h2 checkpoint snap [OPTIONS] [TARGET]
```

**参数**：
- `[TARGET]`：智能体（`a1`）、终端（`t1`）、远端目标（`machine/t1`）或唯一名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `--label <LABEL>`：附带记录的书签备注标签
- `-h, --help`：显示帮助信息

## h2 config

在不重启进程的前提下，实时修改存活 ACP 会话的配置项（如模型、思考强度、快速模式或权限/会话模式）。

```text
Usage: h2 config [OPTIONS] --id <ID> <AGENT>
```

**参数**：
- `<AGENT>`：目标智能体地址（`a7`、名称或 `machine/a7`）

**选项**：
- `--id <ID>`：要设置的配置项 ID（例如 `model`、`reasoning_effort`、`fast-mode`、`mode`）
- `--json`：强制以 JSON 格式输出
- `--value <VALUE>`：字符串类型配置值（用于下拉枚举项，如模型、思考强度或模式）
- `--bool <BOOL>`：布尔类型配置值（`true` 或 `false`，例如用于 `fast-mode`）
- `-h, --help`：显示帮助信息

## h2 connect

通过标准输入输出（stdin/stdout）直接承载底层 JSON-RPC 协议，常用于 SSH 跨机桥接（例如 `ssh box herdr2 connect`）。

```text
Usage: h2 connect [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--session <SESSION>`：要连接的 `h2` 会话名（作用同 `H2_SESSION`，在 `sh`、`cmd` 与 PowerShell 中语法一致）
- `-h, --help`：显示帮助信息

## h2 cron

为无头 ACP 智能体（`--kind acp`）或交互式 PTY CLI 智能体（`--kind cli`）创建与管理周期性、一次性或手动触发的调度任务（每个任务自动分配唯一递增编号 `#1`、`#2`…）。

```text
Usage: h2 cron [OPTIONS] <COMMAND>
```

**子命令**：
- `ls`（别名 `list`）：列出定时/手动任务（传入 `--all` 包含已暂停、已完成与异常任务）
- `get`：查看单个任务的完整定义与实时状态
- `create`（别名 `add`）：创建面向 ACP 智能体（`--kind acp`）或 CLI 智能体（`--kind cli`）的任务
- `edit`：修改已存在的任务配置
- `pause`：暂停任务调度而不删除任务定义
- `resume`：恢复已暂停或已完成的任务
- `run`：立即触发执行指定任务（支持按任务编号 `#1`/`1`、任务 ID、前缀或精确名称指定）
- `cancel`：取消某任务当前正在运行中的轮次，不修改其排期定义
- `rm`（别名 `remove`、`delete`）：删除任务及其归档输出文件
- `runs`（别名 `history`）：查看跨全部任务或指定任务的持久化执行历史（`--trash` 查看回收站）
- `run-trash`：将单条已结束运行记录、某任务全部已结束记录或全局已结束记录移入回收站
- `run-restore`：从回收站恢复单条、指定任务或全部已回收运行记录
- `run-purge`：永久删除回收站中的运行记录及其归档 Markdown 输出文件
- `runs-empty-trash`：清空全部（或指定任务的）回收站运行记录与归档输出文件
- `output`：打印某次运行（或某任务最近一次运行）的完整归档 Markdown 输出
- `status`：查看调度器运行状态、当前活跃运行数及下一个到期任务
- `tick`：立即执行一次到期任务扫描评估（可选等待本次派发的运行结束）
- `optimize-schedule`：通过全局 Core AI 解析并规范化自然语言或 Cron 排期描述

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 cron cancel

取消指定任务当前正在运行中的执行轮次，但保留其后续调度计划不变。

```text
Usage: h2 cron cancel [OPTIONS] <JOB>
```

**参数**：
- `<JOB>`：任务 ID、唯一 ID 前缀或精确名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `--reason <REASON>`：可选的取消原因备注
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron create

创建面向无头 ACP 智能体（`--kind acp`）或交互式 CLI 智能体（`--kind cli`）的定时、一次性或手动任务（命令别名：`h2 cron add`）。

```text
Usage: h2 cron create [OPTIONS] <SCHEDULE> [PROMPT] [-- <ARGV>...]
```

**参数**：
- `<SCHEDULE>`：调度时间表达式，支持自然语言（如 `'每天早上9点'`、`'工作日 9:30'`、`'每30分钟'`、`'10分钟后'`、`'every monday 9am'`、`'manual'`/`'手动执行'`）、标准 5 段式 Cron（`'0 9 * * *'`）或 ISO-8601 时间戳
- `[PROMPT]`：每次触发时投递给智能体的任务提示词指令
- `[ARGV]...`：`--` 之后显式指定的命令与参数（覆盖预设默认启动参数）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--name <NAME>`：可选的任务易读名称
- `--kind <KIND>`：目标执行平面：`acp`（无头结构化 ACP 智能体 `a*`，默认）或 `cli`（交互式 PTY CLI 智能体或 Shell 命令 `t*`）
- `--agent <AGENT>`：内置智能体预设（`claude`、`codex`、`agy`、`grok`、`hermes`、`zcode`、`trae` 等）或模板名称
- `--line <LINE>`：`--kind cli` 任务的 Shell 命令行（例如 `claude -p "check build"` 或脚本命令）
- `--cwd <CWD>`：任务执行的工作目录
- `--model <MODEL>`：可选的模型覆盖
- `--effort <EFFORT>`：可选的思考强度覆盖（`low`、`medium`、`high` 等）
- `--mode <MODE>`：可选的 ACP 会话模式覆盖
- `--permissions <PERMISSIONS>`：ACP 权限策略（无人值守定时任务默认为 `approve-all`；可选：`approve-all`、`approve-reads`、`deny-all`、`ask`）
- `--system-prompt <SYSTEM_PROMPT>`：可选的 ACP 系统提示词覆盖
- `--no-mcp`：禁用在 ACP 运行时自动注入内置 `herdr2` MCP 服务器
- `--env <KEY=VAL>`：附加环境变量 `KEY=VAL`（可重复指定）
- `--label <KEY=VALUE>`：为派生出的智能体/终端附加标签 `key=value`（可重复指定）
- `--target <TARGET>`：直接将提示词派发到已存活的智能体（`a*`）或终端（`t*`）/ 名称，而非新建会话
- `--keep-session`：运行结束后保留新派生的会话存活以供检查
- `--reuse-session`：跨多次触发复用同一个专属温热会话（若已退出则自动重建）
- `--continuity`：将本任务上一次运行的输出自动注入到下一次运行的提示词上下文中
- `--context-from <JOB>`：将另一个任务 ID/名称的最新输出注入到本任务提示词中（可重复指定）
- `--repeat <REPEAT>`：可选的最大重复执行次数限制（省略表示无限周期循环）
- `--timezone <TIMEZONE>`：时区设置（`local`、`UTC`、`+08:00` 或 IANA 时区名如 `Asia/Shanghai`）
- `--grace-minutes <GRACE_MINUTES>`：错峰补跑宽限窗口分钟数（`0` 表示绝不补跑，上限 `1440`）
- `--catch-up <CATCH_UP>`：超过宽限期后的过期周期任务是否补跑一次（`on` 或 `off`）
- `--timeout <TIMEOUT>`：单次运行超时秒数（`0` 表示不限时，默认 `600`）
- `--notify-im <ACCOUNT>`：运行结束后自动发送通知的 Herdr2 IM 机器人账号 ID（如 `feishu` 或 `auto`）
- `--notify-im-peer <PEER_ID>`：运行后接收通知的 IM 会话/用户 ID（如飞书 `oc_...` 或 `ou_...`；默认发往最近活跃对端）
- `--notify-im-on <always|failure|off>`：IM 自动通知触发策略：`always`（设置 IM 目标时默认）、`failure`（仅失败时）或 `off`
- `--paused`：以暂停状态创建任务，暂不排入 `next_run_at`
- `--paused-reason <PAUSED_REASON>`：配合 `--paused` 创建时记录的审计原因
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron edit

原地修改已存在定时/手动任务的排期、提示词、执行平面、模型或会话复用策略。

```text
Usage: h2 cron edit [OPTIONS] <JOB> [-- <ARGV>...]
```

**参数**：
- `<JOB>`：任务 ID、唯一 ID 前缀或精确名称
- `[ARGV]...`：`--` 之后用于替换的命令参数列表

**选项**：
- `--json`：强制以 JSON 格式输出
- `--schedule <SCHEDULE>`：更新排期表达式
- `--prompt <PROMPT>`：更新任务提示词
- `--name <NAME>`：更新任务名称
- `--kind <KIND>`：更新目标执行平面（`acp` 或 `cli`）
- `--agent <AGENT>`：更新智能体预设或模板名称
- `--line <LINE>`：更新 `--kind cli` 的命令行
- `--cwd <CWD>`：更新工作目录
- `--model <MODEL>`：更新模型覆盖
- `--effort <EFFORT>`：更新思考强度覆盖
- `--mode <MODE>`：更新 ACP 会话模式
- `--permissions <PERMISSIONS>`：更新 ACP 权限策略（`approve-all`、`approve-reads`、`deny-all`、`ask`）
- `--system-prompt <SYSTEM_PROMPT>`：更新系统提示词
- `--no-mcp <NO_MCP>`：开启或关闭禁用 MCP 注入（`true` 或 `false`）
- `--target <TARGET>`：更新绑定的存活目标会话
- `--keep-session <KEEP_SESSION>`：设置运行后是否保留会话（`true` 或 `false`）
- `--reuse-session <REUSE_SESSION>`：设置是否跨轮次复用专属温热会话（`true` 或 `false`）
- `--continuity <CONTINUITY>`：设置是否注入上一轮输出上下文（`true` 或 `false`）
- `--context-from <JOB>`：更新依赖上下文来源任务
- `--repeat <REPEAT>`：更新重复次数上限（传 `0` 清除上限恢复无限循环）
- `--timezone <TIMEZONE>`：更新时区设置
- `--grace-minutes <GRACE_MINUTES>`：更新补跑宽限分钟数
- `--catch-up <CATCH_UP>`：更新过期补跑开关（`on` 或 `off`）
- `--timeout <TIMEOUT>`：更新单次运行超时秒数
- `--notify-im <ACCOUNT>`：设置运行后通知的 IM 机器人账号 ID（传 `""` 清空）
- `--notify-im-peer <PEER_ID>`：设置运行后通知的 IM 对端 ID（传 `""` 清空）
- `--notify-im-on <always|failure|off>`：设置 IM 通知触发策略：`always`、`failure` 或 `off`（传 `""` 清空）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron get

查看单个定时/手动任务的完整定义、下次触发时间与实时执行状态。

```text
Usage: h2 cron get [OPTIONS] <JOB>
```

**参数**：
- `<JOB>`：任务 ID、唯一 ID 前缀、任务编号（`#1`、`<machine>/#1`）或精确名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`（别名 `--device`）：指定目标执行设备（参见 `h2 machine ls`，或传 `local`）
- `-h, --help`：显示帮助信息

## h2 cron ls

列出当前已创建的定时/手动任务（默认跨已连接远端设备聚合展示；命令别名：`h2 cron list`）。

```text
Usage: h2 cron ls [OPTIONS]
```

**选项**：
- `--all`：同时包含已暂停、已完成与异常终止的任务
- `--json`：强制以 JSON 格式输出
- `--here`：仅列出本机任务，不聚合远端设备任务
- `--on <MACHINE>`（别名 `--device`）：指定目标执行设备（参见 `h2 machine ls`，或传 `local`）
- `-h, --help`：显示帮助信息

## h2 cron optimize-schedule

调用共享 Core AI 解析并优化自然语言排期描述或 Cron 表达式，返回标准化排期与人类可读说明。

```text
Usage: h2 cron optimize-schedule [OPTIONS] <SCHEDULE>
```

**参数**：
- `<SCHEDULE>`：待解析与优化的排期描述（自然语言或 Cron 表达式）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--timezone <TIMEZONE>`：可选时区（`local`、`UTC`、`+08:00` 或 IANA 名称如 `Asia/Shanghai`）
- `--lang <LANG>`：首选输出语言（`zh-CN` / `en`）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron output

打印某次任务运行（或指定任务最近一次运行）归档保存的完整 Markdown 输出内容。

```text
Usage: h2 cron output [OPTIONS] <ID>
```

**参数**：
- `<ID>`：运行记录 ID（`r...`），或任务 ID / 名称（当传入 `--job` 或标识符不以 `r` 开头时自动按任务解析）

**选项**：
- `--job`：显式将 `<ID>` 作为任务引用解析并读取其最新一次运行输出
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron pause

暂停指定任务的后续自动触发，保留任务配置与历史记录不变。

```text
Usage: h2 cron pause [OPTIONS] <JOB>
```

**参数**：
- `<JOB>`：任务 ID、唯一 ID 前缀或精确名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `--reason <REASON>`：可选的暂停审计原因
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron resume

恢复已暂停或已完成的任务，使其重新进入调度队列。

```text
Usage: h2 cron resume [OPTIONS] <JOB>
```

**参数**：
- `<JOB>`：任务 ID、唯一 ID 前缀或精确名称

**选项**：
- `--at <AT>`：显式指定下一次触发的 ISO-8601 时间戳
- `--json`：强制以 JSON 格式输出
- `--run-now`：设为在下一次调度心跳（tick）立即触发执行
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron rm

删除指定的定时/手动任务及其所有归档输出文件（命令别名：`h2 cron remove`、`h2 cron delete`）。

```text
Usage: h2 cron rm [OPTIONS] <JOB>
```

**参数**：
- `<JOB>`：任务 ID、唯一 ID 前缀或精确名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron run

立即手动触发指定任务执行（支持按任务编号 `#1`/`1`、任务 ID、唯一前缀或精确名称调用）。

```text
Usage: h2 cron run [OPTIONS] <JOB>
```

**参数**：
- `<JOB>`：任务编号（如 `#1` 或 `1`）、任务 ID、唯一 ID 前缀或精确名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `--prompt <PROMPT>`：可选的仅针对本次运行的附加补充指令
- `--mode <MODE>`：执行模式：`current`（在当前智能体会话上下文中内联执行；从智能体内部调用时默认为此模式）或 `new`（按任务自身配置派生全新智能体会话）
- `--new`：`--mode new` 的简写，强制派生全新智能体会话执行该任务
- `--target <TARGET>`：使用 `current` 模式时显式指定的存活智能体（`a*`）或终端（`t*`）
- `--wait`：同步阻塞等待本次运行完成并直接打印输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron run-purge

永久删除回收站中的单条运行记录及其归档 Markdown 输出文件。

```text
Usage: h2 cron run-purge [OPTIONS] <RUN_ID>
```

**参数**：
- `<RUN_ID>`：要永久删除的运行记录 ID（或唯一前缀）

**选项**：
- `--force`：允许跳过先移入回收站的步骤，直接永久删除尚未回收的已结束运行记录
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron run-restore

从回收站恢复单条运行记录、指定任务的全部已回收记录或全局所有已回收记录。

```text
Usage: h2 cron run-restore [OPTIONS] [RUN_ID]
```

**参数**：
- `[RUN_ID]`：要恢复的已回收运行记录 ID（或唯一前缀）

**选项**：
- `--job <JOB>`：恢复属于该任务 ID、前缀或名称的所有已回收运行记录
- `--json`：强制以 JSON 格式输出
- `--all`：恢复所有任务的全部已回收运行记录
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron run-trash

将单条已结束运行记录、某任务的全部已结束记录或全局所有已结束记录移入回收站。

```text
Usage: h2 cron run-trash [OPTIONS] [RUN_ID]
```

**参数**：
- `[RUN_ID]`：要移入回收站的运行记录 ID（或唯一前缀）

**选项**：
- `--job <JOB>`：将该任务 ID、前缀或名称下所有已结束运行记录移入回收站
- `--json`：强制以 JSON 格式输出
- `--all`：将全局所有任务的已结束运行记录移入回收站
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron runs

查看跨全部任务或指定任务的持久化执行历史（命令别名：`h2 cron history`）。

```text
Usage: h2 cron runs [OPTIONS] [JOB]
```

**参数**：
- `[JOB]`：可选的任务 ID、前缀、任务编号（`#1`、`<machine>/#1`）或名称过滤条件

**选项**：
- `--json`：强制以 JSON 格式输出
- `--limit <LIMIT>`：最多显示的记录条数（范围 `1..=500`，默认 `20`）
- `--trash`：查看回收站中的已回收运行记录，而非活跃历史记录
- `--here`：仅列出本机运行记录，不聚合远端设备记录
- `--on <MACHINE>`（别名 `--device`）：指定目标执行设备（参见 `h2 machine ls`，或传 `local`）
- `-h, --help`：显示帮助信息

## h2 cron runs-empty-trash

永久清空回收站中全部运行记录（或仅清空指定任务的已回收记录）及其归档 Markdown 输出文件。

```text
Usage: h2 cron runs-empty-trash [OPTIONS]
```

**选项**：
- `--job <JOB>`：可选的任务 ID、前缀或名称过滤条件（省略则清空整个回收站）
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron status

检查 Cron 调度器运行状态、当前正在执行的任务数以及下一个即将到期的任务。

```text
Usage: h2 cron status [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 cron tick

立即对所有到期任务执行一次调度评估（可选同步等待本次派发的全部任务运行完成）。

```text
Usage: h2 cron tick [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--wait`：等待本次 `tick` 派发的所有运行任务执行完毕后再返回
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 deny

拒绝处于 `blocked` 状态的 ACP 智能体当前挂起的权限请求。

```text
Usage: h2 deny [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体地址（`a7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--option <OPTION>`：显式指定要选择的 ACP 权限 `optionId`（默认选择首个匹配的拒绝选项）
- `-h, --help`：显示帮助信息

## h2 drove

管理 Drove 多智能体 DAG 编排系统，包括启动计划、监控执行、处理 Worker 通信、角色路由配置与 Web 控制台。

```text
Usage: h2 drove [OPTIONS] [COMMAND]
```

**子命令**：
- `candidates`：分页审阅已固定的候选补丁、风险评估原因与批量审批资格
- `approve`：从包含 `taskId`、`candidate` 与 `reviewId` 的 JSON 数组中批量合入 1–8 项已明确审阅的候选
- `ack-notice`：确认收到当前决策提醒（不会代替任何候选审批或提问回复）
- `recap`：从阻塞项、执行结果、恢复建议与成本指标的有界快照中恢复编排协调
- `diff`：审阅已冻结的候选补丁、当前实时 Worktree（`--live`）或全 Run 文件重叠汇总（`--all`）
- `merge`：将已通过验证并审阅确认的候选合入编排者分支
- `merged`：登记由编排者手动解决冲突并验证后落地的提交
- `reject`：将保留的隔离工作区退回给 Worker 继续返工修改
- `rollback`：丢弃未合入任务或回滚其独立落地提交（并列出级联失效的下游任务）
- `status`：查看 Drove Web 服务、角色配置、AI 状态与活跃 Run
- `web`：打印或在浏览器中打开 Drove Web UI 地址
- `runs`（别名 `ls`）：列出 Drove Run 记录（只读）
- `roles`：查看已配置的 Drove 角色、模型与路由策略（只读）
- `settings` / `settings-set`：读取或通过 JSON 文件更新 Drove 配置
- `probe`：探测已安装的 ACP 智能体并发现其支持的实时模型与思考强度选项
- `ai-test` / `magpie-test`：测试轻量级 AI 助手或可选 Magpie 配额网关连通性
- `roles-ai-config`：使用已配置的 AI 助手自动规划 Drove 角色、模型、擅长标签与路由说明
- `use`：设置后续 CLI 命令默认使用的当前活跃 Run ID
- `plan` / `add` / `edit` / `quick`：预检或创建 Run、向已有 Run 追加任务、就地编辑未启动任务，或单条命令速启任务
- `wait` / `inbox` / `show` / `ack` / `reply`：等待协调消息或 Run 结束（`--now` 立即拉取）、查看/确认/回复 Worker 提问
- `send` / `inspect` / `retry` / `route`：向运行中 Worker 发指导、排查诊断、按失败 attempt 重试任务，或改派角色/模型（`--in-place` 支持原地热切模型）
- `cancel` / `complete` / `pause` / `resume`：取消任务或 Run、完成收尾校验、暂停或恢复调度（`--takeover` 支持跨会话接管）
- `worker`：由派生 Worker ACP 会话内部调用的协议与补丁采集子命令组
- `install`：安装 Drove 配套智能体技能（`drove`、`drove-add`、`drove-setup`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 drove ack

确认（标记已读）协调器收件箱中的指定消息。

```text
Usage: h2 drove ack [OPTIONS] <MESSAGE_ID>
```

**参数**：
- `<MESSAGE_ID>`：待确认的消息 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove ack-notice

确认已收到当前决策提醒通知（仅抑制当前批次重复提醒，不会批准任何候选或回复任何提问）。

```text
Usage: h2 drove ack-notice [OPTIONS] <RUN> <NOTICE>
```

**参数**：
- `<RUN>`：目标 Run ID
- `<NOTICE>`：从 `h2 drove recap` 返回的通知标识（Notice ID）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <ON>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove add

向已存在的 Drove Run 追加一个或多个新任务（支持文件、标准输入或命令行参数定义）。

```text
Usage: h2 drove add [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：目标 Run ID（默认使用 `drove use` 选定的 Run 或最新活跃 Run）
- `--file <FILE>`：包含任务定义的 YAML/JSON 文件路径
- `--stdin`：从标准输入读取任务定义
- `--key <KEY>`：新任务的唯一 Key
- `--title <TITLE>`：任务标题
- `--change <CHANGE>`：任务变更目标与具体要求描述
- `--role <ROLE>`：指定执行角色
- `--deps <DEPS>`：前置依赖任务 Key
- `--verify <VERIFY>`：任务级验证命令
- `--worktree`：为该任务启用独立 Git Worktree 隔离
- `--fork-from <SOURCE>`：从 `coordinator` 或上游 `<task_key>` 温热分叉继承初始上下文
- `--channels <CHANNELS>`：让该任务订阅共享接口契约频道（逗号分隔）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove ai-test

测试 Drove 轻量级 AI 助手的端点 URL 与 API Key 是否可用。

```text
Usage: h2 drove ai-test [OPTIONS]
```

**选项**：
- `--file <FILE>`：包含测试配置的输入 JSON 文件
- `--json`：强制以 JSON 格式输出
- `--url <URL>`：覆盖测试用的 API URL
- `--model <MODEL>`：覆盖测试用的模型名称
- `--on <MACHINE>`：指定目标远端机器
- `--consume`：读取 `--file` 后立即删除该临时文件
- `-h, --help`：显示帮助信息

## h2 drove approve

从包含 `taskId`、`candidate` 与 `reviewId` 的 JSON 数组中批量合入 1–8 项已明确审阅的低/中风险候选。

```text
Usage: h2 drove approve [OPTIONS] --file <FILE> <RUN>
```

**参数**：
- `<RUN>`：目标 Run ID（可选冠以 `machine/` 前缀）

**选项**：
- `--file <FILE>`：仅包含主控明确选中并审阅通过条目的 JSON 文件路径
- `--json`：强制以 JSON 格式输出
- `--resume <RESUME>`：使用针对剩余未完成项重新审阅生成的 JSON 文件继续执行中断批次
- `--on <ON>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove cancel

取消指定任务（按 Task ID 或 Key），或在不传任务目标时取消整个 Run。

```text
Usage: h2 drove cancel [OPTIONS] [TARGET]
```

**参数**：
- `[TARGET]`：要取消的任务 ID/Key（省略则取消目标 Run）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--skip-ok`：将该已取消任务从下游待执行任务的依赖中剥离，避免下游任务被级联跳过
- `--run <RUN>`：指定所属 Run ID
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove candidates

分页查看当前 Run 中已固定的候选补丁、风险评估原因与批量审批资格（每页最多 8 项）。

```text
Usage: h2 drove candidates [OPTIONS] <RUN>
```

**参数**：
- `<RUN>`：目标 Run ID（可选冠以 `machine/` 前缀）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--offset <OFFSET>`：从上一页返回的 `nextOffset` 位置继续翻页（默认 `0`）
- `--on <ON>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove complete

结束并收尾指定 Run（若配置了 Run 级验证门禁 `verify`，将先执行验证）。

```text
Usage: h2 drove complete [OPTIONS] [RUN]
```

**参数**：
- `[RUN]`：Run ID（支持位置参数或 `--run`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：Run ID（与位置参数 `<RUN>` 等价）
- `--summary <SUMMARY>`：本次 Run 的最终完成总结
- `--force`：强制完成（跳过部分未就绪检查）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove diff

检查已固定的任务候选补丁、当前活跃 Worktree 实时改动（`--live`）或全 Run 隔离工作区的文件重叠汇总（`--all`）。

```text
Usage: h2 drove diff [OPTIONS] [TASK]
```

**参数**：
- `[TASK]`：任务 Key 或 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--live`：读取当前隔离 Worktree 相对于本轮基线的实时内容（含未跟踪文件，不改变已固定候选）
- `--all`：汇总该 Run 内所有隔离任务的实时改动文件及潜在路径重叠提示
- `--run <RUN>`：使用任务 Key 或 `--all` 时指定所属 Run ID
- `--on <ON>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove edit

原地修改尚未开始执行（`pending`、`ready`、`skipped` 或 `failed`）任务的规格描述、依赖关系、Worktree 隔离或超时配置。

```text
Usage: h2 drove edit [OPTIONS] <TASK>
```

**参数**：
- `<TASK>`：目标任务 ID 或 Key

**选项**：
- `--file <FILE>`：包含更新规格的 YAML/JSON 文件路径
- `--json`：强制以 JSON 格式输出
- `--stdin`：从标准输入读取更新规格
- `--title <TITLE>`：更新任务标题
- `--target <TARGET>`：更新目标模块/目录提示
- `--change <CHANGE>`：更新任务变更要求描述
- `--acceptance <ACCEPTANCE>`：更新验收标准
- `--constraints <CONSTRAINTS>`：更新约束条件
- `--ownership <OWNERSHIP>`：更新独占/写范围声明
- `--verify <VERIFY>`：更新任务级验证命令
- `--deps <DEPS>`：替换前置依赖任务 Key 列表（逗号分隔）
- `--clear-deps`：清空该任务的全部前置依赖
- `--role <ROLE>`：更新执行角色
- `--worktree`：开启独立 Git Worktree 隔离
- `--no-worktree`：关闭独立 Git Worktree 隔离
- `--timeout <TIMEOUT>`：更新超时时间（秒）
- `--no-review`：跳过自动代码审查门禁
- `--run <RUN>`：指定所属 Run ID
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove inbox

列出指定 Run 中协调器尚未读取的收件箱消息（包括 Worker 提问、升级通知等）。

```text
Usage: h2 drove inbox [OPTIONS] [RUN]
```

**参数**：
- `[RUN]`：Run ID（支持位置参数或 `--run`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：Run ID（与位置参数 `<RUN>` 等价）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove inspect

查看指定任务或执行尝试（attempt）的结构化诊断信息与最近日志条目。

```text
Usage: h2 drove inspect [OPTIONS] <TARGET>
```

**参数**：
- `<TARGET>`：任务 ID/Key 或 attempt ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：指定所属 Run ID
- `--tail <TAIL>`：返回的最近会话记录条数（范围 `1..=200`，默认 `30`）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove install

安装 Drove 配套的智能体技能文件（`drove`、`drove-add`、`drove-setup`）。

```text
Usage: h2 drove install [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--target <DIR>`：自定义技能安装目标目录
- `-h, --help`：显示帮助信息

## h2 drove magpie-test

测试可选的 Magpie 配额网关连通性与响应状态。

```text
Usage: h2 drove magpie-test [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--url <URL>`：覆盖测试用的 Magpie 网关 URL
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove merge

将已通过验证并经主控审阅的候选提交合入编排者目标分支（保留无关的本地改动与暂存区）。

```text
Usage: h2 drove merge [OPTIONS] --candidate <CANDIDATE> <TASK>
```

**参数**：
- `<TASK>`：任务 Key 或 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：使用任务 Key 时指定所属 Run ID
- `--on <ON>`：指定目标远端机器
- `--candidate <CANDIDATE>`：从 `h2 drove diff <TASK>` 获取的精确候选提交 SHA 或 AOSP Harness 清单摘要（必填）
- `-h, --help`：显示帮助信息

## h2 drove merged

在主控手动解决冲突并完成验证后，登记目标分支上实际落地的提交号。

```text
Usage: h2 drove merged [OPTIONS] --candidate <CANDIDATE> --commit <COMMIT> <TASK>
```

**参数**：
- `<TASK>`：任务 Key 或 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：使用任务 Key 时指定所属 Run ID
- `--on <ON>`：指定目标远端机器
- `--candidate <CANDIDATE>`：从 `h2 drove diff <TASK>` 获取的精确候选提交 SHA 或 Harness 清单摘要（必填）
- `--commit <COMMIT>`：目标分支上实际代表该已集成工作的完整 Commit SHA（必填）
- `-h, --help`：显示帮助信息

## h2 drove pause

暂停指定 Run 的新任务调度（已在运行的 Worker 不受强制中止影响）。

```text
Usage: h2 drove pause [OPTIONS] [RUN]
```

**参数**：
- `[RUN]`：Run ID（支持位置参数或 `--run`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：Run ID（与位置参数 `<RUN>` 等价）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove plan

从 YAML/JSON 计划文件或标准输入创建新的 Drove Run，并立即启动其任务 DAG 调度。

```text
Usage: h2 drove plan [OPTIONS]
```

**选项**：
- `--dry-run`（别名 `--validate-only`）：在启动 Run 前校验整张任务依赖图、引用与循环依赖并预览展开结果，不创建或切换当前 Run
- `--json`：强制以 JSON 格式输出
- `--file <FILE>`：计划 YAML 或 JSON 文件（支持 `{ objective?, maxConcurrency?, verify?, tasks: [...] }` 或任务数组）
- `--stdin`：从标准输入读取 YAML/JSON 计划
- `--objective <OBJECTIVE>`：本次 Run 的总体目标（默认取计划内 `objective` 或目录名）
- `--cwd <CWD>`：工作区根目录（优先取计划内 `cwd`，否则默认当前工作目录）
- `--max-concurrency <MAX_CONCURRENCY>`：最大并行 Worker 数（范围 `1..16`）
- `--verify <VERIFY>`：在 `complete` 阶段执行的 Run 级验证命令
- `--session <SESSION>`：覆盖协调器会话地址（默认自动取 `$H2_AGENT_ID` 或 `$H2_TERMINAL_ID`）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove probe

探测已安装的 ACP 智能体并发现其可用的实时模型与思考强度（effort）选项。

```text
Usage: h2 drove probe [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `--refresh`：执行真实的 ACP `initialize` + `session/new` 实时探测，而非快速缓存/PATH 扫描
- `-h, --help`：显示帮助信息

## h2 drove quick

直接通过一条命令快速发起只包含单个任务的 Drove Run。

```text
Usage: h2 drove quick [OPTIONS] <PROMPT>
```

**参数**：
- `<PROMPT>`：任务需求描述

**选项**：
- `--json`：强制以 JSON 格式输出
- `--role <ROLE>`：执行角色（默认 `coder`）
- `--cwd <CWD>`：工作区目录
- `--verify <VERIFY>`：验证命令
- `--worktree`：启用独立 Git Worktree 隔离
- `--fork-from <SOURCE>`：从 `coordinator` 温热分叉继承初始上下文
- `--wait`：阻塞等待该任务完成
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove recap

读取有界的 Run 状态快照（包含目标、近期任务结果、阻塞项、失败恢复建议、批次进度与耗时/成本指标），用于长任务恢复或增量轮询。

```text
Usage: h2 drove recap [OPTIONS] <RUN>
```

**参数**：
- `<RUN>`：目标 Run ID（可选冠以 `machine/` 前缀）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--limit <LIMIT>`：每个分区最多返回的任务、待办动作与消息条数（范围 `1..=50`，默认 `12`）
- `--since-ms <SINCE_MS>`：仅包含在该毫秒游标及之后更新的任务与决策历史（默认 `0`）
- `--budget-bytes <BUDGET_BYTES>`：紧凑 JSON 响应的最大字节预算（范围 `4096..=131072`，默认 `32768`）
- `--on <ON>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove reject

驳回待确认候选并将保留的隔离工作区退回给 Worker 继续返工修改。

```text
Usage: h2 drove reject [OPTIONS] --candidate <CANDIDATE> <TASK>
```

**参数**：
- `<TASK>`：任务 Key 或 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：使用任务 Key 时指定所属 Run ID
- `--on <ON>`：指定目标远端机器
- `--candidate <CANDIDATE>`：从 `h2 drove diff <TASK>` 获取的精确候选提交 SHA 或 Harness 清单摘要（必填）
- `--reason <REASON>`：要求 Worker 在保留工作区中继续修改的具体意见
- `-h, --help`：显示帮助信息

## h2 drove reply

回复来自 Worker 的阻塞提问或升级求助消息，使 Worker 得以继续执行。

```text
Usage: h2 drove reply [OPTIONS] <MESSAGE_ID> <BODY>
```

**参数**：
- `<MESSAGE_ID>`：要回复的消息 ID
- `<BODY>`：回复内容文本

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove resume

恢复处于暂停状态的 Drove Run（或通过 `--takeover` 在原编排者关闭后接管该 Run）。

```text
Usage: h2 drove resume [OPTIONS] [RUN]
```

**参数**：
- `[RUN]`：Run ID（支持位置参数或 `--run`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--takeover`：将当前活跃的本地会话绑定接管到因原编排者关闭（`coordinator_closed`）而暂停的 Run
- `--run <RUN>`：Run ID（与位置参数 `<RUN>` 等价）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove retry

重试失败或中断的任务，支持绑定特定失败 attempt 防止误用过期决策，或附带修复提示及更换角色、智能体与模型。

```text
Usage: h2 drove retry [OPTIONS] <TASK>
```

**参数**：
- `<TASK>`：待重试的任务 ID 或 Key

**选项**：
- `--from-attempt <FROM_ATTEMPT>`：仅重试由 `recap` 定位的特定失败 attempt（拒绝过期的重试请求）
- `--json`：强制以 JSON 格式输出
- `--hint <HINT>`：传递给下一轮 Worker 的修复指导说明
- `--role <ROLE>`：覆盖重试使用的角色
- `--agent <AGENT>`：覆盖重试使用的 ACP 智能体预设
- `--model <MODEL>`：覆盖重试使用的模型
- `--effort <EFFORT>`：覆盖重试使用的思考强度
- `--review-agent <REVIEW_AGENT>`：覆盖审查阶段的智能体
- `--review-model <REVIEW_MODEL>`：覆盖审查阶段的模型
- `--no-review`：本次重试跳过自动代码审查门禁
- `--fresh`：忽略上一轮会话上下文，以全新会话重试
- `--user-override`：经用户显式批准，绕过触发的审查硬熔断（`awaiting_user_decision`）
- `--override-reason <OVERRIDE_REASON>`：配合 `--user-override` 记录用户决策的审计备注
- `--run <RUN>`：指定所属 Run ID
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove roles

以只读方式查看当前已配置的 Drove 角色、对应模型以及路由策略。

```text
Usage: h2 drove roles [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 drove roles-ai-config

利用已配置的 AI 助手模型自动规划 Drove 角色分配、候选模型、擅长标签与路由说明。

```text
Usage: h2 drove roles-ai-config [OPTIONS]
```

**选项**：
- `--file <FILE>`：可选输入配置 JSON 文件
- `--json`：强制以 JSON 格式输出
- `--mode <MODE>`：配置范围，支持 `models`、`strengths`、`notes` 或 `all`
- `--instruction <INSTRUCTION>`：可选偏好指令，用于引导角色分配策略
- `--apply`：显式确认将 AI 生成的角色配置写入 `drove.json`
- `--dry-run`：仅预览生成结果，不保存到 `drove.json`
- `--language <LANGUAGE>`：擅长标签与理由说明的首选语言（如 `zh-CN` 或 `en`）
- `--on <MACHINE>`：指定目标远端机器
- `--consume`：读取 `--file` 后立即删除该文件
- `-h, --help`：显示帮助信息

## h2 drove rollback

丢弃尚未合入的待确认任务候选，或撤销已应用的快照增量 / 独立落地提交（回滚已合入任务时清除旧 Run 验收记录并返回级联失效的 `invalidated` 下游列表）。

```text
Usage: h2 drove rollback [OPTIONS] --candidate <CANDIDATE> <TASK>
```

**参数**：
- `<TASK>`：任务 Key 或 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：使用任务 Key 时指定所属 Run ID
- `--on <ON>`：指定目标远端机器
- `--candidate <CANDIDATE>`：从 `h2 drove diff <TASK>` 获取的精确候选提交 SHA 或 Harness 清单摘要（必填）
- `-h, --help`：显示帮助信息

## h2 drove route

对尚未开始执行（`pending` 或 `ready`）的任务动态覆盖其角色、智能体、模型、思考强度或目标 Worker 绑定，或通过 `--in-place` 在不中断运行中尝试的前提下原地热切存活 Worker 的模型/思考强度。

```text
Usage: h2 drove route [OPTIONS] <TASK>
```

**参数**：
- `<TASK>`：目标任务 ID 或 Key

**选项**：
- `--json`：强制以 JSON 格式输出
- `--role <ROLE>`：覆盖分配的角色
- `--agent <AGENT>`：覆盖分配的 ACP 智能体
- `--model <MODEL>`：覆盖分配的模型
- `--effort <EFFORT>`：覆盖分配的思考强度
- `--worker <WORKER>`：指定绑定的 Worker
- `--in-place`：原地切换存活 Worker 的模型与思考强度，不重启正在运行的 attempt
- `--run <RUN>`：指定所属 Run ID
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove runs

以只读方式列出 Drove Run 记录（命令别名：`h2 drove ls`）。

```text
Usage: h2 drove runs [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--trash`：查看回收站中的 Run，而非活跃/已完成 Run
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 drove send

向正在执行指定任务的 Worker 发送补充指导消息，或附带 `--interrupt` 打断其当前轮次。

```text
Usage: h2 drove send [OPTIONS] <TASK> <TEXT>
```

**参数**：
- `<TASK>`：目标任务 ID 或 Key
- `<TEXT>`：要发送的指导内容

**选项**：
- `--interrupt`：先中断 Worker 当前轮次再投递指导消息
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：指定所属 Run ID
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove settings

读取 Drove 当前配置、解析后的角色定义以及 AI 连接状态。

```text
Usage: h2 drove settings [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--section <SECTION>`：仅返回特定配置分组（`roles`、`agents`、`ai`、`magpie`、`config`）
- `--compact`：返回精简摘要，省略完整的探测模型列表
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove settings-set

从 JSON 文件更新 Drove 配置（可选在读取后立即删除临时文件）。

```text
Usage: h2 drove settings-set [OPTIONS] --file <FILE>
```

**选项**：
- `--file <FILE>`：包含 Drove 配置的 JSON 文件路径（必填）
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `--consume`：读取后立即删除输入 JSON 文件（保护 API Key 安全）
- `-h, --help`：显示帮助信息

## h2 drove show

按 ID 查看某个 Run、Task（`tsk_...`）或 Message（`msg_...`）的完整快照。

```text
Usage: h2 drove show [OPTIONS] [ID]
```

**参数**：
- `[ID]`：Run ID、Task ID（`tsk_...`）或 Message ID（`msg_...`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：Run ID（与位置参数 `<RUN_ID>` 等价）
- `--full`：包含完整任务规格（`change`、`acceptance`、`constraints`），而非精简摘要
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove status

显示 Drove Web 服务状态、已配置角色、AI 助手状态以及当前活跃的 Run 列表。

```text
Usage: h2 drove status [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 drove use

设置后续 `h2 drove` 命令默认操作的活跃 Run ID。

```text
Usage: h2 drove use [OPTIONS] <RUN_ID>
```

**参数**：
- `<RUN_ID>`：要设为默认的 Run ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 drove wait

阻塞等待指定 Run 中出现未处理的协调器消息、任务失败或整个 Run 结束。

```text
Usage: h2 drove wait [OPTIONS] [RUN]
```

**参数**：
- `[RUN]`：Run ID（支持位置参数或 `--run`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：Run ID（与位置参数 `<RUN>` 等价）
- `--timeout <TIMEOUT>`：等待超时时间（秒，默认 `300`）
- `--now`：立即读取当前待处理决策（`nextActions`）与进度快照（适合重连后快速同步，不阻塞等待）
- `--since-seq <SINCE_SEQ>`：仅等待大于该事件序号的新变更（默认 `0`）
- `--on-task-done`（别名 `--on-change`）：只要有任意新任务进入终态即立即返回，不必等待整个 Run 结算
- `--full`：返回完整任务规格而非精简任务摘要
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 drove web

打印 Drove Web UI 的访问链接，并默认在系统浏览器中打开。

```text
Usage: h2 drove web [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--run <RUN>`：预选并直达指定 Run ID（如 `run_...` 或 `machine/run_...`）
- `--on <MACHINE>`：指定目标远端机器
- `--no-open`：仅打印 URL，不自动启动浏览器
- `-h, --help`：显示帮助信息

## h2 drove worker

由 Drove 派生的 Worker ACP 会话在任务执行期间调用的内部协议与零 RPC 预检子命令组。

```text
Usage: h2 drove worker [OPTIONS] <COMMAND>
```

**子命令**：
- `context`：从守护进程打印当前 Worker 与活跃 attempt 的上下文信息
- `inbox`：拉取并清空发给当前 Worker attempt 的未读便笺
- `ask`：向协调器发起阻塞式提问并等待打印回复
- `note`：向协调器发送非阻塞的进度汇报便笺
- `read`：读取前置依赖任务结果、`#contract:<seq>` 契约、验证日志或代码审查补丁片段
- `contract`：在 Run 契约频道上发布或列出共享接口契约
- `check-path`：零 RPC 极速预检目标文件路径是否满足当前 Worker 角色的 `allowedPaths` 写范围
- `guard-hook`：零 RPC `PreToolUse` 钩子，从 stdin 读取工具调用 JSON 并在越界编辑时返回退出码 `2`
- `patch-init`：在修改 1..N 个外部/多仓目录前幂等记录 `git write-tree` 或目录基线
- `patch-export`：跨已初始化/指定仓库（或 `--stdin` / `--from-file`）导出统一 Diff 到当前 attempt 的 `.patch` 槽位
- `done`：向 Drove 守护进程门禁提交任务完成结果或显式失败报告

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 drove worker ask

Worker 向协调器发起阻塞提问并等待返回决策结果。

```text
Usage: h2 drove worker ask [OPTIONS] <QUESTION>
```

**参数**：
- `<QUESTION>`：要向协调器提出的问题文本

**选项**：
- `--json`：强制以 JSON 格式输出
- `--options <OPTIONS>`：供协调器选择的候选方案列表
- `--recommend <RECOMMEND>`：Worker 推荐的默认选项
- `--why <WHY>`：提问背景与推荐理由说明
- `--timeout <TIMEOUT>`：等待回复的超时秒数（默认 `300`）
- `--attempt <ATTEMPT>`：可选显式 attempt ID（默认使用当前 Worker 活跃的 attempt）
- `-h, --help`：显示帮助信息

## h2 drove worker check-path

零 RPC 快速本地校验目标文件路径是否符合当前 Worker 角色配置的 `allowedPaths` 允许写入范围。

```text
Usage: h2 drove worker check-path [OPTIONS] <PATHS>...
```

**参数**：
- `<PATHS>...`：待检查的一个或多个目标文件路径

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 drove worker context

从守护进程获取并打印当前 Worker 及其活跃 attempt 的任务上下文。

```text
Usage: h2 drove worker context [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 drove worker contract

在当前 Run 的共享契约频道上发布新的接口契约条目（`#contract:<seq>`），或列出已有契约。

```text
Usage: h2 drove worker contract [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--publish`：发布一条新的共享契约记录（省略时为列出契约列表）
- `--channel <CHANNEL>`：契约频道名称（默认 `main`）
- `--key <KEY>`：契约唯一标识名（例如接口或 Schema 名）
- `--summary <SUMMARY>`：契约变更或约定摘要
- `--data <DATA>`：结构化契约内容（JSON 或文本）
- `--attempt <ATTEMPT>`：可选显式 attempt ID
- `-h, --help`：显示帮助信息

## h2 drove worker done

向 Drove 守护进程门禁（verify/review gate）提交当前任务 attempt 的完成状态或显式失败结果。

```text
Usage: h2 drove worker done [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--outcome <OUTCOME>`：提交结果状态（默认 `done`）
- `--summary <SUMMARY>`：本次任务完成或失败的简要总结
- `--reason <REASON>`：失败或中止时的原因说明
- `--data <DATA>`：附带的结构化输出数据
- `--files <FILES>`：涉及变更的关键文件列表
- `--no-retry`：标记失败后不再自动重试
- `--no-changes`：显式声明本任务无需修改任何代码或文件（跳过 `.patch` 门禁要求）
- `--attempt <ATTEMPT>`：可选显式 attempt ID（默认使用当前 Worker 活跃的 attempt）
- `-h, --help`：显示帮助信息

## h2 drove worker guard-hook

零 RPC 的极速 `PreToolUse` 安全钩子：从标准输入读取智能体工具调用 JSON，若检测到越出当前角色写范围的编辑请求则立即返回退出码 `2` 予以拦截。

```text
Usage: h2 drove worker guard-hook [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 drove worker inbox

拉取并消费发送给当前 Worker attempt 的所有未读指导便笺。

```text
Usage: h2 drove worker inbox [OPTIONS]
```

**选项**：
- `--attempt <ATTEMPT>`：可选显式 attempt ID（默认使用当前 Worker 活跃的 attempt）
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 drove worker note

向协调器发送一条非阻塞的阶段进度或状态说明便笺。

```text
Usage: h2 drove worker note [OPTIONS] <TEXT>
```

**参数**：
- `<TEXT>`：便笺正文内容

**选项**：
- `--json`：强制以 JSON 格式输出
- `--subject <SUBJECT>`：可选便笺主题标题
- `--attempt <ATTEMPT>`：可选显式 attempt ID（默认使用当前 Worker 活跃的 attempt）
- `-h, --help`：显示帮助信息

## h2 drove worker patch-export

跨已通过 `patch-init` 记录基线或显式指定的仓库目录（或从 `--stdin` / `--from-file`）导出统一 Diff 至当前 attempt 的 `.patch` 产物槽位。

```text
Usage: h2 drove worker patch-export [OPTIONS] [PATHS]...
```

**参数**：
- `[PATHS]...`：事先未调用 `patch-init` 时可选传入的一个或多个仓库或目录根路径

**选项**：
- `--files <FILES>`：可选逗号分隔的文件过滤列表，限制导出的 Diff 路径范围
- `--json`：强制以 JSON 格式输出
- `--append`：追加写入现有 `<attempt_id>.patch` 而非覆盖（用于合并本地与远端/多仓 Diff）
- `--stdin`：从标准输入读取统一 Diff 文本（例如 `buildlink exec '...' | h2 drove worker patch-export --stdin`）
- `--from-file <PATH>`：从本地文件路径导入统一 Diff 文本（例如从远端主机拉回的补丁文件）
- `--attempt <ATTEMPT>`：可选显式 attempt ID
- `-h, --help`：显示帮助信息

## h2 drove worker patch-init

在修改 1..N 个仓库或目录前幂等记录编辑前 `git write-tree` 或目录快照基线（不触碰 `HEAD` 与 `.git/index`）。

```text
Usage: h2 drove worker patch-init [OPTIONS] [PATHS]...
```

**参数**：
- `[PATHS]...`：目标 Git 仓库或目录根路径（默认取当前 Worker 工作区 `cwd`）

**选项**：
- `--attempt <ATTEMPT>`：可选显式 attempt ID
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 drove worker read

读取前置依赖任务的交付结果、`#contract:<seq>` 共享契约、验证日志或审查补丁切片。

```text
Usage: h2 drove worker read [OPTIONS] <TARGET>
```

**参数**：
- `<TARGET>`：要读取的依赖任务结果（如 `@task:<key>#data`）、契约（`#contract:<seq>`）、日志或补丁标识

**选项**：
- `--json`：强制以 JSON 格式输出
- `--offset <OFFSET>`：读取起始字节/位置偏移（默认 `0`）
- `--limit <LIMIT>`：最大读取长度（默认 `65536`）
- `--grep <GREP>`：按关键词或模式过滤输出内容
- `--path <JSON_PATH>`：读取结构化任务产出或契约数据时的可选 JSON 点号路径选择器（例如 `items.0.path`）
- `--attempt <ATTEMPT>`：可选显式 attempt ID（默认使用当前 Worker 活跃的 attempt）
- `-h, --help`：显示帮助信息

## h2 events

实时订阅 Core 运行时的事实变更事件流（智能体、终端状态变化、Transcript 条目与文档更新；管道输出时每行一条 JSON）。

```text
Usage: h2 events [OPTIONS]
```

**选项**：
- `--agent <AGENT>`：仅监听指定智能体的事件
- `--json`：强制以 JSON 格式输出
- `--terminal <TERMINAL>`：仅监听指定终端的事件
- `--children-of <CHILDREN_OF>`：仅监听指定智能体或终端的子代事件
- `--label <K=V>`：仅监听同时包含这些标签的记录（可重复指定）
- `--doc <NAME>`：按名称订阅文档变更（可重复指定，以 `*` 结尾表示前缀匹配；若仅指定 `--doc` 则只接收文档事件，需同时指定智能体或终端才能兼收两者）
- `--here-only`：跳过远端机器，仅监听当前本机 Core 自身的事件
- `-h, --help`：显示帮助信息

## h2 exec

在本机或指定远端机器上直接执行非智能体普通命令（不经 Shell 包装），精确捕获 stdout、stderr 与退出码。

```text
Usage: h2 exec [OPTIONS] <ARGV>...
```

**参数**：
- `<ARGV>...`：程序与参数列表，按原样直接执行（不经过 Shell 解析）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：在指定远端机器上执行（参见 `h2 machine ls`）
- `--cwd <CWD>`：工作目录（默认 CLI 所在目录；通过 API 调用时为 Core 工作目录；带 `--on` 时为远端家目录）
- `--env <K=V>`：在 Core 环境变量之上叠加的 `key=value`（可重复指定）
- `--timeout <TIMEOUT>`：超时秒数，超时后连同其派生进程一并终止（默认 `60`，最大 `600`）
- `-i, --stdin`：将管道传入 `h2` 的标准输入转发给目标命令
- `-h, --help`：显示帮助信息

## h2 file

在本机或远端机器上安全读取、从标准输入原子写入或精准编辑文本文件。

```text
Usage: h2 file [OPTIONS] <COMMAND>
```

**子命令**：
- `read`：读取文本文件全部内容或指定行范围（`--offset`、`--limit`）
- `write`：将标准输入内容原子写入目标文件，自动创建缺失的父目录
- `edit`：执行唯一精确文本替换（`--old X --new Y`，可重复成对指定，全部成功或全部回滚）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 file edit

对文件执行精确文本替换；每条 `--old` 必须在文件中唯一出现，多组替换满足全成功或全不改的原子性。

```text
Usage: h2 file edit [OPTIONS] --old <OLD> --new <NEW> <PATH>
```

**参数**：
- `<PATH>`：目标文件路径（绝对路径或相对 `--cwd`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：在指定远端机器上执行（参见 `h2 machine ls`）
- `--cwd <CWD>`：相对路径基准目录（默认当前目录；带 `--on` 时为远端家目录）
- `--old <OLD>`：待替换的精确原文，必须在文件中仅出现一次（可重复，按顺序与 `--new` 配对）
- `--new <NEW>`：替换后的新文本
- `-h, --help`：显示帮助信息

## h2 file read

输出文本文件内容，或通过 `--offset` 与 `--limit` 按行分页读取。

```text
Usage: h2 file read [OPTIONS] <PATH>
```

**参数**：
- `<PATH>`：目标文件路径（绝对路径或相对 `--cwd`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：在指定远端机器上执行（参见 `h2 machine ls`）
- `--cwd <CWD>`：相对路径基准目录（默认当前目录；带 `--on` 时为远端家目录）
- `--offset <OFFSET>`：起始行号（从 `1` 开始）
- `--limit <LIMIT>`：最多读取的行数（默认读取全部，上限 `8 MB`）
- `-h, --help`：显示帮助信息

## h2 file write

将通过管道传入标准输入（stdin）的内容写入目标文件，若父目录不存在则自动创建。

```text
Usage: h2 file write [OPTIONS] <PATH>
```

**参数**：
- `<PATH>`：目标文件路径（绝对路径或相对 `--cwd`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：在指定远端机器上执行（参见 `h2 machine ls`）
- `--cwd <CWD>`：相对路径基准目录（默认当前目录；带 `--on` 时为远端家目录）
- `-h, --help`：显示帮助信息

## h2 get

查看单个智能体或终端的完整状态记录（含状态、轮次、收件箱队列、挂起权限、配置项、标签与会话血统等）。

```text
Usage: h2 get [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体或终端（`a7`、`t7`、名称或 `machine/a7`）

**选项**：
- `--compact`：从 JSON 输出中省略体积较大的 `available_commands` 与 `config_options` 完整目录
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 handoff

在无头 ACP 智能体（`a*`）与交互式 PTY 终端（`t*`）之间执行上下文接力（`handoff`）、独立分支分叉（`fork`）、旁路讨论（`side-chat`）或合入回传（`--into` / `send-context`）。

```text
Usage: h2 handoff [OPTIONS] <SOURCE> [ARGV]...
```

**参数**：
- `<SOURCE>`：源智能体或终端（`a1`、`t1`、名称或 `machine/a1`）
- `[ARGV]...`：使用 `--pty` 启动目标或运行自定义 ACP 命令时显式指定的命令与参数

**选项**：
- `--json`：强制以 JSON 格式输出
- `--kind <KIND>`：交接血统类型（默认 `handoff`）：
  - `handoff`：在新智能体或不同 Provider 中延续同一条工作脉络
  - `fork`：从指定轮次/状态分叉，独立探索或重新实现
  - `side-chat`：开启临时旁路讨论，不替代主会话
  - `send-context`：将近期会话上下文直接转发到另一个当前存活的会话
- `--preset <AGENT>`：目标智能体预设/程序（如 `claude`、`codex`、`agy`、`grok`、`opencode`、`zcode`、`trae` 等）
- `--pty`：启动交互式 PTY 终端（`t*`）作为目标，而非无头 ACP（`a*`）
- `--into <TARGET>`：将增量摘要/结论投递到已有的智能体或终端，而非新建节点
- `--from-turn <FROM_TURN>`：包含源会话记录的起始轮次（从 1 开始，闭区间）
- `--to-turn <TO_TURN>`：包含源会话记录的结束轮次（从 1 开始，闭区间）
- `--recent-turns <N>`：仅包含源会话最近 `N` 轮（设置 `--from-turn` 时忽略；`0` 表示全部）
- `--max-bytes <BYTES>`：生成交接上下文包的最大字节预算（默认 `24 KiB`）
- `--prompt <TEXT>`：暂存交接上下文后立即发送的可选首轮指令
- `--note <TEXT>`：写入交接包头部的简短用户备注
- `--cwd <CWD>`：覆盖目标工作目录（默认继承源智能体/终端的 `cwd`）
- `--name <NAME>`：为新派生的目标指定唯一名称
- `--model <MODEL>`：为新派生的 ACP 或 PTY 目标覆盖模型
- `--effort <EFFORT>`：为新派生目标覆盖思考强度（`low`、`medium`、`high`、`xhigh`、`max`）
- `--keep`：标记新派生目标在重启后保持恢复（同 `h2 keep`）
- `--worktree`：当 `--kind fork` 时，自动在独立分支上创建隔离 Git Worktree（携带未提交改动），便于分叉会话自由提交
- `--merge-worktree`：配合 `--into` 合入回传时，指示目标/父智能体将源分叉 Worktree 分支上的代码合入主工作区（不删除 Worktree 与分支）
- `--raw`：跳过语义记忆蒸馏与合入要点压缩，直接发送有界原始轮次内容
- `--wait`：配合 `--prompt` 使用，等待目标完成首轮响应
- `--timeout <TIMEOUT>`：配合 `--wait` 使用的提前返回超时秒数（默认取配置，否则 `180`）
- `--cols <COLS>`：使用 `--pty` 派生终端时的初始列数
- `--rows <ROWS>`：使用 `--pty` 派生终端时的初始行数
- `-h, --help`：显示帮助信息

## h2 im

管理内置原生 IM 机器人桥接（支持飞书 / Lark 扫码一键创建应用与官方 WS 长连接，架构兼容微信 ClawBot、QQ 机器人与 Telegram），支持手机端 Card 2.0 权限审批、提问卡片作答及 `@a1` / `/send` / `/new` 远程会话操控。

```text
Usage: h2 im [OPTIONS] <COMMAND>
```

**子命令**：
- `status`：查看已配置的 IM 机器人账号、长连接在线状态与当前绑定会话
- `add`：添加新的 IM 机器人账号（当前支持：`feishu`）
- `update`：更新已有 IM 机器人账号的配置或密钥凭据
- `rm`：删除指定的 IM 机器人账号及其保存的凭据
- `start`：启动 / 连接指定的 IM 机器人账号
- `stop`：停止 / 断开指定的 IM 机器人账号
- `login`：启动飞书扫码一键创建并注册机器人应用流程
- `login-status`：轮询查询当前扫码创建/登录进度状态
- `login-cancel`：取消正在进行中的扫码注册流程
- `allowlist`：管理发送方安全白名单（`add <sender>`、`rm <sender>`、`clear`）
- `test`：向在线 IM 机器人最近一次活跃的对端会话发送测试消息
- `send`：通过已在线的 Herdr2 IM 机器人（如飞书）向指定聊天/用户或最近活跃对端主动发送消息
- `logs`：查看最近的 IM 桥接诊断日志
- `daemon`：在当前进程中运行独立常驻的 IM 机器人网关守护进程（跨越 Core 重启保持在线）
- `restart`：平滑重启独立常驻的 IM 机器人网关守护进程

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 im add

添加一个新的 IM 机器人账号（当前支持平台：`feishu`）。

```text
Usage: h2 im add [OPTIONS] [PLATFORM]
```

**参数**：
- `[PLATFORM]`：IM 平台类型（当前为 `feishu`）

**选项**：
- `--file <FILE>`：包含配置与密钥负载的 JSON 文件路径（推荐配合 `--consume` 安全传递密钥）
- `--json`：强制以 JSON 格式输出
- `--consume`：读取 `--file` 后立即删除该临时文件
- `--name <NAME>`：机器人账号显示名称
- `--app-id <APP_ID>`：应用 `App ID`
- `--app-secret <APP_SECRET>`：应用 `App Secret`（落盘至 `0600` `<state>/secrets/im.json`）
- `--bot-token <BOT_TOKEN>`：可选机器人 Token
- `--domain <DOMAIN>`：可选服务域名覆盖（如飞书/Lark 国际版域名）
- `--proxy <PROXY>`：可选网络代理地址
- `--mode <acp|cli>`：默认执行平面模式：`acp`（无头结构化智能体）或 `cli`（交互式 PTY 智能体）
- `--cli-output-mode <auto|transcript|clean|raw>`：CLI（PTY）会话输出渲染模式：`auto`、`transcript`、`clean` 或 `raw`
- `--preset <PRESET>`：默认启动的智能体预设（如 `claude`、`codex`、`agy`、`grok` 等）
- `--machine <MACHINE>`：默认投递到的远端机器名称
- `--model <MODEL>`：默认模型覆盖
- `--effort <EFFORT>`：默认思考强度覆盖
- `--cwd <CWD>`：新建会话的默认工作目录
- `--no-start`：仅保存账号配置，暂不立即建立长连接
- `--on <MACHINE>`：指定操作的目标远端机器
- `-h, --help`：显示帮助信息

## h2 im allowlist

管理指定 IM 机器人账号的发送方访问白名单。

```text
Usage: h2 im allowlist [OPTIONS] <ID> <ACTION> [SENDER_ID]
```

**参数**：
- `<ID>`：IM 机器人账号 ID（如 `feishu`）
- `<ACTION>`：白名单操作类型：`add`（添加发送方）、`rm`（移除发送方）或 `clear`（清空列表）
- `[SENDER_ID]`：`add` 或 `rm` 时指定的发送方用户标识（如飞书 `open_id`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im daemon

在当前进程中运行独立常驻的 IM 机器人网关守护进程（监听独立 `im-daemon.sock`，通过 `CoreMux` 直连各执行核，跨越 `h2` Core 重启保持 WebSocket 长连接与在途会话不断连）。

```text
Usage: h2 im daemon [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 im login

启动飞书一键扫码创建并绑定自建机器人应用的向导流程。

```text
Usage: h2 im login [OPTIONS] <ID>
```

**参数**：
- `<ID>`：IM 机器人账号 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--no-wait`：在后台发起扫码流程并立即返回二维码信息，不阻塞等待扫码完成
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im login-cancel

取消指定 IM 机器人账号正在进行的扫码注册流程。

```text
Usage: h2 im login-cancel [OPTIONS] <ID>
```

**参数**：
- `<ID>`：IM 机器人账号 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im login-status

查询指定 IM 机器人账号当前的二维码扫描与应用创建状态。

```text
Usage: h2 im login-status [OPTIONS] <ID>
```

**参数**：
- `<ID>`：IM 机器人账号 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im logs

查看最近的 IM 机器人长连接与消息桥接诊断日志。

```text
Usage: h2 im logs [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--lines <LINES>`：返回的尾部日志行数（默认 `50`）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im restart

平滑重启独立常驻的 IM 机器人网关守护进程（自动根据 `im.inflight.json` 恢复在途流式卡片）。

```text
Usage: h2 im restart [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 im rm

删除指定的 IM 机器人账号配置及其加密存储的密钥凭据。

```text
Usage: h2 im rm [OPTIONS] <ID>
```

**参数**：
- `<ID>`：IM 机器人账号 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im send

通过已在线的 Herdr2 IM 机器人（如飞书）向指定聊天/用户或最近活跃对端发送消息（在无本地 IM 账号的 WSL2 / 远程 SSH 执行核上会自动经 `CoreMux` `$/im_uplink` 直通宿主 IM 守护进程发送）。

```text
Usage: h2 im send [OPTIONS] [TEXT]
```

**参数**：
- `[TEXT]`：消息文本（传 `-` 或通过管道传入 stdin，或使用 `--text-file`）

**选项**：
- `-a, --account <ACCOUNT>`：IM 机器人账号 ID（如 `feishu`；默认自动选用在线机器人，优先飞书）
- `--json`：强制以 JSON 格式输出
- `--to <TO>`：目标会话/对端 ID（如飞书 `oc_...` `chat_id` 或 `ou_...` `open_id`；默认发往最近活跃对端）
- `--text-file <FILE>`：从 UTF-8 文件读取消息正文而非命令行内联参数
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im start

启动并建立指定 IM 机器人账号的长连接。

```text
Usage: h2 im start [OPTIONS] <ID>
```

**参数**：
- `<ID>`：IM 机器人账号 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im status

显示所有已配置 IM 机器人账号、WebSocket 连接状态以及当前绑定的智能体/终端会话映射。

```text
Usage: h2 im status [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im stop

停止并断开指定 IM 机器人账号的长连接。

```text
Usage: h2 im stop [OPTIONS] <ID>
```

**参数**：
- `<ID>`：IM 机器人账号 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im test

向已在线 IM 机器人最近一次交互的对端聊天发送一条连通性测试消息。

```text
Usage: h2 im test [OPTIONS] <ID>
```

**参数**：
- `<ID>`：IM 机器人账号 ID

**选项**：
- `--json`：强制以 JSON 格式输出
- `--text <TEXT>`：可选自定义测试消息文本
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 im update

更新已存在 IM 机器人账号的运行参数或应用密钥凭据。

```text
Usage: h2 im update [OPTIONS] <ID>
```

**参数**：
- `<ID>`：账号 ID（如 `feishu`）

**选项**：
- `--file <FILE>`：包含更新字段的 JSON 文件路径
- `--json`：强制以 JSON 格式输出
- `--consume`：读取 `--file` 后立即删除该临时文件
- `--name <NAME>`：更新显示名称
- `--app-id <APP_ID>`：更新 `App ID`
- `--app-secret <APP_SECRET>`：更新 `App Secret`
- `--bot-token <BOT_TOKEN>`：更新机器人 Token
- `--domain <DOMAIN>`：更新域名配置
- `--proxy <PROXY>`：更新网络代理地址
- `--mode <acp|cli>`：更新执行平面模式（`acp` 或 `cli`）
- `--cli-output-mode <auto|transcript|clean|raw>`：更新 CLI（PTY）输出渲染模式
- `--preset <PRESET>`：更新默认智能体预设
- `--machine <MACHINE>`：更新默认远端机器
- `--model <MODEL>`：更新默认模型
- `--effort <EFFORT>`：更新默认思考强度
- `--cwd <CWD>`：更新默认工作目录
- `--reconnect`：保存更新后立即断开重连以使新配置生效
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 inbox

查看、编辑、删除或立即发送排队在 ACP 智能体串行收件箱中的待执行提示词。

```text
Usage: h2 inbox [OPTIONS] <COMMAND>
```

**子命令**：
- `ls`：列出智能体收件箱中排队等待执行的提示词
- `edit`：在排队提示词尚未开始执行前修改其文本内容
- `rm`：移除尚未开始执行的排队提示词
- `send`：必要时打断当前活跃轮次，并立即发送指定的排队提示词
- `resume`：将跨重启/重连保留的暂停提示词重新入队并恢复投递
- `clear-paused`：丢弃跨重启/重连保留的暂停提示词

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 inbox clear-paused

丢弃在守护进程重启或系统重启后被暂停保留的收件箱提示词。

```text
Usage: h2 inbox clear-paused [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体地址（`a7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 inbox edit

修改 ACP 收件箱中某条尚未开始执行的排队提示词内容。

```text
Usage: h2 inbox edit [OPTIONS] <AGENT> <ID> <TEXT>
```

**参数**：
- `<AGENT>`：目标智能体地址（`a7`、名称或 `machine/a7`）
- `<ID>`：排队条目 ID（可通过 `h2 get` 的 `inbox[].id` 或 `h2 inbox ls` 查看）
- `<TEXT>`：替换后的新提示词文本

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 inbox ls

列出指定 ACP 智能体收件箱中当前排队等待执行的提示词列表。

```text
Usage: h2 inbox ls [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体地址（`a7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 inbox resume

将在守护进程或系统重启期间暂停保留的收件箱提示词重新入队并恢复投递。

```text
Usage: h2 inbox resume [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体地址（`a7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 inbox rm

在排队提示词尚未进入执行前将其从 ACP 收件箱中移除。

```text
Usage: h2 inbox rm [OPTIONS] <AGENT> <ID>
```

**参数**：
- `<AGENT>`：目标智能体地址（`a7`、名称或 `machine/a7`）
- `<ID>`：排队条目 ID（来自 `h2 get` 的 `inbox[].id`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 inbox send

如有需要则中断当前正在执行的轮次，并立刻将指定的排队提示词提至队首发送。

```text
Usage: h2 inbox send [OPTIONS] <AGENT> <ID>
```

**参数**：
- `<AGENT>`：目标智能体地址（`a7`、名称或 `machine/a7`）
- `<ID>`：排队条目 ID（来自 `h2 get` 的 `inbox[].id`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 interrupt

向 ACP 智能体发送 `session/cancel`（或向 PTY 终端发送 `Esc` / `Ctrl-C` 中断控制）以在干净边界停止当前轮次。

```text
Usage: h2 interrupt [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体或终端（`a7`、`t7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--timeout <TIMEOUT>`：等待取消生效的超时秒数（默认 `10`）
- `-h, --help`：显示帮助信息

## h2 keep

设置存活智能体或终端在崩溃或计划重启后是否自动恢复（ACP 走 `session/load`，传入 `--off` 关闭保活）。

```text
Usage: h2 keep [OPTIONS] <AGENT>
```

**参数**：
- `<AGENT>`：目标智能体或终端（`a7`、`t7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--off`：关闭崩溃或重启后的自动恢复标记
- `-h, --help`：显示帮助信息

## h2 keys

向存活的交互式 PTY 终端发送命名按键或组合键序列。

```text
Usage: h2 keys [OPTIONS] <TERMINAL> <KEYS>...
```

**参数**：
- `<TERMINAL>`：目标终端地址（`t7`、名称或 `machine/t7`）
- `<KEYS>...`：按键名称序列，例如 `enter`、`esc`、`tab`、`up`、`ctrl+c`、`alt+x`、`f5`、`a` 等

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 kill

结束指定的 ACP 智能体或 PTY 终端进程（先发送 HUP/优雅终止信号，再按需升级强杀）。

```text
Usage: h2 kill [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体或终端（`a7`、`t7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 label

为智能体或终端设置或移除自定义键值标签（`key=value` 设置，`key=` 移除对应键）。

```text
Usage: h2 label [OPTIONS] <AGENT> <K=V>...
```

**参数**：
- `<AGENT>`：目标智能体或终端（`a7`、`t7`、名称或 `machine/a7`）
- `<K=V>...`：要设置的标签对 `key=value`；`key=` 表示清除该标签

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 ls

列出当前存活的 ACP 智能体与工作区终端（以及已连接远端机器上的节点）。

```text
Usage: h2 ls [OPTIONS]
```

**选项**：
- `--all`：同时包含已结束的智能体与终端记录
- `--json`：强制以 JSON 格式输出
- `--label <K=V>`：仅显示同时包含这些标签的记录（可重复指定）
- `--here-only`：跳过远端机器，仅列出当前本机 Core 自身的智能体与终端
- `-h, --help`：显示帮助信息

## h2 machine

管理通过 SSH 或自定义 `--via` 传输命令接入的远端联邦机器。

```text
Usage: h2 machine [OPTIONS] <COMMAND>
```

**子命令**：
- `add`：添加一台通过 SSH 或 `--via` 连接的远端机器（如 `h2 machine add vps`）
- `ls`：列出本地已添加的所有远端机器及连接状态
- `login`：当远端提示需要重新认证（密码或验证码）时重新登录；Windows 上在 SSH 密钥就绪后重新建立连接
- `update`：将本机当前 `h2` 二进制同步到远端并平滑重启远端 `h2`
- `rename`：在本地为远端机器重命名
- `rm`：移除本地对远端机器的记录（不会终止远端正在运行的智能体）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 machine add

添加一台可通过 SSH 或自定义通道访问的远端机器，接入后即可使用 `--on <name>` 与 `<name>/a7` 地址跨机调度。

```text
Usage: h2 machine add [OPTIONS] [TARGET]
```

**参数**：
- `[TARGET]`：SSH 连接目标，例如 `vps`、`can@10.0.0.7`、`can@10.0.0.7:2222` 或 `~/.ssh/config` 中定义的 Host

**选项**：
- `--json`：强制以 JSON 格式输出
- `--via <COMMAND>`：使用自定义命令替代默认 `ssh` 连接；该命令需像 `ssh` 一样接受远端 Shell 命令作为最后一个参数（如 `ssh -p 2222 -i key user@ip` 或 `fly ssh console -a app --pty=false -C`）
- `--temp`：将其标记为临时机器（如单次任务沙箱），便于客户端与长期机器区分显示；移除方式同样使用 `h2 machine rm`
- `--install`：当远端未安装 `h2` 或版本过旧时，自动将本机 `h2` 复制过去而不交互询问
- `--name <NAME>`：该机器在本机的简称（默认取目标主机名）
- `--session <SESSION>`：指定连接远端的 `h2` 会话名（默认使用远端默认会话）
- `-h, --help`：显示帮助信息

## h2 machine login

当远端机器提示需要再次输入密码、二次验证码或重新握手时执行登录重连（Windows 下在 SSH 密钥配置生效后用于重新拉起连接）。

```text
Usage: h2 machine login [OPTIONS] <MACHINE>
```

**参数**：
- `<MACHINE>`：远端机器名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 machine ls

列出当前已添加的所有远端机器及其在线/鉴权状态。

```text
Usage: h2 machine ls [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 machine rename

修改本地保存的远端机器简称。注意：改名后，使用旧名称前缀的地址将不再生效。

```text
Usage: h2 machine rename [OPTIONS] <MACHINE> <NEW_NAME>
```

**参数**：
- `<MACHINE>`：远端机器当前的名称
- `<NEW_NAME>`：新的机器名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 machine rm

从本地移除指定远端机器的连接配置（不会影响远端机器上正在运行的智能体进程）。

```text
Usage: h2 machine rm [OPTIONS] <MACHINE>
```

**参数**：
- `<MACHINE>`：远端机器名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 machine update

将本机的 `h2` 二进制部署到指定远端机器并平滑重启远端 Core 守护进程。

```text
Usage: h2 machine update [OPTIONS] <MACHINE>
```

**参数**：
- `<MACHINE>`：远端机器名称

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 mcp

启动 Herdr2 内置的 stdio MCP 服务器（供 ACP 子智能体自动注入或由外部编码 CLI 手动挂载，默认 `default` 模式暴露 `h2_run`、`h2_send`、`h2_wait`、`h2_read`、`h2_ls`、`h2_approve`、`h2_deny`、`h2_handoff`、`h2_pair`、`h2_cron` 等工具；`drove-worker` 模式仅暴露 `drove_finish`、`drove_ask`、`drove_context` 三个精简工具）。

```text
Usage: h2 mcp [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--profile <PROFILE>`：选择暴露的工具集配置档（`default` 或 `drove-worker`）
- `-h, --help`：显示帮助信息

## h2 pair

管理 1 对 1 主从双 Agent 结对协同（Pair Mode）：为交互式 CLI 主会话（`t*`）或 ACP 主会话（`a*`）绑定专属无头 ACP 副手（`a*`，默认）或后台 PTY CLI 副手（`t*`，`--kind cli` / `--cli`）及可选独立只读审查员（`--reviewer`），副手始终在独立 Worktree（或 AOSP Harness 多仓工作树）中编码，固定候选提交后于一次性洁净检出独立实跑 `--verify`，支持分工建议（`plan`）、只读调查（`explore`）、已读增量复核（`inspect`）、任务计量（`stats`）、主会话接管重验（`takeover` / `verify`）、显式确认合入（`merge`）与回滚预览（`rollback --dry-run`）。

```text
Usage: h2 pair [OPTIONS] <COMMAND>
```

**子命令**：
- `config`：读取全局与各工作区默认的 Pair Mode 配置
- `config-set`：更新全局或指定工作区的默认 Pair 副手与审查员配置（`pair.json`）
- `bind`：为指定主 CLI（`t*`）或 ACP（`a*`）会话绑定副手与可选审查员（默认立即派生副手进程，传入 `--lazy` 延迟到首次派发）
- `unbind`：解除主会话与配对副手的绑定关系（可选 `--keep-sub` 保留副手进程与目录直至退出）
- `status`（别名 `get`）：查看指定主会话的配对副手/审查员状态、活跃任务（`--compact`）与近期派发历史
- `plan`：按风险级别与验证条件建议直接修改、调查、委派实现、独立审查或接管（不发起派单）
- `stats`：按保留任务汇总尝试次数、各角色用量覆盖率、已知费用与验证结果
- `result`：按分区读取当前绑定保留的某次派单详情（摘要/验证日志/审查/文件/外部证据），无需重跑任务
- `ls`（别名 `list`）：列出当前所有活跃的 1v1 结对绑定及默认 Pair Mode 配置
- `explore`：使用独立只读沙盒 ACP 进程调查主工作区基线（要求目标机支持 Linux `bwrap` 与沙盒）
- `dispatch`：将具体子任务派发给配对副手，固定候选后运行独立验证与可选审查（支持 `--compact`）
- `steer`：向正在执行中的配对副手发送轮中纠偏指导
- `inspect`：查看自上次记录已读以来的增量候选变更（仅记录阅读回执，不代表批准或合入）
- `diff`：审阅最近一次或指定派单的已固定候选 Diff、本轮增量（`--attempt`）、实时工作区（`--live`）或外部仓库补丁（`--external-repo`）
- `takeover`：在原隔离工作区中由主会话接管失败或被拒绝的派发（保留空闲副手与审查员进程）
- `verify`：主会话接管修改后在临时洁净检出中重新运行验收（通过后仍需显式 `merge`）
- `merge`：通过快进或应用快照增量接受待审候选提交
- `merged`：由主会话在手动解决冲突并验证后登记目标分支上的实际落地提交
- `reject`：将待审候选退回保留的隔离工作区供下一轮继续返工（不丢弃已有修改）
- `rollback`：预览（`--dry-run`）并丢弃未合入修改、撤销快照增量或回退独立提交
- `reset`：终止当前存活的配对副手并清空其上下文，同时保持结对绑定关系
- `patch`：由副手调用的按派单零 RPC 多仓/外部 `.patch` 记录与范围导出工具

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 pair bind

为主 CLI（`t*`）或 ACP（`a*`）会话绑定一个专属副手（默认无头 ACP `a*`，或通过 `--kind cli` / `--cli` 绑定后台 PTY CLI `t*`；默认立即启动并嵌套挂载在主会话下，传入 `--lazy` 则推迟到首次 `dispatch` 时启动）。

```text
Usage: h2 pair bind [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认自动取当前 `$H2_AGENT_ID` / `$H2_TERMINAL_ID`）
- `--agent <AGENT>`：副手预设（`codex`、`claude`、`agy`、`cursor`、`grok`、`qwen`、`zcode`、`trae` 等）或自定义命令规格；省略则使用默认配置
- `--kind <KIND>`：副手执行平面：`acp`（默认，无头 ACP 会话 `a*`）或 `cli`（后台 PTY CLI 会话 `t*`）
- `--cli`：`--kind cli` 的简写（绑定后台 PTY CLI 副手）
- `--arg <ARGV>`：当 `kind` 为 `cli` 时使用的自定义 CLI 命令/参数（可重复传入）
- `--clear-args`：清除已绑定的自定义 CLI 命令/参数
- `--model <MODEL>`：可选的模型覆盖
- `--effort <EFFORT>`：可选的思考强度覆盖（`low`、`medium`、`high`、`xhigh`）
- `--fast <FAST>`：对支持的适配器（如 Codex）开启或关闭快速执行模式（`true` 或 `false`）
- `--permissions <PERMISSIONS>`：ACP 权限策略（默认为 `approve-all`；可选：`approve-all`、`approve-reads`、`deny-all`、`ask`）
- `--sandbox <SANDBOX>`：是否在 Herdr2 跨平台操作系统沙盒中运行副手（默认 `true`）
- `--auto-checkpoint <AUTO_CHECKPOINT>`：旧版快照兼容偏好项（Worktree 隔离现已始终启用）
- `--auto-sync-context <AUTO_SYNC_CONTEXT>`：是否在首次派发时自动将主会话近期上下文蒸馏同步给副手（默认 `true`）
- `--timeout <TIMEOUT>`：单次派发等待的默认超时秒数
- `--verify-timeout <VERIFY_TIMEOUT>`：独立 `--verify` 执行的默认超时秒数（默认 `200`；`0` 表示禁用硬上限）
- `--idle-ttl <IDLE_TTL>`：配对副手与审查员空闲多少秒后可自动休眠（`0` 表示禁用空闲休眠）
- `--system-prompt <SYSTEM_PROMPT>`：附加给副手的可选系统提示词
- `--reviewer-access <REVIEWER_ACCESS>`：审查员访问策略：`prompt`（默认，只读提示约束与本地轮后变更检查）或 `restricted`（要求 ACP + Linux `bwrap`，仅批准读取类权限并将主仓与隔离工作区只读挂载）
- `--reviewer <AGENT>`：启用独立只读审查员智能体（指定 ACP 预设）
- `--reviewer-enabled <REVIEWER_ENABLED>`：启用或停用审查员（`true` 或 `false`；彻底移除请用 `--no-reviewer`）
- `--no-reviewer`：停用并移除已绑定的审查员
- `--reviewer-kind <REVIEWER_KIND>`：审查员执行平面：`acp`（默认）或 `cli`
- `--reviewer-cli`：`--reviewer-kind cli` 的简写
- `--reviewer-arg <ARG>`：审查员自定义 CLI 命令/参数（可重复传入）
- `--clear-reviewer-args`：清除审查员的自定义 CLI 命令/参数
- `--reviewer-model <REVIEWER_MODEL>`：审查员模型覆盖
- `--reviewer-effort <REVIEWER_EFFORT>`：审查员思考强度（`low`、`medium`、`high`、`xhigh`、`max`）
- `--reviewer-fast <REVIEWER_FAST>`：开启或关闭审查员快速模式（`true` 或 `false`）
- `--review-rounds <N>`（别名 `--reviewer-max-rounds`）：单个子任务的最大审查轮数（`1..=5`，默认 `2`）
- `--cwd <CWD>`：可选的工作目录覆盖
- `--lazy`：推迟到首次 `dispatch` 时再派生副手进程，而非绑定时立即分配会话
- `--spawn-reviewer`：绑定时立即预热启动已配置的审查员会话，无需等到首轮审查
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair config

读取全局及各工作区覆盖的默认 Pair Mode 配置（`~/.config/herdr2/pair.json`）。

```text
Usage: h2 pair config [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair config-set

更新全局或指定工作区的 Pair Mode 默认副手配置（`pair.json`）。

```text
Usage: h2 pair config-set [OPTIONS]
```

**选项**：
- `--agent <AGENT>`：默认副手预设（`codex`、`claude`、`agy`、`cursor`、`grok`、`qwen` 等）
- `--json`：强制以 JSON 格式输出
- `--kind <KIND>`：默认副手执行平面：`acp`（默认，无头 ACP 会话 `a*`）或 `cli`（后台 PTY CLI 会话 `t*`）
- `--cli`：`--kind cli` 的简写（默认使用后台 PTY CLI 副手）
- `--arg <ARGV>`：当 `kind` 为 `cli` 时使用的自定义 CLI 命令/参数（可重复传入）
- `--clear-args`：清除已配置的自定义 CLI 命令/参数
- `--model <MODEL>`：默认模型覆盖
- `--effort <EFFORT>`：默认思考强度（`low`、`medium`、`high`、`xhigh`）
- `--fast <FAST>`：开启或关闭快速执行模式（`true` 或 `false`）
- `--permissions <PERMISSIONS>`：默认 ACP 权限策略（`approve-all`、`approve-reads`、`ask`、`deny-all`）
- `--sandbox <SANDBOX>`：开启或关闭配对副手的 OS 进程沙盒（`true` 或 `false`）
- `--auto-checkpoint <AUTO_CHECKPOINT>`：旧版快照兼容偏好项（Worktree 隔离现已始终启用）
- `--auto-sync-context <AUTO_SYNC_CONTEXT>`：开启或关闭首轮主→从精炼上下文同步（`true` 或 `false`）
- `--timeout <TIMEOUT>`：单次派发默认等待超时秒数
- `--verify-timeout <VERIFY_TIMEOUT>`：独立 `--verify` 执行默认超时秒数（默认 `200`；`0` 禁用硬上限）
- `--idle-ttl <IDLE_TTL>`：空闲自动休眠秒数（`0` 表示禁用休眠）
- `--auto-bind <AUTO_BIND>`：是否在新建主会话时自动绑定默认副手（`true` 或 `false`）
- `--reviewer-access <REVIEWER_ACCESS>`：默认审查员访问策略（`prompt` 或 `restricted`）
- `--reviewer <AGENT>`：启用默认独立审查员智能体（ACP 预设）
- `--reviewer-enabled <REVIEWER_ENABLED>`：启用或停用默认审查员（`true` 或 `false`）
- `--no-reviewer`：停用并移除默认审查员配置
- `--reviewer-kind <REVIEWER_KIND>`：审查员执行平面（`acp` 或 `cli`）
- `--reviewer-cli`：`--reviewer-kind cli` 的简写
- `--reviewer-arg <ARG>`：审查员自定义 CLI 命令/参数（可重复传入）
- `--clear-reviewer-args`：清除审查员自定义 CLI 命令/参数
- `--reviewer-model <REVIEWER_MODEL>`：审查员模型覆盖
- `--reviewer-effort <REVIEWER_EFFORT>`：审查员思考强度（`low`、`medium`、`high`、`xhigh`、`max`）
- `--reviewer-fast <REVIEWER_FAST>`：审查员快速执行模式（`true` 或 `false`）
- `--review-rounds <N>`（别名 `--reviewer-max-rounds`）：单个子任务的最大审查轮数（`1..=5`，默认 `2`）
- `--workspace <DIR>`：将该副手配置保存为指定工作区 `<DIR>` 的专属覆盖，而非修改全局默认
- `--clear-workspace <DIR>`：清除指定工作区 `<DIR>` 的专属副手覆盖配置
- `--clear-default`：清除已配置的全局默认副手
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair diff

审阅最近一次或指定派单的已固定候选 Diff，或通过 `--live` 读取活跃隔离工作区的当前修改。

```text
Usage: h2 pair diff [OPTIONS]
```

**选项**：
- `--attempt`：仅展示本轮副手相对于本轮起始树的修改增量
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--dispatch-id <DISPATCH_ID>`：指定派发记录 ID（`dp_...`；默认取最近一次派发）
- `--live`：读取活跃隔离 Worktree 中当前的已暂存、未暂存与未跟踪修改
- `--external-repo <EXTERNAL_REPO>`：仅读取指定外部仓库名已保存的审查补丁
- `--path <PATH>`：仅过滤查看指定相对文件路径的统一 Diff
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair dispatch

将具体编码、测试或排障子任务委派给配对副手在独立 Worktree 中执行，固定候选后运行独立验证与可选审查。

```text
Usage: h2 pair dispatch [OPTIONS] [TASK]
```

**参数**：
- `[TASK]`：交由副手执行的具体任务说明（省略或搭配 `--stdin` 传 `-` 可从标准输入读取）

**选项**：
- `--compact`：返回精简摘要，省去副手长回复、完整补丁与验证日志（后续按 ID 调用 `pair diff` 与 `pair result` 查看详情）
- `--json`：强制以 JSON 格式输出
- `--stdin`：从标准输入读取多行任务说明（非常适合配合 `<<'EOF'` heredoc 使用）
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--title <TITLE>`：用于历史记录与界面展示的简短任务标题
- `--files <FILES>`：重点关注的目标文件路径（逗号分隔或重复传入）
- `--acceptance <ACCEPTANCE>`：本次委派任务的验收标准
- `--constraints <CONSTRAINTS>`：护栏边界或禁止触碰的范围约束
- `--check <CHECK>`：提交最终 `--verify` 前可供副手运行的轻量级语法/类型快速自检命令
- `--verify <VERIFY>`：副手完成本轮后由守护进程在一次性临时检出中独立运行的验证命令（如 `cargo test --lib` 或 `harness:check`）
- `--sync-context <SYNC_CONTEXT>`：强制开启或跳过首轮主→从上下文同步（`true` 或 `false`）
- `--strict-files`：要求传入相对 `--files` 路径，并在验证前仅回退本轮超出范围的修改（保留前序轮次成果）
- `--auto-fix <AUTO_FIX>`：当 `--verify` 失败时开启或关闭 1 轮自动修复重试（默认开启：`true` 或 `false`）
- `--no-wait`：投递后立即返回，不阻塞等待副手本轮结束
- `--new-task`：保存未完成修改并为无关新任务原地刷新隔离工作区（需先处理完已有 `pending` 候选）
- `--review <auto|force|skip>`：本次派发的独立审查策略：`auto`（默认，验证通过且有本地文件改动时执行）、`force`（即使无本地文件改动也强制审查，如外部仓补丁）或 `skip`（低风险机械切片跳过审查）
- `--timeout <TIMEOUT>`：等待本次派发完成的超时秒数
- `--verify-timeout <VERIFY_TIMEOUT>`：本次派发独立 `--verify` 执行超时秒数（默认 `200`；`0` 禁用硬上限）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair explore

派生全新的只读沙盒 ACP 进程对主工作区基线执行独立源码调查，返回摘要、调用链、文件行号引用与未决问题（要求目标主机支持 Linux `bwrap` 且开启沙盒）。

```text
Usage: h2 pair explore [OPTIONS] <TASK>
```

**参数**：
- `<TASK>`：交给调查员的具体问题说明

**选项**：
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（默认当前会话）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 pair inspect

查看最新未合入候选自上次记录已读以来的增量变更，或记录候选阅读回执（仅缩小后续返工复核范围，不会自动批准或合入）。

```text
Usage: h2 pair inspect [OPTIONS] --id <DISPATCH_ID>
```

**选项**：
- `--id <DISPATCH_ID>`：最新派发记录 ID（必填）
- `--json`：强制以 JSON 格式输出
- `--candidate <CANDIDATE>`：记录已审阅该精确候选提交 SHA
- `--evidence-digest <EVIDENCE_DIGEST>`：存在外部仓库补丁时，配合 `--candidate` 必填的外部证据摘要
- `--main <MAIN>`：主智能体或终端（默认当前会话）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 pair ls

列出当前所有活跃的 1v1 主从结对绑定以及默认 Pair Mode 配置（命令别名：`h2 pair list`）。

```text
Usage: h2 pair ls [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair merge

通过快进提交或将快照增量写回工作树，显式确认并合入待审候选（保留无关的本地改动）。

```text
Usage: h2 pair merge [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--dispatch-id <DISPATCH_ID>`：指定派发 ID（`dp_...`；默认取最新 `pending` 候选）
- `--candidate <CANDIDATE>`：显式指定的候选提交 SHA 或 AOSP Harness 清单摘要（必须与该派单已固定的候选一致）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair merged

仅限主会话调用：在手动解决冲突并完成验证后，登记目标分支上代表该已集成工作的真实提交 SHA。

```text
Usage: h2 pair merged [OPTIONS] --commit <COMMIT>
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--dispatch-id <DISPATCH_ID>`：指定派发 ID（`dp_...`；默认取最新 `pending` 候选）
- `--commit <COMMIT>`：目标分支上代表已集成成果的实际 Commit SHA（必填）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair patch

由副手调用的按派单 `.patch` 记录与范围导出工具（零 RPC 本地 Git 辅助命令，用于外部仓库补丁导入）。

```text
Usage: h2 pair patch [OPTIONS] <COMMAND>
```

**子命令**：
- `record`：在不触碰 `HEAD` 与 `.git/index` 的前提下幂等记录编辑前 Git 工作树快照至 `<dispatch_id>.ledger.tsv`
- `export`：将增量统一 Diff（支持 `--files` 过滤或 `--source` 外部导入）导出至 `<temp>/herdr2-pair-diffs/<id>.patch`

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 pair patch export

将增量统一 Diff（或来自远端/外部仓库的 Diff 文本）导出至 `<temp>/herdr2-pair-diffs/<id>.patch`。

```text
Usage: h2 pair patch export [OPTIONS]
```

**选项**：
- `--id <ID>`：派发 ID（`dp_...`；默认读取 `$H2_PAIR_DISPATCH_ID`）
- `--json`：强制以 JSON 格式输出
- `--repo <DIR>`：附加的 Git 仓库目录（可重复传入；默认使用账本记录的仓库）
- `--files <FILES>`：仅包含本副手修改的文件列表（逗号分隔或重复传入，排除无关并发改动）
- `--source <SOURCE>`：配合 `--stdin` 或 `--from-file` 使用的外部仓库标识（每个外部仓库使用唯一标识）
- `--append`：追加写入现有 `<id>.patch`（用于合并多个外部仓库补丁批次）
- `--stdin`：从标准输入读取原始统一 Diff 文本（例如通过 `buildlink exec` 或 `ssh` 管道传入）
- `--from-file <PATH>`：从本地文件导入原始统一 Diff 文本
- `--keep-ledger`：导出后在磁盘保留 `<id>.ledger.tsv`（现已为默认行为，保留选项兼容）
- `-h, --help`：显示帮助信息

## h2 pair patch record

在不触碰 `HEAD` 或 `.git/index` 的前提下，幂等记录一个或多个 Git 工作树的编辑前基线至 `<dispatch_id>.ledger.tsv`。

```text
Usage: h2 pair patch record [OPTIONS] [REPOS]...
```

**参数**：
- `[REPOS]...`：要记录的 Git 仓库目录列表（默认为 `.`）

**选项**：
- `--id <ID>`：派发 ID（`dp_...`；默认读取 `$H2_PAIR_DISPATCH_ID`）
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 pair plan

根据绑定状态、风险级别与验证条件建议直接处理、范围调查、委派实现、启用独立审查或主会话接管（只读评估，不会发起派单）。

```text
Usage: h2 pair plan [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--risk <RISK>`：评估风险级别：`low`（单文件局部微改）、`normal`、`high`（信任边界/并发/一致性变更）或 `unknown`（默认，建议先探索范围）
- `--files <FILES>`：用于估计范围与风险的文件路径（逗号分隔）
- `--verify <VERIFY>`：拟使用的验证命令（仅做评估，不会执行）
- `--new-task`：按无关新任务评估，不继承当前返工上下文
- `--main <MAIN>`：主智能体或终端（默认当前会话）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 pair reject

仅限主会话调用：将待审候选退回给副手在原隔离工作区继续返工修改（不丢弃已有改动）。

```text
Usage: h2 pair reject [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--dispatch-id <DISPATCH_ID>`：指定派发 ID（`dp_...`；默认取最新 `pending` 候选）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair reset

终止当前存活的配对副手进程并清空其对话上下文，同时保留绑定配置（下次 `dispatch` 自动拉起全新副手会话）。

```text
Usage: h2 pair reset [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair result

按分区读取当前绑定保留的某次派单记录详情，无需重跑任务（非常适合配合 `--compact` 按需补读日志与审查意见）。

```text
Usage: h2 pair result [OPTIONS] --id <DISPATCH_ID>
```

**选项**：
- `--id <DISPATCH_ID>`：当前绑定内的精确派发 ID（必填）
- `--json`：强制以 JSON 格式输出
- `--section <SECTION>`：选择读取的分区：`summary`（默认摘要）、`verify`（验证日志）、`review`（审查意见）、`files`（文件与越界统计）或 `evidence`（外部仓库补丁证据）
- `--main <MAIN>`：主智能体或终端（默认当前会话）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 pair rollback

丢弃尚未合入的候选修改、撤销已应用的快照增量或回退独立提交（旧版记录使用保存的补丁回退）。

```text
Usage: h2 pair rollback [OPTIONS]
```

**选项**：
- `--expected-tree <EXPECTED_TREE>`：确认 `--dry-run` 预览返回的实时工作树指纹（放弃主会话接管修改时必填）
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--dispatch-id <DISPATCH_ID>`：指定要回滚的派发记录 ID（`dp_...`；默认为最近一次派发）
- `--force`：仅限旧版记录：以完整的派发前快照强制覆盖派发后的工作区改动
- `--dry-run`：仅预览回滚模式、影响文件、冲突与清理警告，不修改任何工作区文件
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair stats

按任务统计当前绑定保留的尝试记录、各角色 Token/上下文用量覆盖率与缺测率、已知费用小计及验证结果。

```text
Usage: h2 pair stats [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--task-id <TASK_ID>`：仅统计指定保留任务（含其全部返工与接管尝试）
- `--main <MAIN>`：主智能体或终端（默认当前会话）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 pair status

查看指定主会话的配对副手运行状态、生效配置、活跃任务以及近期派发记录（命令别名：`h2 pair get`）。

```text
Usage: h2 pair status [OPTIONS]
```

**选项**：
- `--compact`：仅返回当前活跃任务与最新派单精简摘要，省去历史列表与长日志
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair steer

向正在执行任务的配对副手发送轮中纠偏指导消息。

```text
Usage: h2 pair steer [OPTIONS] <TEXT>
```

**参数**：
- `<TEXT>`：纠偏指导内容文本

**选项**：
- `--dispatch-id <DISPATCH_ID>`：仅在当前活跃派发匹配该 ID 时才执行纠偏
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--no-interrupt`：排在当前轮次之后顺序投递，而非立即中断当前轮次
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair takeover

在原隔离工作区中由主会话接管最近一次失败或被拒绝的副手派发（同时保留空闲的副手与审查员会话供查看和后续复用）。

```text
Usage: h2 pair takeover [OPTIONS] --dispatch-id <DISPATCH_ID>
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：绑定的主智能体或终端（默认当前调用会话）
- `--dispatch-id <DISPATCH_ID>`：最近一次副手派发 ID（必填）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 pair unbind

解除主会话与配对副手及审查员的绑定关系（默认同时终止子进程）。

```text
Usage: h2 pair unbind [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：主智能体或终端（`t*`、`a*` 或名称；默认当前会话）
- `--keep-sub`：将存活的空闲副手解绑独立并保留其隔离工作区直至退出（同时停止审查员）
- `--force`：即使存在未处理的 `pending` 候选或未完结的主会话接管也强制破坏性解绑
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 pair verify

在主会话接管修改完成后，在一次性临时检出中重新运行独立验收（验收通过产生新的 `pending` 候选后仍需显式执行 `merge`）。

```text
Usage: h2 pair verify [OPTIONS] --task-id <TASK_ID>
```

**选项**：
- `--dispatch-id <DISPATCH_ID>`：仅针对指定派发 ID 执行验收
- `--json`：强制以 JSON 格式输出
- `--main <MAIN>`：绑定的主智能体或终端（默认当前调用会话）
- `--task-id <TASK_ID>`：`takeover` 返回的任务 ID（必填）
- `--verify <VERIFY>`：当原任务未配置验证命令时必填的验收命令
- `--verify-timeout <VERIFY_TIMEOUT_SEC>`：验证超时秒数（`0` 表示禁用时间上限）
- `--on <MACHINE>`：指定目标远端机器
- `-h, --help`：显示帮助信息

## h2 put

将本地文件暂存复制到存活智能体或终端所在机器的相邻暂存区，并在标准输出打印远端可直接访问的路径（保留原文件扩展名，如 `.png`）。

```text
Usage: h2 put [OPTIONS] <AGENT> <FILE>
```

**参数**：
- `<AGENT>`：目标智能体或终端（`a7`、`t7`、名称或 `machine/a7`）
- `<FILE>`：要发送的本地文件路径（保留文件名与扩展名）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 read

输出 ACP 智能体的结构化会话记录或最新一轮最终回复（`--last`），或读取交互式 PTY 终端的屏幕与滚动历史。

```text
Usage: h2 read [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体或终端（`a7`、`t7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `--lines <LINES>`：仅输出尾部指定行数的渲染文本（默认输出全部）
- `--last`：仅打印最近一轮的最终助手回复文本
- `--wait`：读取前先等待智能体结束当前轮次或进入阻塞状态
- `--timeout <TIMEOUT>`：配合 `--wait` 使用的提前返回超时秒数（默认取配置，否则 `180`）
- `--from-turn <FROM_TURN>`：按轮次切片读取的起始轮次（从 1 开始，闭区间）
- `--to-turn <TO_TURN>`：按轮次切片读取的结束轮次（从 1 开始，闭区间）
- `-h, --help`：显示帮助信息

## h2 rm

删除已结束的智能体或终端记录，清理注册表条目。

```text
Usage: h2 rm [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：已结束的智能体或终端（`a7`、`t7`、名称或 `machine/a7`）

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 run

启动一个无头 ACP 子智能体（支持内置 `--agent` 预设、自定义命令行或 `~/.config/herdr2/templates` 模板），例如 `h2 run claude "fix tests"`。

```text
Usage: h2 run [OPTIONS] [ARGV]...
```

**参数**：
- `[ARGV]...`：预设/命令及参数，或模板名称及其任务说明

**选项**：
- `--agent <AGENT>`：ACP 预设名称（`claude`、`codex`、`agy`、`grok`、`opencode`、`zcode`、`trae` 等）或显式命令行
- `--json`：强制以 JSON 格式输出
- `--prompt <TEXT>`：ACP 会话就绪后立即入队的首条提示词
- `--system-prompt <TEXT>`：在创建会话时通过 `_meta.systemPrompt` 附加的系统提示词
- `--model <MODEL>`：通过 `session/set_config_option`（`model`）覆盖使用的模型
- `--effort <EFFORT>`：通过 `session/set_config_option`（`reasoning_effort` / `thought_level`）覆盖思考强度
- `--mode <MODE>`：通过 `session/set_mode` 覆盖会话模式
- `--permissions <MODE>`：覆盖权限审批策略，可选 `approve-all`、`approve-reads`（默认）、`deny-all`、`ask`（也兼容 `dangerously-skip-permissions`）
- `--dangerously-skip-permissions`：跳过所有权限检查（同时应用 `approve-all` 策略并在适配器支持时切换到 `bypassPermissions` 会话模式）
- `--no-mcp`：禁用向 `mcpServers` 自动注入内置 `herdr2` MCP 服务器
- `--name <NAME>`：在当前存活节点中唯一的名称（1–32 个字符，允许 `a-z`、`0-9`、`-`、`_`）
- `--cwd <CWD>`：工作目录（默认 CLI 所在目录；经 API 调用为 Core 目录；带 `--on` 时为远端家目录）
- `--on <MACHINE>`：在指定远端机器上运行（参见 `h2 machine ls`），返回地址格式为 `machine/a7`
- `--label <K=V>`：初始标签 `key=value`（可重复指定）
- `--parent <PARENT>`：显式指定父智能体/终端（默认自动关联发起调用的父节点）
- `--no-parent`：不绑定父节点，即使从其他智能体或终端内发起
- `--no-notify`：不向父节点自动发送状态变更通知便笺
- `--outlive-parent`：父节点结束时保持运行（默认随父节点一并清理）
- `--rm`：进程退出且等待中的父节点获知后自动移除记录
- `--keep`：崩溃或 Core 重启后通过 `session/load`（若支持）自动恢复
- `--bg`：后台启动并立即返回，不等待首轮结束
- `--timeout <TIMEOUT>`：前台等待的检查超时秒数，超时后提前返回但保持智能体继续运行（默认取配置 `wait_timeout`，否则 `180`）
- `-h, --help`：显示帮助信息

## h2 schema

输出完整的 OpenRPC 1.3.2 JSON Schema（包含所有 RPC 方法与数据结构定义），供桌面端、脚本与第三方客户端开发者参考。

```text
Usage: h2 schema [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 send

向 ACP 智能体的串行收件箱排队发送提示词或多模态附件（传入 `--steer` 可打断当前轮并插队执行），或向交互式 PTY 终端安全粘贴输入。

```text
Usage: h2 send [OPTIONS] <AGENT> [TEXT]
```

**参数**：
- `<AGENT>`：目标智能体或终端（`a7`、`t7`、名称或 `machine/a7`）
- `[TEXT]`：入队的提示词文本（当通过 `--image`/`--resource`/`content` 发送内容时可省略）

**选项**：
- `--image <FILE>`：附加一个或多个本地图片文件（PNG/JPEG/WebP/GIF/SVG，≤ 8 MB）作为原生 ACP 图像内容块
- `--json`：强制以 JSON 格式输出
- `--resource <FILE>`：附加一个或多个本地文件作为 ACP 内嵌资源块（文本或二进制 ≤ 8 MB）
- `--resource-link <URI>`：附加一个或多个 URI 或文件路径作为 ACP `resource_link` 块
- `--steer`：发送 ACP `session/cancel` 中断当前活跃轮次，并将本条消息插队立即执行
- `--if <STATUS>`：仅当目标当前状态恰好匹配时才入队（可选：`idle`、`working`）
- `--wait`：等待本次发送触发的回合执行完毕
- `--timeout <TIMEOUT>`：配合 `--wait` 使用的超时秒数（默认取配置，否则 `180`）
- `--from <FROM>`：自定义 `<h2 from="...">` 信封中标注的发送方地址（默认为当前调用方）
- `-h, --help`：显示帮助信息

## h2 server

启动、停止、检查状态或平滑重启后台 `herdr2` Core 运行时守护进程。

```text
Usage: h2 server [OPTIONS] <COMMAND>
```

**子命令**：
- `start`：启动后台 Core 守护进程
- `stop`：停止后台 Core 守护进程
- `status`：查看守护进程运行状态、监听路径与版本信息
- `restart`：平滑重启守护进程（如升级二进制后），已标记 `--keep` 的智能体会通过 `session/load` 自动恢复，托管终端保持存活

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 server restart

平滑重启后台 Core 守护进程（常用于更新二进制之后）；已标记 `--keep` 的 ACP 智能体会尝试通过 `session/load` 恢复。

```text
Usage: h2 server restart [OPTIONS]
```

**选项**：
- `--fresh`：采用当前 Shell 的环境变量供后续新建智能体继承（建议在普通外部终端中运行）
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 server start

启动后台 Core 守护进程（若已在运行则保持幂等）。

```text
Usage: h2 server start [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 server status

查看后台 Core 守护进程是否在线、进程 PID、会话套接字路径与运行状态。

```text
Usage: h2 server status [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 server stop

停止当前会话对应的后台 Core 守护进程。

```text
Usage: h2 server stop [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 session

浏览指定工作区下各类 CLI 编程智能体的本地历史会话，生成一键全权限恢复命令（桌面端右侧 `Sessions` 面板同源能力），或读取历史会话的结构化对话条目。

```text
Usage: h2 session [OPTIONS] <COMMAND>
```

**子命令**：
- `ls`：列出工作区与对应 CLI 智能体的历史会话记录及全权限恢复命令
- `read`：读取某条历史 CLI 智能体会话的结构化对话消息条目

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 session ls

列出指定工作区与 CLI 智能体类型的历史会话，并附带可直接执行的恢复命令行。

```text
Usage: h2 session ls [OPTIONS] [TARGET]
```

**参数**：
- `[TARGET]`：可选的存活终端（`t1` 或 `machine/t1`），用于自动推断工作区目录与 CLI 智能体类型

**选项**：
- `--cwd <CWD>`：工作区目录路径（传入时覆盖 `TARGET` 的工作目录）
- `--json`：强制以 JSON 格式输出
- `--agent <AGENT>`：过滤指定的 CLI 智能体类型（如 `claude`、`codex`、`agy`、`grok`、`zcode`、`opencode`、`qwen`、`pi`、`hermes`、`trae` 等）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `--limit <LIMIT>`：返回的最大历史会话条数（默认 `60`）
- `-h, --help`：显示帮助信息

## h2 session read

读取指定历史 CLI 智能体会话的结构化对话记录条目。

```text
Usage: h2 session read [OPTIONS] <SESSION_ID>
```

**参数**：
- `<SESSION_ID>`：要查看的历史会话 ID

**选项**：
- `--agent <AGENT>`：CLI 智能体类型（如 `claude`、`codex`、`agy`、`grok`、`zcode`、`opencode`、`trae` 等）
- `--json`：强制以 JSON 格式输出
- `--target <TARGET>`：可选终端（`t1` 或 `machine/t1`），用于辅助推断智能体、工作区或远端机器
- `--cwd <CWD>`：工作区目录提示路径
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `--limit <LIMIT>`：返回的最大消息条目数（默认 `500`）
- `-h, --help`：显示帮助信息

## h2 skill

自动检测本机或远端已安装的编码智能体（如 Claude Code、Codex、Antigravity、Grok、OpenCode、Hermes、ZCode、TRAE 等），并安装、同步或升级全部 5 个内置 Herdr2 配套技能包（`herdr2`、`pair`、`drove`、`drove-add`、`drove-setup`）。

```text
Usage: h2 skill [OPTIONS] <COMMAND>
```

**子命令**：
- `status`：检查已检测到的编码智能体技能目录及已安装的 Herdr2 技能版本
- `install`：安装或更新内置 Herdr2 配套技能（`herdr2`、`pair`、`drove`、`drove-add`、`drove-setup`）
- `sync`：将本机或远端所有已安装的内置 Herdr2 配套技能一键同步更新至当前 `h2` 构建版本
- `ai-install`：调用内置 Core AI 智能识别本机或远端编码智能体并自动完成技能安装

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 skill ai-install

调用内置 Core AI 检查本机或远端环境中的编码智能体目录布局，并自动规划与安装 Herdr2 配套技能。

```text
Usage: h2 skill ai-install [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--query <TEXT>`：可选提示，说明自定义智能体名称或期望的技能安装路径
- `--lang <LANG>`：首选说明语言（`zh-CN` 或 `en`）
- `--dry-run`：仅输出安装规划方案，不向磁盘写入任何技能文件
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 skill install

安装或更新内置的 5 个 Herdr2 配套技能（`herdr2`、`pair`、`drove`、`drove-add`、`drove-setup`）到对应编码智能体的技能目录。

```text
Usage: h2 skill install [OPTIONS]
```

**选项**：
- `--all`：安装到所有已检测到的编码智能体技能目录
- `--json`：强制以 JSON 格式输出
- `--detected-only`：仅安装到磁盘或 `PATH` 中实际检测到的智能体（不创建回退目录）
- `--agent <AGENT>`：指定单个已知智能体 ID（如 `claude`、`codex`、`agy`、`grok`、`opencode`、`hermes`、`zcode`、`trae`、`qoder` 等）
- `--target <DIR>`：指定自定义的技能根目录路径
- `--skills <SKILLS>`：逗号分隔的技能子集（默认安装全部内置技能：`herdr2,pair,drove,drove-add,drove-setup`）
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 skill status

检查本机或远端机器上已检测到的编码智能体技能目录，以及各目录中已安装的 Herdr2 技能版本状态。

```text
Usage: h2 skill status [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 skill sync

将所有已安装过的内置 Herdr2 配套技能原地同步升级到当前 `h2` 二进制对应的最新版本。

```text
Usage: h2 skill sync [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `--on <MACHINE>`：指定目标远端机器（参见 `h2 machine ls`）
- `-h, --help`：显示帮助信息

## h2 templates

列出 `~/.config/herdr2/templates` 目录下可通过 `h2 run <template> [task]` 按名称直接启动的任务模板。

```text
Usage: h2 templates [OPTIONS]
```

**选项**：
- `--json`：强制以 JSON 格式输出
- `-h, --help`：显示帮助信息

## h2 update

将当前 `h2` 替换为新版本或指定的本地二进制文件，平滑重启后台 Core 守护进程，自动同步本机已安装的配套技能（`h2 skill sync`），并并行更新所有已配置的非临时 SSH 远端机器。

```text
Usage: h2 update [OPTIONS]
```

**选项**：
- `--from <FILE>`：指定用于替换的本地 `herdr2` 二进制文件（默认自动下载最新 Release）
- `--json`：强制以 JSON 格式输出
- `--version <X.Y.Z>`：要求至少升级到该版本（例如 `2.0.44`）；若当前版本已满足或更新则不执行变更
- `--force`：强制允许降级到旧版本（注意持久化状态仅向前兼容）或跨协议代际版本替换
- `-h, --help`：显示帮助信息

## h2 wait

等待单个智能体/终端退出 `working` 状态，或等待子代节点变化（`--children any|all`）；在等待期间若收到发给当前调用方的消息，也会立即唤醒返回。

```text
Usage: h2 wait [OPTIONS] [AGENT]
```

**参数**：
- `[AGENT]`：目标智能体/终端；配合 `--children` 使用时表示监听其子代的父节点（默认为当前调用方）

**选项**：
- `--children <CHILDREN>`：改为等待子代状态变化：`all` 表示等到所有子代都不再处于 `working`，`any` 表示有任意子代新动态或收到发给你的消息即返回（可选：`any`、`all`）
- `--json`：强制以 JSON 格式输出
- `--output <OUTPUT>`：当开始等待后的流式会话输出包含指定文本时即结束等待（遇到 `blocked`、`error` 或退出也会结束）
- `--timeout <TIMEOUT>`：阶段性回报超时秒数（默认取配置 `wait_timeout`，否则 `180`）
- `--no-timeout`：无限期等待直到状态变化、退出、命中输出或收到消息（适用于后台长期监听）
- `-h, --help`：显示帮助信息
