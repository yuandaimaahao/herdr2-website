# Herdr2 官方网站（`herdr2-website`）

基于开源框架 **[Astro Starlight](https://starlight.astro.build/)** + **[starlight-theme-black](https://github.com/adrian-ub/starlight-theme-black)** 构建的 **[Herdr2](https://github.com/yuandaimaahao/herdr2)** 官方网站与中英双语文档站（生产站点：[`https://herdr2.work`](https://herdr2.work)）。

## 特性概览

- **完整中英双语架构（`/` + `/en/`）**：
  - 默认简体中文根路径（`/`）：包含定制展示首页（`v2.0.44`，16 种内置 Agent Harness、CoreMux 平级多线直连、终端与对话并排双视图、VS Code 协同插件 `herdr2-vscode`、独立 `h2 im daemon` 飞书网关、Pair 隔离 Worktree 候选审查合入与独立审查员、Drove 图预检与批量审批、多机 Cron 聚合及 Core AI 三候选同屏预测）、安装指南、6 章图文用户手册、双平面与 Drove 编排架构文档，以及中文 CLI 命令与运维参考（`src/content/docs/architecture/drove.md`、`src/content/docs/reference/{commands,machines,templates,security}.md`）。
  - 完整英文路径（`/en/`）：包含英文首页、安装指南、6 章英文用户手册、英文架构解析与 `herdr-core` 原生 CLI / 运维参考（`src/content/docs/en/`）。
- **纯静态输出（`dist/`）**：零服务端运行时依赖，自带 **Pagefind 离线中英文全文搜索**，支持直接部署至 GitHub Pages、阿里云 OSS + CDN / ESA Pages 或 ECS Nginx。
- **国内访问零阻塞**：字体通过 `@fontsource/geist-sans` / `@fontsource/geist-mono` 打包至静态产物，结合系统中文无衬线字体，不依赖 Google Fonts 等境外外链。
- **一键同步上游文档（`pnpm sync-docs`）**：内置 [`scripts/sync-docs.mjs`](./scripts/sync-docs.mjs)，自动从 `../herdr2`（或 `HERDR2_REPO_DIR`）同步上游 Markdown 文档、截图与 SVG 架构图，镜像 `public/skills/herdr2-install/SKILL.md`，将 GitHub Alert 转换为 Starlight Aside，自动重写仓库内相对链接与 `file://` 源码链接指向 `github.com/yuandaimaahao/herdr2`，并生成中英双语 `guide/install.md`。

---

## 本地开发与文档同步

```bash
# 安装依赖
pnpm install

# 从 ../herdr2 同步最新 Markdown 文档、截图与 herdr2-install Skill（支持通过 HERDR2_REPO_DIR 指定路径）
pnpm sync-docs
# 或显式指定上游 herdr2 仓库目录：
HERDR2_REPO_DIR=/path/to/herdr2 pnpm sync-docs

# 启动本地开发预览服务器（默认 http://localhost:4321）
pnpm dev

# 构建生产静态产物（默认 SITE_URL=https://herdr2.work，输出到 dist/ 并自动生成 Pagefind 搜索索引）
pnpm build

# 本地预览生产构建结果
pnpm preview
```

> **维护说明**：`src/content/docs/architecture/drove.md` 与 `src/content/docs/reference/{commands,machines,templates,security}.md` 为中文站人工维护译本（避免中文路由回退到英文上游原文），上游 `herdr2` 发版更新 CLI 或架构文档时请一并同步更新。

---

## 部署指南

执行 `pnpm build`（或 `SITE_URL=https://herdr2.work pnpm build`）后，所有静态产物均位于 `dist/` 目录中。

### 方式一：GitHub Pages 自动部署（当前主站方案）

仓库 [`yuandaimaahao/herdr2-website`](https://github.com/yuandaimaahao/herdr2-website) 内置 GitHub Actions 自动部署流水线（[`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml)）：

1. 每次推送到 `main` 分支（或手动触发 `workflow_dispatch`），流水线自动安装依赖、运行 `pnpm build` 并将 `dist/` 发布至 GitHub Pages。
2. 通过 [`public/CNAME`](./public/CNAME) 自动绑定自定义域名 **`herdr2.work`**，并启用全站 HTTPS。

### 方式二：阿里云 OSS 静态网站托管 + CDN / ESA

1. 在阿里云对象存储 **OSS** 创建 Bucket，开启「静态页面托管」：
   - 默认首页：`index.html`
   - 开通子目录首页（支持 `/guide/`、`/en/guide/` 自动命中对应 `index.html`）
   - 默认 404 页：`404.html`
2. 使用 `ossutil` 将构建产物同步至 Bucket：
   ```bash
   SITE_URL=https://herdr2.work pnpm build
   ossutil cp -rf dist/ oss://your-bucket-name/ --update
   ```
3. 绑定自定义域名（如 `herdr2.work`）并开启 **阿里云 CDN / ESA** 与 HTTPS 证书即可。

### 方式三：云服务器 + Nginx

将 `dist/` 同步至服务器目录（如 `/var/www/herdr2-website`），参考仓库中的 [`deploy/nginx.conf`](./deploy/nginx.conf)（默认示例域名 `herdr2.work`）配置 Nginx 并重载即可：

```bash
rsync -avz --delete dist/ root@your-server-ip:/var/www/herdr2-website/
```
