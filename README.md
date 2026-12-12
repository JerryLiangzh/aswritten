# aswritten

**aswritten** is read as "**As Written**", an abbreviation of <span title='Yes, it comes from Honkai: Star Rail'>"**As I've Written**"</span>

A simple markdown online editor with built-in latex support

---

**本项目已于 2026-12-12 停止维护，功能冻结，不再新增特性。本仓库作为个人项目记录保留。现有代码仍可使用。**

在线版仍可使用：<https://aswritten.kusanali.top>

## 项目定位

aswritten 是一个因个人需求而开发的轻量网页 Markdown 编辑器，主要面向**同时包含 Markdown 正文和 LaTeX 公式**的写作场景。

它并不是 VS Code 的替代品。原本的个人工作流是：

- 普通 Markdown 直接在 VS Code 中编写；
- 需要公式面板时，在 aswritten 中写作并预览，再将 Markdown 粘贴回 VS Code；
- 正式的文件管理与后续写作仍在 VS Code 中完成。

开发 aswritten 的初衷，是将类似 [LaTeXLive](https://www.latexlive.com/) 的可点击公式面板与常见 Markdown 编辑器的边编辑边预览结合在同一个页面中，同时避免安装专门的桌面软件或 VS Code 插件以保持轻量化。

因此，项目在功能范围上保持克制，不包含账号体系、云同步、多人协作或完整的 LaTeX 文档编译能力等。

## 已实现功能

- 基于 Vditor 的 Markdown 源码编辑与分屏预览；
- 基于 KaTeX 的行内公式和独立公式渲染；
- 公式助手，提供常用符号、希腊字母、运算符和公式模板；
- 在光标处插入行内或独立公式，并保留后续编辑所需的正确光标位置；
- 公式颜色与相对字号设置，支持包裹当前选区；
- Markdown 文件导入与导出；
- 浏览器本地自动保存与文档恢复；
- 多标签页修改同步、写入冲突检测和离开页面前的未保存提醒；
- 内置使用文档、单元测试和端到端测试；
- Vditor 静态资源自托管，可构建为纯静态站点部署。

## 停止维护的原因

开发 aswritten 之前，我已经知道 LaTeXLive，但当时不知道 VS Code 原生支持通过 `Ctrl+K V` 打开侧边 Markdown 预览。

当时为了同时获得：

1. Markdown 的边编辑边预览；
2. 可以点击插入公式的 LaTeX 公式面板；

选择通过 Vibe coding 实现 aswritten，将这两种能力整合起来。

后来发现，VS Code 的原生预览已经能够满足第一项需求，LaTeXLive 则已经满足第二项需求。现在需要编写带公式的 Markdown 时，可以直接在 VS Code 中使用 `Ctrl+K V`，再从 LaTeXLive 选择公式并复制回来。

由于正文始终保留在 VS Code 中，现在只需要复制单个公式，不再需要将整篇文档从网页编辑器中转回 VS Code。两者组合已经覆盖了 aswritten 的核心价值，而且工作流更直接。

鉴于实际需求已经被更简单的现有工具组合覆盖，故决定停止维护 aswritten。本项目仅作为当时的个人需求实践、项目文档设计、代码记录和参考实现保留。

## Requirements

- Node.js >= 22.12.0

## Development

```bash
npm ci
npm run dev        # Vite dev server at http://127.0.0.1:5173
```

## Verification

```bash
npm run typecheck  # tsc --noEmit (strict)
npm test           # Vitest unit tests
npm run test:e2e   # Playwright (Chromium); installs via: npx playwright install chromium
npm run verify     # unit tests + production build + e2e
```

## Build & Deploy

```bash
npm run build      # outputs to dist/ (vditor assets are self-hosted under dist/vditor)
```

Deployment targets Cloudflare Workers static assets (see `wrangler.jsonc`):

```bash
npx wrangler deploy
```

## Storage

Documents are persisted to `localStorage` under `aswritten:document:v1`.
Cross-tab saves are serialized with the Web Locks API. If Web Locks is unavailable, automatic saving is disabled to avoid non-atomic cross-tab writes; use `导出 Markdown` to back up your work.
