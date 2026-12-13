---
title: "06. 远程主机、深度定制与自动化自检"
description: "CoreMux 本机/WSL/SSH 多节点平级直连与原生 Channel-FS、独立常驻飞书 / IM 网关守护进程（h2 im daemon）、VS Code 协同插件一键跳转、三套布局与 Mods 热重载定制，以及 112 用例隔离沙盒自动化 QA 框架。"
---
> 本篇面向希望把 Herdr2 融入重度生产环境的进阶用户：讲解如何通过 **CoreMux 平级直连与原生 Channel-FS** 把本机、WSL2 与远程 SSH 服务器统一纳入桌面窗口并跨架构并行升级、如何通过**独立常驻飞书 / IM 网关守护进程（`h2 im daemon`）**在手机上永不断连控场、如何热定制外观/布局/Mod 面板，以及如何用内置的隔离沙盒 QA 框架做零污染自动化自检。

---

## 1. 多节点平级直连（`CoreMux` + `endpoints.json` + 原生 Channel-FS）

如果你平时在 Windows/macOS 笔记本上写前端、在本机 WSL2 里跑容器、又在远程 Linux 编译服务器跑重型编译，传统主从转发（Relay）做法往往存在镜像信息裁剪、远程文件树无法实时刷新、以及跨架构升级报错等痛点。

Herdr2 采用对标 VS Code `Remote-SSH / Remote-WSL` 的 **`CoreMux` 多节点平级直连架构**：
- **共享端点注册表（`endpoints.json`）**：存放于 `~/.config/herdr2/endpoints.json`（Windows 为 `%APPDATA%\herdr2\endpoints.json`，首次启动自动从旧版 `machines.json` 无损迁移），统一记录 `local`、`wsl` 与 `ssh` 节点，供桌面端、`h2` CLI 与 `h2 im daemon` 共享。
- **一跳直达，零镜像裁剪**：`CoreMux` 为每个启用的节点维护独立的分帧 `h2 connect` 直连管道（15s 心跳与指数退避自动重连，单线 2.5s 列表超时隔离），原生拿到各节点实时解析的 `agent_type`、`model`、`effort` 与 `cwd` 四要素；某台远端断网仅标记自身 `offline`，绝不阻塞本机或 WSL 响应。
- **原生 Channel-FS（零跨系统路径转换）与 VS Code 协同插件**：通过目标执行核本地的 `fs.stat`、`fs.list`、`fs.read_bytes`、`fs.write_bytes` 与 `fs.watch_next` 递归监听接口，路径始终保持目标系统原生格式（Linux `/home/...`，Windows `D:\...`），**让 WSL2 与远程 SSH 工作区拥有与本机完全一致的毫秒级文件树/Diff 自动刷新与流式图片预览**；搭配 `herdr2-vscode` 协同插件（支持 Local、Remote-WSL 动态发行版解析与 Remote-SSH），还可从桌面一键跳转至 VS Code / Cursor / Windsurf / Trae 并联动快照与评审回传。
- **本机休眠/关窗不断跑**：远端与 WSL 同样运行独立的 `h2` 守护进程，重连后工作区、分栏、历史滚动和正在跑的 Agent 状态自动同步恢复。

按 `Ctrl+,` 进入 **「设置 → 主机」**（或点击左侧边栏最底部的 `+ 添加主机`）：

![设置 -> 主机远程管理页](/images/docs/14-settings-machines.png)

### 1.1 通过 CLI 添加与管理远程主机

```bash
# 添加一台 SSH 远程主机（自动检测并在需要时引导安装远端 h2）
h2 machine add buildbox user@192.168.1.50

# 查看所有已配置主机的在线状态与版本
h2 machine ls

# 直接在远程主机上派生无头 ACP 智能体
h2 run --on buildbox --bg --cwd /data/aosp --agent claude --prompt "分析编译失败日志"

# 查看并操作远端会话（使用 <主机名>/<地址> 统一寻址）
h2 ls --on buildbox
h2 read buildbox/a1
h2 attach buildbox/t1
```

:::tip
在远程主机上创建的标签页与工作区会自动在桌面左侧按主机分组显示；当你在一个远程工作区里按 `Ctrl+V` 粘贴本地截图时，Herdr2 还会自动把图片同步为远端临时文件并把路径贴进终端！
:::

### 1.2 多端点跨架构并行一键升级与技能同步

当发布新版本时，你不需要挨台机器手动登录更新：
- **按节点 `(os, arch)` 跨架构并行升级**：点击窗口右上角的 **Update / 更新** 按钮（或运行 `h2 update`），系统会直接遍历 `endpoints.json` 中已连接的本机、WSL2 与远程 SSH 节点，根据各条直连线路握手上报的真实 `(os, arch)`（如 Windows `x86_64`、WSL/SSH `linux-x86_64` 或 `linux-aarch64`）自动拉取对应平台安装包**并行一键升级**（后台运行中的终端与 Agent 零中断，独立常驻的 `h2 im daemon` 保持在线）；遇到特殊网络环境还可选 **AI Update** 自动排障。
- **自动同步已安装 Skills**：无论通过桌面 OTA 更新还是运行命令行 `h2 update`（或 `h2 machine update <name>`），升级完成后都会自动调用 `h2 skill sync`（自动跳过本机未安装的编码工具），将已注入各编码助手目录的 Herdr2 配套技能同步至新版本。

---

## 2. 独立常驻飞书 / IM 网关守护进程（设置 → IM 机器人 / `h2 im`）

离开电脑去开会、通勤路上或在外面吃饭时，家里或开发机上的 Agent 卡在权限确认、向你提问，或者跑完了一轮任务想接着派下一单？

打开 **`设置 → IM 机器人（IM Bots）`**，Herdr2 内置了由**独立常驻守护进程（`h2 im daemon`）**驱动的 **飞书 / Lark 机器人桥接**：

### 2.1 为什么零折腾且永不吞消息？
- **📱 扫码一键创建应用**：点击界面上的 **「📱 扫码一键创建应用」**（或执行 `h2 im login <id>`），直接用手机飞书扫码即可自动完成机器人应用创建与凭据绑定，无需手工配置繁琐回调。
- **独立 `h2 im daemon` + 20s 周期监督与在途账本（`im.inflight.json`）**：IM 网关运行在独立的 `im-daemon.sock` 常驻进程中，内置 20s 后台周期监督、连接唤醒（poke-on-connect）与 Core 启动期 Mux 重连机制，通过 `CoreMux` 同时直连本机、WSL2 与远程 SSH 执行核——**执行 `h2 server restart` 或 `h2 update` 重启任意执行核时，飞书 WebSocket 长连接不断开、在途流式卡片不丢失**；即便单独执行 `h2 im restart` 重启网关自身，启动后也会根据 `im.inflight.json` 自动核对轮次并补齐未完结回复。
- **`$/im_uplink` 远端反向直通通知**：WSL2 与远程 SSH 服务器上无需重复配置飞书密钥——在这些节点中运行 `h2 im send`、MCP `im.send` 或配置了 `--notify-im` 的 `h2 cron` 定时任务时，请求会自动沿已建立的 `CoreMux` 管道经 `$/im_uplink` 反向直达宿主 `h2 im daemon` 发出，彻底摆脱 `WSLInterop` 依赖。
- **固定 5 字段飞书回复标头 + PTY 进度/问答解析与 Card 2.0 交互卡片**：
  - 每条飞书流式卡片与分片回复顶部均自动附带统一的 **5 字段实时元数据标头**：`🤖 Agent <addr> ｜ 类型 <type> ｜ 模型 <model> ｜ 思考强度 <effort> ｜ 工作路径 <cwd>`，并支持实时桥接 PTY 终端进度输出；
  - 触发工具权限阻塞、ACP `elicitation.form` 提问或终端交互式问答提示（`pty_transcript::question`）时，手机端直接收到可点按的 Card 2.0 审批/提问卡片；支持双向收发图片与 `@send_file` 远端附件（通过原生 `fs.read_bytes` / `fs.write_bytes` 跨 WSL/SSH 传输），以及首位私聊发信人自动白名单。

### 2.2 手机飞书高频控场指令

在飞书与你的 Herdr2 机器人对话中，直接发送以下指令即可远程掌控全局：

| 飞书消息指令 | 作用 |
| --- | --- |
| `/agents`（或 `/sessions`） | 列出本机、WSL2 与远程 SSH 上所有活跃终端（`t*`）与 ACP 智能体（`a*`）的**类型、模型、思考强度、工作路径**，同时展示**回收站（Trash）**中已休眠会话供随时恢复 |
| `/use <id>` | 将当前聊天默认绑定到指定会话（如 `/use a1` 或 `/use ubuntu-wsl/t2`；若为回收站休眠会话会自动唤醒恢复），后续直接发文字即发给它 |
| `@a1 <消息>` 或 `/send <id> <消息>` | 不切换默认绑定，直接向指定会话定向发送一条指令 |
| `/new <提示词> [@工作区\|/路径] [#预设]` | 从手机端直接在指定工作区或路径新建一个智能体开始干活（如 `/new 排查单测回归 @order-service #codex`） |
| `/diff` | 查看当前绑定会话所在仓库的实时 Git 变更统计与完整补丁附件 |
| `/stop` | 立即中断当前绑定会话正在执行的轮次 |

### 2.3 `h2 im` 命令行管理（含主动推送与独立网关控制）

除桌面端聚焦打磨的飞书一键扫码外，底层 `h2 im` CLI 还支持管理 `feishu`、`wechat`、`qq`、`telegram` 机器人账号及独立网关守护进程：

```bash
h2 im status                                    # 查看所有 IM 机器人在线状态与当前绑定会话
h2 im add feishu --name my-bot                  # 新增飞书机器人配置槽位
h2 im login my-bot                              # 启动飞书扫码一键创建与授权流程
h2 im send "编译与回归测试已全部通过！"         # 通过在线机器人在脚本/远端主动推送通知到最近活跃会话（或 --to <chat_id>）
h2 im restart                                   # 独立平滑重启常驻 h2 im daemon 网关
h2 im allowlist my-bot add <open_id>            # 管理允许操控机器人的发送者白名单
h2 im test my-bot                               # 向最近活跃会话对端发送一条连通性测试消息
h2 im logs --lines 100                          # 查看近期 IM 桥接诊断日志
```

---

## 3. 外观、三套内置布局与深度定制

Herdr2 桌面端采用独特的设计哲学：**整个界面本身就是一组可读、可克隆、支持秒级热重载的本地文件**（位于 `HERDR2_APP_HOME`，默认 `~/.config/herdr2-app` 或对应平台配置目录，内置 **29 个 JS Mods** 与 **3 个 Frame 屏幕**：`palette`、`settings`、`welcome`）。

### 3.1 开箱即用的外观与布局切换

打开 **「设置 → 外观」**：

![设置 -> 外观与布局配置页](/images/docs/13-settings-look.png)

你可以即时调整：
- **界面语言**：`English` / `简体中文` 实时生效。
- **三套内置布局**（也可用 `Ctrl+Shift+L` 快捷键轮换）：
  1. **`Herdr2`（`main`）**：默认全功能工作台（左侧工作区/智能体/闪念，中间卡片分栏，右侧 `文件 / 变更 / 快照 / 会话 / 任务` 五大研发面板 + `旁路`）。
  2. **`Terminals`**：极简多终端风格（标签融入顶栏，最大化终端可视面积）。
  3. **`Herdr 98`（`win98`）**：复古桌面彩蛋布局，同时也是展示 Mod 强大表现力的完整范例。
- **右侧面板开关**：自由决定工作区默认启用哪些辅助面板（`文件`、`变更`、`快照`、`会话`、`任务`）。
- **外观模式与主题**：跟随系统 / 浅色 / 深色，以及多套内置色彩主题与自定义 `themes/<name>.json`。

### 3.2 克隆布局与编写自定义 Mod（热重载）

Herdr2 内置的布局（`layouts/`）和面板模块（`mods/`）在升级时会自动保持最新；如果你想调整结构或自己写一个专属侧边栏面板（例如「我的 PR 列表」或「服务器 GPU 监控」），**先克隆再编辑**，保存后 1 秒内窗口自动热重载：

```bash
# 克隆默认布局为个人专属布局并立即切换
herdr2 do layout.clone '{"name":"main","as":"my-layout"}'

# 克隆内置文件面板作为自定义 Mod 起点
herdr2 do mod.clone '{"name":"files","as":"my-files"}'

# 静态校验自定义 Mod 的初始描述与原生元素绑定
herdr2 check ~/.config/herdr2-app/mods/my-files

# 热重载所有 Mod（不关闭窗口，也不中断任何终端）
herdr2 do app.reload_mods
```

:::note
**永远可用的逃生舱快捷键：`Ctrl+Alt+Shift+Esc`**
无论你把个人布局或快捷键改坏到什么程度，按下 `Ctrl+Alt+Shift+Esc` 都会把异常配置文件备份为 `*.reset-<timestamp>` 并立刻恢复默认 `main` 布局，该快捷键不可被任何配置覆盖。
:::

### 3.3 程序化控制桌面窗口（`herdr2 do` / `herdr2 shot`）

Herdr2 桌面端暴露了完整的本地控制 CLI，非常适合脚本自动化、演示录制或 UI 调试：

```bash
# 列出桌面端全部 111 条受支持命令及其参数说明
herdr2 commands

# 查看当前窗口焦点、工作区与标签页状态（JSON）
herdr2 status
herdr2 ls

# 执行任意窗口命令
herdr2 do app.language '{"language":"zh-CN"}'
herdr2 do files.open '{"path":"/path/to/file.py","line":42}'

# 无需录屏权限，直接截取当前窗口物理像素级 PNG 截图（本手册全部桌面截图均由此生成！）
herdr2 shot ./window-preview.png
```

---

## 4. 隔离沙盒与 AI 自动化 QA 自检（开发者/贡献者指南）

如果你正在二次开发 Herdr2、编写自定义 Mod，或者想在提交代码前验证全链路回归，Herdr2 仓库内置了一套**完全隔离的 AI 自动化测试与回归框架**（`qa/` + `scripts/qa/`，当前活体目录覆盖 **22 项核心特性 / 112 条分层测试用例**，并配备 `scripts/arch_guard.py` 架构棘轮守卫）。

### 为什么「零污染」？

所有沙盒测试通过 `scripts/qa/sandbox.sh` 运行，会在 `/var/tmp/herdr2-qa-<name>` 下创建完全独立的 `H2_SESSION`、`XDG_CONFIG_HOME`、`XDG_STATE_HOME`、`HERDR2_APP_HOME`、独立 `Xvfb` 虚拟显示器与随机 `H2_DROVE_PORT`，并主动清除宿主环境变量，**绝对不会影响你当前正在使用的日常 Herdr2 窗口与 `h2` 会话**。

### 常用 QA 命令速查

```bash
# 1. 目录漂移与契约同步检查（确保 Core 150 个 OpenRPC、111 个 App 命令、29 个内置 Mod + 3 个 Frame 屏幕全覆盖）
python3 scripts/qa/sync_check.py --drift

# 2. 运行桌面端前端 Mod 单元测试（Bun）
cd herdr-app && bun test scripts/*.test.ts

# 3. 一键跑完整分层自动化测试：
#    L0（静态检查与单测）+ L1（Core 无头 ACP/Pair/Cron/权限/快照/MCP/Drove）
#    + L2（无头 GPUI 桌面端实跑与截图）+ L3（无头 Chrome 探针验证 Drove Web）
python3 scripts/qa/runner.py --tier L0,L1,L2,L3

# 4. 手动操作一个隔离沙盒复现问题并截屏取证，结束后彻底清理
HERDR2_QA_SANDBOX=my-repro bash scripts/qa/sandbox.sh app-up
HERDR2_QA_SANDBOX=my-repro bash scripts/qa/sandbox.sh app do app.settings '{"section":"drove"}'
HERDR2_QA_SANDBOX=my-repro bash scripts/qa/sandbox.sh app shot /tmp/repro.png
HERDR2_QA_SANDBOX=my-repro bash scripts/qa/sandbox.sh clean
```

每次 `runner.py` 运行都会在 `qa/reports/<timestamp>/` 下生成结构化 `results.json`、人类可读 `summary.md` 以及 `evidence/*.png` 真实渲染截图，方便你或 AI Agent 快速对比定位视觉与交互回归。

---

## 结语

至此，你已经完整掌握了 Herdr2 从基础终端工作区、右侧五大研发面板、无头 ACP 智能体与 `/pair` 副手协同、提示词润色与预测、上下文接力与 Git 快照回滚，到 Drove 多智能体编排、SSH 多机合一、飞书 IM 扫码桥接与深度定制的全套能力。

遇到任何不确定的快捷键或命令时，记得随时按下 **`Ctrl+Shift+P`** 搜索命令面板，或在终端中运行 **`h2 --help`** 与 **`herdr2 commands`**。祝开发愉快！

---

**上一篇**：[← 05. Drove 多智能体 DAG 编排](/guide/05-drove-orchestration/) ｜ [返回手册首页](/guide/)
