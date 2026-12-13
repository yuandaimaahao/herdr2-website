---
title: "安全与信任模型（Security）"
description: "Herdr2 Core 的运行权限边界、Drove/Pair 进程沙盒、IM 白名单控制与密钥存储安全建议。"
---
Herdr2 Core（`h2`）以当前操作系统账户的权限运行 ACP 智能体与后台命令，并提供工具权限仲裁、跨平台 OS 进程沙盒与 IM 发送方白名单等多重防护。

[返回仓库首页](https://github.com/yuandaimaahao/herdr2) · [OpenRPC 协议定义](https://github.com/yuandaimaahao/herdr2/tree/main/herdr-core/schema)

## 运行机制与进程沙盒边界

CLI 在需要时会自动拉起后台 Core 守护进程。
Core 通过纯标准输入/输出管道（stdio pipes）直接派生无头 ACP 适配器（不分配 PTY、Shell 或 holder 进程），默认继承当前运行账户的文件系统与网络访问权限。模板与预设同样以你的账户权限启动对应的智能体进程。

除非你明确希望所有客户端拥有同等高权限，否则**请勿以 `root` 或管理员身份运行 Core**：

- **ACP 权限与提问门禁**：默认策略 `approve-reads` 会自动放行只读工具，并将适配器发起的写入/执行权限请求或交互式提问挂起至 `blocked` 状态等待确认（通过 `h2 approve` / `h2 deny` / `h2 answer` 或桌面端/飞书卡片处理）。
- **Drove Worker、Pair 副手与受限只读审查/调查沙盒**：Drove 多智能体 Worker 与 Pair Mode（`h2 pair`，默认 `sandbox: true`）派生的无头 ACP 副手共用跨平台 OS 级沙盒（Linux `bwrap` 用户命名空间、macOS `sandbox-exec` Seatbelt 策略、Windows `CreateRestrictedToken` `S-1-5-12` + NTFS Deny ACE + `KILL_ON_JOB_CLOSE` Job Object），强制遮蔽 `<state>/secrets` 与 `<state>/drove/secrets` 密钥目录，禁止篡改 `drove.json` / `ai.json` / `<state>/drove` 控制面状态，并在一次性临时 Git 工作树中独立执行 Verify 验收命令；Linux `bwrap` 下还支持 Pair 受限 ACP 审查模式（`--reviewer-access restricted`）与只读调查（`h2 pair explore`），在将主仓与隔离工作树强制只读挂载的同时于 Core 侧拒绝所有非读取类 ACP 权限请求。

## 谁可以连接到守护进程与原生 IM 桥接安全

在 Unix（Linux / macOS）平台上，Core 监听本地 Unix Domain Socket，**不会**对外暴露公网 TCP 端口：
- 状态目录、`secrets/` 目录与 Socket 目录均以 `0700` 权限创建；
- Core 不会主动修改已存在目录的权限，自定义 Socket 路径时请确保目录仅限本人账户访问；
- 本机 Socket 连接不设额外 API 密码或按客户端区分的鉴权。

在 Windows 平台上，Core 使用命名管道（Named Pipes），其 ACL 仅允许当前用户账户与 `SYSTEM` 访问。

对于 **独立常驻 IM 网关守护进程（`h2 im daemon`，如飞书官方长连接）**：
- 运行在独立的本地 `im-daemon.sock` 上，采用客户端主动外连的官方 WebSocket 长连接通道，无需暴露任何公网入站端口或 Webhook；
- WSL2 与远程 SSH 执行核通过已建立的加密 `CoreMux` 管道经 `$/im_uplink` 反向回调宿主 `im-daemon`，无需在远端机器上重复落盘飞书应用密钥；
- 内置严格的**发送方白名单门禁**（`h2 im allowlist add|rm|clear`），仅经授权的已认证用户 ID 可向绑定的智能体/终端下发指令或点击 Card 2.0 权限审批/提问卡片；
- 应用密钥（`app_secret`、`bot_token`）单独存放在权限 `0600` 的 `<state>/secrets/im.json` 中，绝不明文混入普通配置文件，并在消息格式化与路径访问时自动拦截 `/.ssh`、`/.gnupg`、`/.aws`、`/.kube`、`/secrets`、`/.env` 等敏感路径。

## 多会话隔离与原版共存

默认会话名为 `default`。设置环境变量 `H2_SESSION` 即可启动完全隔离的 Core 实例、智能体注册表、对话转录记录与通信端点：

```sh
H2_SESSION=scratch h2 ls
```

`herdr2`（`h2`）与原版 `herdr-core`（`hc`）采用完全独立的二进制名称、环境变量前缀（`H2_*`）、运行时 Socket 与配置/状态目录，可实现零冲突同机共存。
同一配置目录下的配置文件与模板在多个 `herdr2` 会话间共享；自动化测试应使用独立的 `H2_SESSION` 与临时 XDG 目录，避免污染日常工作状态。

## 远程主机信任模型

SSH 负责远程登录认证、主机指纹校验与链路加密，Core 直接复用该加密通道承载协议通信。
如使用自定义 `--via` 传输命令，其传输安全与信任边界由该命令自行保证。
将远程主机添加到本机后，本机客户端即可操控该远端 `herdr2` Core 上的智能体、命令与文件；移除主机记录仅断开本机连接，不会停止远端运行中的智能体。详见 [远程主机联邦（Machines）](/reference/machines/)。

## 状态目录、配置文件与通信端点

| 项目 | 默认路径 |
| --- | --- |
| Unix 状态目录 | `~/.local/state/herdr2/<session>/` |
| Unix 配置目录 | `~/.config/herdr2/`（含 `config.toml`、`endpoints.json`、`ai.json`、`drove.json`、`pair.json`、`im.json`、`templates/`） |
| Windows 状态目录 | `%LOCALAPPDATA%\herdr2\<session>\` |
| Windows 配置目录 | `%APPDATA%\herdr2\`（含 `config.toml`、`endpoints.json`、`ai.json`、`drove.json`、`pair.json`、`im.json`、`templates/`） |
| 托管 ACP 适配器目录 | `~/.local/share/herdr2/adapters/`（Windows 为 `%LOCALAPPDATA%\herdr2\adapters\`） |

在各平台上均可通过 `XDG_STATE_HOME` 与 `XDG_CONFIG_HOME` 覆盖默认目录。
在 Unix 平台上，Socket 默认位于 `$XDG_RUNTIME_DIR/herdr2/<session>.sock`，其次回退至 `/run/user/<uid>/herdr2/`，最后回退至会话状态目录。设置 `H2_SOCKET` 可覆盖客户端连接端点（否则读取 `config.toml` 中的 `socket`）。

会话状态目录内包含：
- 核心状态：`agents.json`、各智能体的 JSONL 对话转录（`transcripts/<address>.jsonl`）、`machines.json`、`peers.json`、`docs.json` 与 `core.log`；
- 私密凭据目录：`secrets/`（`0700` 目录，保存 `0600` 权限的 Core AI 密钥与 `secrets/im.json` 等敏感凭据；命令行配置统一支持 `--file <tmp> --consume` 阅后即焚，避免密钥泄漏至进程 `argv`）；
- 子系统运行态：`drove/`（`state.json`、`items/`、`secrets/`、`artifacts/`、`worktrees/`）、`pair/state.json`、`cron/`（`jobs.json`、`runs.json` 及归档 Markdown 输出）与 `im/`（`state.json`、`im.inflight.json` 在途流式轮次账本、`im-daemon.lock`）。

由于转录记录与凭据文件包含敏感上下文，请务必将状态目录视为私密数据妥善保护。

## 更新与完整性校验

```sh
h2 update
h2 update --version 2.0.44
```

官方安装脚本与在线更新流程均会依据发布清单校验压缩包的 SHA-256 摘要（可通过 `HERDR2_RELEASES_URL` 覆盖默认发布地址），并在升级完成后自动并行同步已连接的非临时远程 SSH 主机及本机已安装的配套 Skills（`h2 skill sync`）。
在 macOS 用户级安装中，`Herdr2.app` 位于 `~/.local/share/herdr2/active/Herdr2.app`（应用标识 `dev.herdr2.core`），并在 `~/.local/bin` 创建软链。
如需安装可信的本地编译产物，可使用 `h2 update --from /path/to/herdr2`。
