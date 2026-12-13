---
title: "Herdr2 用户使用手册"
description: "Herdr2 双平面工作台与多智能体编排运行时完整图文使用手册与学习路线。"
---
欢迎来到 **Herdr2** 用户使用手册！

**Herdr2** 是一款面向现代 AI 辅助软件工程的**双平面工作台与智能体编排运行时**：它把**真终端（Ghostty/PTY）**、**无头结构化 ACP 智能体**、**`/pair` 主从 1v1 双 Agent 协同**、**Git 快照与上下文接力**、**定时任务与飞书 IM 桥接**以及**多智能体 DAG 编排引擎（Drove）**统一到同一个高性能原生窗口与后台守护进程（`h2`）之中。

:::tip
本系列文档中的所有操作流程均已在独立沙盒环境中实际复现，配图均为 Herdr2 桌面端（GPUI）与 Drove Web 的真实运行截图。
:::

---

## 一句话理解 Herdr2

- **关闭窗口，一切照常运行**：终端（`t*`）与智能体（`a*`）全部托管在后台守护进程 `h2` 中，重启窗口、升级 UI 甚至断开 SSH 都不会中断正在跑的编译或 Agent 会话。
- **终端、对话并排与双模主从副手，各取所长**：需要原生 TUI 手感、交互式 Shell 或 Claude Code / Codex / Antigravity / Cursor / Qoder CN / ZCode CLI 时用 **Ghostty 真终端（`t*`）**（还支持**同一窗格左侧实时终端、右侧结构化对话并排查看**）；需要结构化对话、行内审批与自动化时用 **无头 ACP 智能体（`a*`）**；想让主 Agent 专注架构审查、把编码和修单测委派出去时，一键开启 **`/pair` 主从 1v1 副手**（独立 Worktree 候选隔离、可选独立只读审查员、主会话接管与显式合入）。
- **全局 Core AI 中枢：「润色输入」与「三候选同屏预测」**：内置轻量级全局 AI 控制面，支撑**终端原地「润色输入（`Ctrl+Alt+P`）」**、**「上下文提示词三候选同屏预测与折行幽灵补全（`Ctrl+Alt+G`）」**、CLI 状态精准仲裁、实时 Diff 生成提交说明、接力摘要与故障定位。
- **上下文可继承、改动可回滚、研发面板齐全**：支持跨 Agent/跨模型的**接力（Handoff）、分叉（Fork）、旁路（Side-chat）与发送上下文**，基于隐藏 Git Ref 的**轮次快照（Checkpoints）**，以及右侧 **5+1 研发面板（文件 · 变更 · 快照 · 会话 · 任务 + 旁路）**。
- **从单兵到军团，本机/WSL/SSH 平级直连到手机飞书常驻**：基于 **CoreMux** 对等直连本机、WSL2 与远程 SSH 执行核（含零路径转换原生 Channel-FS）；内置单守护进程编排器 **Drove** 调度异构审查工程小队；独立常驻 **飞书 / Lark 网关守护进程（`h2 im daemon`）** 让你跨 Core 重启不断连、在手机上随时收发消息与点按卡片审批。

:::note
**上手第一件事：务必配置全局 Core AI 能力！**
Core AI 是 Herdr2 的**核心神经中枢**，而非可选插件。未配置 Core AI 时，**润色输入（CLI/ACP/闪念）**、**上下文提示词预测（`Ctrl+Alt+G`）**、**CLI 终端语义状态仲裁**、**AI 生成提交说明**、**定时任务时间计划优化**、**接力智能推荐与摘要**、**Catch-up 回归简报**、**快照故障定位**及 **Drove 编排辅助**等核心体验都将无法启用。首次启动欢迎向导（或「设置 → AI 助手」）中只需填入任意 OpenAI 兼容接口（推荐 DeepSeek 官方 API，或本地 Ollama/vLLM），花费极低即可解锁全部核心能力。
:::

---

## 文档目录与阅读路线

| 篇目 | 文档 | 核心主题 | 适合人群 |
| --- | --- | --- | --- |
| **01** | [安装、快速上手与界面导览](/guide/01-getting-started/) | 多平台安装、5 个配套 Skills 注入、双平面架构、**必配 Core AI 欢迎向导**、主界面 5 大区域、原生 CLI + 润色/预测与 ACP 实战 | 所有新用户 |
| **02** | [工作区、终端与研发面板](/guide/02-workspaces-and-terminals/) | **终端与对话并排双视图**、**VS Code 协同跳转（`herdr2-vscode`）**、内存感知 LRU 保活、**Channel-FS 文件（Markdown 分屏）/ 变更（Git Log）/ 会话 / 多机聚合任务（Cron）面板** | 日常开发用户 |
| **03** | [无头 ACP 智能体、权限控制与 Pair 副手](/guide/03-headless-acp-agents/) | **16 种内置 Agent 预设（含 Qoder CN）与托管适配器**、结构化对话与提问卡片、**`/pair` 隔离 Worktree 候选合入、可选独立审查员与主会话接管**、内置 11 工具 MCP | AI 编码主力用户 |
| **04** | [全局 Core AI、润色与预测、接力与快照](/guide/04-handoff-checkpoints-and-ai/) | **全局 Core AI 必配指南**、**AI 润色输入（`Ctrl+Alt+P`）**、**ACP 三候选同屏预测卡片与折行幽灵补全（`Ctrl+Alt+G`）**、接力 / 分叉 / 旁路 / 发送上下文、隐藏 Git Ref 快照 | 所有用户（强烈推荐） |
| **05** | [Drove 多智能体 DAG 编排](/guide/05-drove-orchestration/) | 角色一键配置、**`plan --dry-run` 图预检**、**固定候选（`--candidate`）显式合入与风险分级批审**、`goal.autoComplete`、`recap` 恢复、异构审查熔断与 Drove Web 7 大工作台 | 复杂任务与多 Agent 协作 |
| **06** | [远程主机、飞书 IM 机器人、深度定制与自动化自检](/guide/06-remote-customization-and-qa/) | **CoreMux 本机/WSL/SSH 平级直连与 Channel-FS**、**独立常驻飞书网关（`h2 im daemon` + `$/im_uplink`）**、**`herdr2-vscode` 协同插件**、三套布局与 29 个 Mods 热定制、沙盒自动化 QA（22 项特性 / 112 用例） | 高级用户与贡献者 |

---

## 核心概念速查表

| 术语 | 标识符 / 位置 | 说明 |
| --- | --- | --- |
| **`h2`（herdr-core）** | 后台守护进程 + CLI | 负责托管所有 PTY 终端、无头 ACP 智能体、Pair 副手与审查员、多机定时任务、原生 Channel-FS、快照、Core AI 与 Drove 编排引擎（150 个 OpenRPC 方法），并自带独立常驻 `h2 im daemon` 飞书/IM 网关。 |
| **`Herdr2`（herdr-app）** | 原生桌面窗口（GPUI） | `h2` 的高性能 GPU 桌面客户端（111 条窗口命令、29 个内置 Mods），通过 `CoreMux` 平级直连本机、WSL2 与远程 SSH 执行核，支持终端与对话并排双视图、右侧 5+1 研发面板及外部 VS Code 编辑器一键联动。 |
| **交互式终端** | `t1`, `t2`, ... | 托管在 `holder` 中的真 PTY 终端，桌面端用 `libghostty-vt` 渲染，可随时 `attach`（`Ctrl-\ d` 脱离）、并排对照结构化对话或远程操控。 |
| **无头 ACP 智能体** | `a1`, `a2`, ... | 通过标准输入/输出 JSON-RPC（ACP v1）通信的结构化智能体（16 种内置预设），不分配 PTY，零 `TERM*` 污染。 |
| **Pair 副手（Pair Mode）** | `/pair` / 窗格顶栏 `+ 副手` / `h2 pair` | 与主 CLI 或 ACP 会话 1v1 绑定的无头 ACP（`a*`）或后台 CLI（`t*`，`--cli`）副手，运行在独立 Worktree 中，支持临时检出独立验收、可选独立只读审查员、主会话接管重验、显式确认合入与回滚预览。 |
| **工作区（Space）** | 左侧边栏顶部 | 按项目目录（及所属主机）组织的独立工作上下文（自动隐藏 Pair 副手专用工作区），内含多个标签页（Tab）、分栏（Pane）与右侧研发面板。 |
| **快照（Checkpoint）** | 右侧「快照」面板 / `h2 checkpoint` | 存于隐藏 Git Ref 下的无污染工作区树快照，不修改正常 Git 分支和提交历史。 |
| **任务（Tasks / Cron）** | 右侧「任务」面板 / `h2 cron` | 支持跨主机多机聚合、按工作区分组、运行目标跳转、自然语言计划与 5 段式 Cron 的无头 ACP / CLI 定时任务编排器。 |
| **Drove** | `h2 drove` / `http://127.0.0.1:7799` | 原生多智能体 DAG 编排器，支持 `plan --dry-run` 图预检、独立 Worktree 并行编码、临时检出独立验收、异构破坏性/静态审查与固定候选/风险分级批量审批。 |

---

## 推荐上手顺序

![Herdr2 推荐学习与上手路线](/images/docs/diagram-learning-roadmap.svg)

准备好了吗？让我们从 **[第 01 篇：安装、快速上手与界面导览](/guide/01-getting-started/)** 开始。
