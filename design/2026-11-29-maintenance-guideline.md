# aswritten 项目维护指南

> 项目：JerryLiangzh/aswritten
>
> 定位：纯前端、单文档、静态部署的 Markdown 在线编辑器，内置 LaTeX 公式支持
>
> 文档用途：帮助接手维护者快速理解项目结构、运行机制与扩展点

## 目录

1. [项目是什么](#一项目是什么)
2. [技术栈与常用命令](#二技术栈与常用命令)
3. [文件结构与各自职责](#三文件结构与各自职责)
4. [关键运行机制](#四关键运行机制)
5. [新增功能该改哪里](#五新增功能该改哪里)
6. [需要注意的坑](#六需要注意的坑)

---

## 一、项目是什么

一个**纯前端、单文档、静态部署的 Markdown 在线编辑器**，内置 LaTeX 公式支持。没有后端、没有用户系统、没有云同步，数据只存在浏览器 `localStorage`。

核心功能：

- **Vditor 分屏编辑**（`sv` 源码模式，左编辑右预览）+ KaTeX 公式渲染
- **公式助手面板**：130 个公式项（常用/希腊字母/运算符/模板）+ 颜色字号样式，能识别光标在正文、公式、行内代码、代码块中的位置
- **本地自动保存**：300ms 防抖 + Web Locks 跨标签页互斥 + 乐观冲突检测
- **Markdown 导入导出**：限 `.md`/`.markdown`、10 MiB、严格 UTF-8
- **安全加固**：CSP、sanitize、禁用 Mermaid/ECharts 等主动渲染器、预览链接协议白名单

明确**没有**实现的能力：用户系统、后端 API、云同步、多文档管理、IndexedDB、协同编辑、路由/状态管理框架、Service Worker 离线缓存、CI 自动部署。

## 二、技术栈与常用命令

### 技术栈

| 类别 | 技术 |
|---|---|
| 语言 | TypeScript（strict）+ 原生 DOM（无框架） |
| 编辑器 | Vditor 4.0.1 |
| 构建 | Vite 8 + vite-plugin-static-copy |
| 单元测试 | Vitest |
| 浏览器测试 | Playwright（Chromium） |
| 部署 | Cloudflare Workers Static Assets（Wrangler） |

Node 版本要求：**≥22.12.0**。依赖版本由 `package-lock.json` 固定，务必使用 `npm ci`。

### 常用命令

```bash
npm ci                      # 安装（务必用 ci，lockfile 固定了依赖）
npm run dev                 # 开发服务器
npm test                    # Vitest 单元测试
npm run test:e2e            # Playwright e2e（需先 npx playwright install chromium）
npm run build               # = tsc --noEmit + vite build + check-dist.mjs 资源校验
npm run verify              # 完整验证：单测 → 开发 e2e → 构建 → 生产 e2e
npx wrangler deploy         # 部署到 Cloudflare（dist 目录，纯静态资产）
```

### TypeScript 约定

- `strict: true`、`noUnusedLocals`、`noUnusedParameters`、`noFallthroughCasesInSwitch`
- `moduleResolution: "Bundler"`、`isolatedModules: true`、`noEmit: true`（tsc 只做类型检查）
- 检查范围包括 `src`、`tests`、`e2e` 和三份配置；`scripts/check-dist.mjs` 不在检查范围内
- 项目**没有** ESLint / Prettier / 覆盖率配置

## 三、文件结构与各自职责

### 根目录与配置

| 文件 | 作用 |
|---|---|
| `index.html` | 页面骨架 + **CSP 策略** + 所有固定 DOM 节点（工具栏、状态区、编辑器/公式/文档容器），加载 Vditor 图标和 `src/main.ts` |
| `package.json` | scripts 与依赖 |
| `vite.config.ts` | 构建配置，按白名单复制 Vditor 资源到 `dist/vditor/dist` |
| `tsconfig.json` | 严格类型检查配置 |
| `wrangler.jsonc` | Cloudflare 静态资产部署配置（SPA fallback），无 Worker 代码 |
| `playwright.config.ts` | 开发模式 e2e 配置（默认 127.0.0.1:5173，自动启动 Vite） |
| `playwright.production.config.ts` | 生产预览 e2e 配置（默认 4173，项目名 `production`） |
| `scripts/vditor-assets.json` | Vditor 资源复制**白名单 + 预算**（≤360 文件、≤7 MiB） |
| `scripts/check-dist.mjs` | **构建门禁**：核对 dist 中 Vditor 产物与白名单一致，缺失/越界/超预算则构建失败 |
| `.github/workflows/verify.yml` | CI：npm ci → verify → `npm audit --audit-level=high`，不自动部署 |
| `README.md` | 项目简介与基础命令 |
| `LICENSE` | MIT |

### src/（13 个文件，共约 1800 行）

| 文件 | 职责 |
|---|---|
| `src/main.ts`（356 行） | **应用总装**：启动流程、保存状态机（dirty/冲突/队列/版本号）、跨标签页 storage 事件、导入导出、公式面板与使用文档挂载。**改保存行为必改这里** |
| `src/styles.css`（341 行） | 全部样式，含 760px 以下移动端抽屉布局 |
| `src/editor/types.ts` | `EditorAdapter` 接口 + `EditorSnapshot`/`TextChange` 类型——**编辑器与公式模块之间的隔离边界** |
| `src/editor/vditorAdapter.ts` | `createVditorAdapter()`：Vditor 初始化（`cdn: '/vditor'` 同源资源）、禁用危险渲染器、链接安全拦截；适配器用 `textarea.setRangeText` 应用变更 |
| `src/editor/testBridge.d.ts` | 声明 `window.__editorAdapterForTest`，仅 DEV 模式暴露给 e2e 用 |
| `src/persistence/documentStore.ts` | localStorage 读写：固定键 `aswritten:document:v1`，值为**裸 Markdown 字符串**（无 JSON/版本字段）；`saveDocumentExclusive()` 用 Web Lock 排他写入 |
| `src/files/markdownFile.ts` | 导入校验（扩展名/大小/UTF-8 fatal 解码）+ Blob 导出下载 |
| `src/docs/usage.ts` | 内置使用文档的 7 个章节 Markdown 原文 |
| `src/formula/catalog.ts` | **纯数据**：130 个公式项 + 8 个样式，新增公式主要改这里 |
| `src/formula/context.ts` | 轻量扫描器：判断光标在 `inline`/`block`/`text`/`code`/`unknown`（UTF-16 索引，非完整 Markdown 解析器） |
| `src/formula/insert.ts` | 纯函数：快照 → `TextChange`，处理公式包装、选区替换、跨边界保护、样式局部作用域 |
| `src/formula/FormulaPanel.ts` | 面板 DOM 与事件，只依赖 `EditorAdapter` 接口，不直接碰 Vditor |
| `src/formula/types.ts` | 公式相关类型（`FormulaMode`/`FormulaContext`/`FormulaItem`/`FormulaStyle`） |

### 测试

| 目录 | 内容 |
|---|---|
| `tests/persistence/documentStore.test.ts` | 存储冲突/异常/无 Web Locks 拒绝写入 |
| `tests/files/markdownFile.test.ts` | 文件校验与下载清理 |
| `tests/formula/context.test.ts` | 公式上下文边界、转义、代码块、UTF-16 |
| `tests/formula/insert.test.ts` | 插入文本与光标位置、跨边界保护、样式作用域 |
| `e2e/editor.spec.ts` | 真实 Vditor/KaTeX 集成、保存恢复、导入导出、双标签页冲突 |
| `e2e/security.spec.ts` | XSS sanitize、危险渲染器、安全链接、同源资源 |
| `e2e/beforeunload.spec.ts` | 未保存离页提示且不直接写缓存 |
| `e2e/saveStatus.spec.ts` | 保存中继续编辑的状态竞争 |
| `e2e/storageFallback.spec.ts` | 无 Web Locks 时停止自动保存 |

**单元测试是纯逻辑测试**（不起浏览器），**e2e 覆盖真实集成**。二者互补。

## 四、关键运行机制

### 启动流程

```text
index.html（加载 Vditor 图标 + src/main.ts）
  └─ main.ts 导入 CSS、获取 DOM、挂载使用文档
       └─ bootstrap() → createVditorAdapter()（Promise）
            └─ Vditor after 回调 → 找到 textarea → 返回适配器
                 └─ 启用导入/导出/公式按钮
                      └─ 加载缓存文档 → 注册输入监听
```

要点：先挂使用文档（不依赖编辑器）；**缓存恢复在注册 input 监听之前**，避免恢复动作被当成用户编辑；初始化超 20 秒仅提示"仍在等待"，不会 reject。

### 自动保存

```text
输入 → 标脏 + editVersion++ → 300ms 防抖
  → 页面内 saveQueue 串行 → Web Lock 排他
    → 比较缓存与 expectedValue 一致才写入
      → 成功后再次比较编辑器内容，判断是否仍 dirty
```

保存途中继续输入不会被误报"已保存"。页面内队列保证同一页多个保存不并发；Web Lock + expectedValue 保证跨标签页不静默覆盖。

### 公式插入

```text
面板点击 → adapter.getSnapshot() → buildFormulaInsertion()
  → （内部调 detectFormulaContext()）→ 返回纯数据 TextChange
    → adapter.applyChange()（setRangeText + 派发 input 事件 → 触发自动保存）
      → vditor.renderPreview() → 恢复焦点
```

`FormulaPanel` 只依赖 `EditorAdapter` 接口，`insert.ts` 只处理字符串——这让公式逻辑可脱离浏览器单测。

### 导入导出

- **导入**：确认替换 → 校验扩展名/大小 → `TextDecoder('utf-8', {fatal:true})` → 异步读取期间若 `editVersion` 变化则取消 → 成功后 setValue + 立即保存
- **导出**：Blob（`text/markdown;charset=utf-8`）→ 临时 `<a download>` 点击 → 1 秒后 revokeObjectURL
- 冲突时提供"导出 `document-backup.md` 并刷新"

### 跨标签页与冲突

- 监听 `storage` 事件（仅 `key === documentKey`）
- 当前页有未保存修改 → 进入冲突状态，显示"导出备份并刷新"，**不覆盖**
- 当前页干净 → 直接采用其他页内容（`newValue === null` 视为空文档）

## 五、新增功能该改哪里

| 需求 | 修改点 |
|---|---|
| 新增一个公式 | 只改 `src/formula/catalog.ts` 加一项（id 唯一、`\\` 转义、确认 KaTeX 支持）；想进"常用"页再改 `FormulaPanel.ts` 的 `featuredIds` |
| 新增公式分类/样式 | `formula/types.ts` 联合类型 + `catalog.ts` + `FormulaPanel.ts` 的 tab/label 映射 + `styles.css` 布局 + e2e 精确断言 |
| 改公式包装/光标逻辑 | `formula/insert.ts` + `context.ts`，**务必补边界单测**（代码块、转义、未闭合、跨边界选区） |
| 改编辑器配置/工具栏 | `editor/vditorAdapter.ts`，同时检查 CSP、sanitize 和所需静态资源 |
| 给公式/UI 加编辑器能力 | 先扩 `editor/types.ts` 接口，再在适配器实现——**不要让其他模块直接持有 Vditor 实例** |
| 改保存逻辑 | `documentStore.ts`（底层读写/锁）+ `main.ts`（dirty、队列、`editVersion`、`importOperationId` 等状态机），两者配套改 |
| 换存储格式/多文档/IndexedDB | 属**系统性重构**：键名 v1 无迁移器，需重做冲突语义、跨标签页通知、启动恢复 |
| 新增 UI 面板 | 参考 FormulaPanel：`index.html` 加容器 + 新模块 + `main.ts` 挂载 + CSS，注意 `hidden`/`aria-expanded`/焦点恢复/`pointerdown` 防失焦 |
| 修改使用文档 | `src/docs/usage.ts`（注意 main.ts 里的简化渲染器只支持段落/列表/行内反引号/`~~~` 代码块） |
| 新增 Vditor 运行资源 | `scripts/vditor-assets.json` 白名单，`npm run build` 会自动校验 |
| 接第三方脚本/API/iframe | 必须先改 `index.html` 的 CSP（目前 `script-src 'self'`、`connect-src 'self'`） |

### 新增 UI 时的安全约定

- 动态文本用 `textContent`/TextNode，不拼不可信 `innerHTML`
- 操作选区的按钮在 `pointerdown` 阶段阻止默认焦点切换
- 操作结束恢复编辑器焦点
- 面板关闭同步 `hidden` 与触发按钮 `aria-expanded`
- CSS 给面板设 `display: flex/block` 时，补 `[hidden] { display: none; }`
- 保留生产构建不暴露 DEV testBridge 的约束

## 六、需要注意的坑

1. **无 Web Locks 的浏览器会完全禁用自动保存**——这是有意设计，不是 bug。
2. **beforeunload 只提示不保存**，hidden 时的异步保存不保证完成；导出备份是最后保障。
3. 导入上限 10 MiB，但 localStorage 配额可能更小——合法文件也可能保存失败（会提示导出，属预期降级）。
4. 升级 Vditor 时三样东西要一起审：`vditor-assets.json` 白名单（build 会卡）、sanitize/危险渲染器行为（跑 `e2e/security.spec.ts`）、CSP。
5. 工具栏里的 `upload`、`record` 没有后端支持，未验证，考虑移除。
6. 资源路径全是根路径（`/vditor`、无 Vite `base`），**部署到子路径需要额外改造**。
7. `check-dist.mjs` 只校验文件集合与体积预算，**不校验 hash/内容**，不是供应链完整性校验器。
8. 公式扫描器不是完整 Markdown AST，新增 `\(...\)` 等语法要显式扩展并补测试。
9. 自托管 ≠ 完全离线：`img-src` 允许任意 HTTPS 图片，含远程图片的文档仍会产生外部请求。
10. Wrangler 未纳入 devDependencies，部署工具版本未被 lockfile 固定。
11. 改保存逻辑时，`main.ts` 里这些状态变量必须一起考虑：`lastPersistedDocument`、`hasUnsavedChanges`、`hasSaveConflict`、`cacheReadFailed`、`saveQueue`、`editVersion`、`importOperationId`、`saveTimer`。

---

## 接手上手第一步

Node 22.12+ 环境执行：

```bash
npm ci
npx playwright install --with-deps chromium
npm run verify
```

全绿即说明环境就绪，可以开始开发。
