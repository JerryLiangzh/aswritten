# Markdown 与 LaTeX 公式助手一体化编辑器实施计划

> **执行代理：** 按任务顺序实施，每个任务先写失败测试，再写最小实现并运行验证。步骤使用复选框跟踪。当前工作区不是 Git 仓库，不创建 Git 提交。

**目标：** 构建一个纯静态、以 Markdown 为唯一编辑区、支持 LaTeX 符号和模板快捷插入的编辑器。

**架构：** Vite + TypeScript 应用通过独立适配器接入 Vditor 分屏模式；公式上下文和文本变更由无 DOM 依赖的纯函数处理，面板只消费公式目录并提交变更。文档只保存到 localStorage，并支持 `.md` 导入导出。

**技术栈：** TypeScript、Vite、Vditor、KaTeX、Vitest、Playwright、Nginx。

## 全局约束

- 使用 Vditor `sv` 分屏模式和 KaTeX，不引入 React、Vue、CodeMirror 或第二套 Markdown 解析器。
- 只有一个 Markdown 编辑区，不实现公式编辑弹窗、独立公式输入框或第二份公式预览。
- 字号和颜色直接写入 LaTeX，不实现全局公式缩放或“仅预览”样式。
- 行内／独立模式只影响新插入内容，不批量改写已有公式。
- 当前文档使用 localStorage，支持 `.md` 导入导出，不包含账号、数据库或云端同步。
- 运行资源全部自托管，生产构建不得请求公共 CDN。
- Node.js 使用 22.12 或更高版本；依赖版本以 npm 生成的 `package-lock.json` 为准。
- 除 Vditor 适配器外，任何模块不得访问 Vditor 内部 DOM 或私有字段。
- 当前目录不是 Git 仓库，不执行 `git commit`。

## 文件结构

```text
/
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
├── playwright.config.ts
├── Dockerfile
├── compose.yaml
├── deploy/nginx.conf
├── src/
│   ├── main.ts
│   ├── styles.css
│   ├── editor/types.ts
│   ├── editor/vditorAdapter.ts
│   ├── formula/types.ts
│   ├── formula/context.ts
│   ├── formula/insert.ts
│   ├── formula/catalog.ts
│   ├── formula/FormulaPanel.ts
│   ├── persistence/documentStore.ts
│   ├── files/markdownFile.ts
│   └── docs/usage.ts
├── tests/
│   ├── formula/context.test.ts
│   ├── formula/insert.test.ts
│   ├── persistence/documentStore.test.ts
│   └── files/markdownFile.test.ts
└── e2e/editor.spec.ts
```

---

### Task 1: 建立项目并验证 Vditor 源码选区桥接

**Files:**
- Create: `package.json`, `tsconfig.json`, `vite.config.ts`, `index.html`
- Create: `src/main.ts`, `src/styles.css`
- Create: `src/editor/types.ts`, `src/editor/vditorAdapter.ts`
- Create: `playwright.config.ts`, `e2e/editor.spec.ts`

**Interfaces:**
- Produces: `EditorAdapter`，后续所有编辑器操作只能通过该接口。
- Produces: `EditorSnapshot { text, from, to }` 和 `TextChange { from, to, insert, cursor? }`。

- [ ] **Step 1: 写入项目配置和失败浏览器测试**

`package.json` 先写入以下脚本，再执行 npm 安装生成锁文件：

```json
{
  "name": "markdown-latex-editor",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:e2e": "playwright test",
    "verify": "npm run test && npm run build && npm run test:e2e"
  }
}
```

```bash
npm install vditor
npm install -D vite typescript vitest @playwright/test vite-plugin-static-copy
npx playwright install chromium
```

`e2e/editor.spec.ts` 首个测试：

```ts
import { expect, test } from '@playwright/test'

test('分屏编辑器可输入并桥接源码选区', async ({ page }) => {
  await page.goto('/')
  const source = page.locator('#editor textarea')
  await expect(source).toBeVisible()
  await source.fill('前 $\\alpha$ 后')
  await source.evaluate((element: HTMLTextAreaElement) => {
    element.focus()
    element.setSelectionRange(4, 10)
  })
  await expect(page.locator('[data-testid="selection-debug"]')).toHaveText('4:10')
  await expect(page.locator('.vditor-reset')).toContainText('前')
})
```

`playwright.config.ts`：

```ts
import { defineConfig } from '@playwright/test'

const baseURL = process.env.PLAYWRIGHT_BASE_URL ?? 'http://127.0.0.1:5173'

export default defineConfig({
  testDir: './e2e',
  use: { baseURL },
  webServer: process.env.PLAYWRIGHT_BASE_URL ? undefined : {
    command: 'npm run dev -- --host 127.0.0.1',
    url: baseURL,
    reuseExistingServer: !process.env.CI,
  },
})
```

- [ ] **Step 2: 运行测试，确认因应用尚未实现而失败**

```bash
npm run test:e2e -- --grep '分屏编辑器可输入'
```

预期：`#editor textarea` 不可见，测试失败。

- [ ] **Step 3: 实现适配器和最小编辑器页面**

`src/editor/types.ts`：

```ts
export interface EditorSnapshot {
  text: string
  from: number
  to: number
}

export interface TextChange {
  from: number
  to: number
  insert: string
  cursor?: number
}

export interface EditorAdapter {
  getSnapshot(): EditorSnapshot
  getValue(): string
  setValue(value: string): void
  applyChange(change: TextChange): void
  focus(): void
  onInput(callback: (value: string) => void): void
}
```

适配器在 Vditor `after` 回调中定位 `#editor textarea`，只通过标准 `HTMLTextAreaElement.selectionStart/selectionEnd` 读取选区。`getSnapshot()` 使用 `vditor.getValue()` 获取全文；`applyChange()` 用 `setRangeText()` 应用变更、恢复选区，再派发 `input` 事件，最后调用 `vditor.renderPreview()`。找不到源文本框时抛出明确错误，不在其他模块尝试备用私有接口。

`src/main.ts` 初始化：

```ts
import Vditor from 'vditor'
import 'vditor/dist/index.css'
import './styles.css'

const editor = new Vditor('editor', {
  mode: 'sv',
  cache: { enable: false },
  preview: {
    mode: 'both',
    markdown: { sanitize: true, inlineMath: true },
    math: { engine: 'KaTeX' },
  },
  after: () => {
    const source = document.querySelector<HTMLTextAreaElement>('#editor textarea')
    if (!source) throw new Error('Vditor SV 源码输入区不可用')
    const debug = document.querySelector<HTMLElement>('[data-testid="selection-debug"]')!
    const update = () => { debug.textContent = `${source.selectionStart}:${source.selectionEnd}` }
    source.addEventListener('select', update)
    source.addEventListener('keyup', update)
    source.addEventListener('click', update)
  },
})

void editor
```

`index.html` 提供 `#editor` 和 `selection-debug`；`vite.config.ts` 使用 `vite-plugin-static-copy` 将 `node_modules/vditor/dist/*` 复制到输出目录的 `vditor/`，Vditor 的 `cdn` 设置为 `/vditor`。

- [ ] **Step 4: 验证选区桥接和静态资源**

```bash
npm run typecheck
npm run test:e2e -- --grep '分屏编辑器可输入'
```

预期：类型检查通过，测试通过，网络请求中不出现 `unpkg.com` 或 `jsdelivr.net`。若当前 Vditor SV 不存在可用的源码 textarea，则停止后续任务并重新评审适配方案，不绕过该限制。

---

### Task 2: 用纯函数实现公式上下文与插入规则

**Files:**
- Create: `src/formula/types.ts`, `src/formula/context.ts`, `src/formula/insert.ts`
- Test: `tests/formula/context.test.ts`, `tests/formula/insert.test.ts`

**Interfaces:**
- Consumes: `EditorSnapshot`, `TextChange`。
- Produces: `detectFormulaContext(text, offset)`。
- Produces: `buildFormulaInsertion(snapshot, latex, mode)`。
- Produces: `buildStyleChange(snapshot, style, mode)`。

- [ ] **Step 1: 写上下文和插入失败测试**

```ts
import { describe, expect, it } from 'vitest'
import { detectFormulaContext } from '../../../src/formula/context'

describe('detectFormulaContext', () => {
  it.each([
    ['普通 $x + y$ 文本', 5, 'inline'],
    ['$$\nx + y\n$$', 3, 'block'],
    ['普通文本', 2, 'text'],
    ['`$x$`', 3, 'code'],
    ['```\n$x$\n```', 6, 'code'],
    ['价格 \\$5', 6, 'text'],
  ])('识别 %s', (text, offset, expected) => {
    expect(detectFormulaContext(text, offset as number)).toBe(expected)
  })
})
```

插入测试必须覆盖：

```ts
expect(buildFormulaInsertion(
  { text: '正文', from: 2, to: 2 }, '\\alpha', 'inline',
)).toEqual({ from: 2, to: 2, insert: '$\\alpha$', cursor: 9 })

expect(buildFormulaInsertion(
  { text: '$x$', from: 1, to: 1 }, '\\alpha', 'inline',
).insert).toBe('\\alpha')

expect(buildFormulaInsertion(
  { text: '', from: 0, to: 0 }, '\\frac{a}{b}', 'block',
).insert).toBe('$$\n\\frac{a}{b}\n$$')

expect(buildStyleChange(
  { text: '$x+y$', from: 1, to: 4 },
  { kind: 'color', value: 'red' }, 'inline',
).insert).toBe('{\\color{red} x+y}')
```

- [ ] **Step 2: 运行测试并确认模块不存在导致失败**

```bash
npm run test -- tests/formula
```

预期：FAIL，无法加载 `formula/context` 和 `formula/insert`。

- [ ] **Step 3: 实现最小纯函数**

`src/formula/types.ts` 固定公共类型：

```ts
export type FormulaMode = 'inline' | 'block'
export type FormulaContext = FormulaMode | 'text' | 'code' | 'unknown'

export interface FormulaItem {
  id: string
  label: string
  latex: string
  group: 'common' | 'greek' | 'operator' | 'template'
}

export interface FormulaStyle {
  kind: 'color' | 'size'
  value: 'red' | 'blue' | 'green' | 'small' | 'large' | 'Large' | 'huge' | 'Huge'
}
```

上下文扫描按 UTF-16 偏移工作，与 textarea 的 `selectionStart` 一致。扫描时依次识别 fenced code、反引号代码、反斜杠转义、`$$` 和 `$`；不先转换成字符数组，以免光标偏移发生变化。

插入函数统一返回 `TextChange`：代码区域和无法判断的上下文只插入原始片段；公式内部不补分隔符；普通文本按模式包装。样式有选区时替换选区为 `{命令 选区}`；无选区时插入带空格的 `{命令 }` 并将光标放在空格后，不在公式内时再补当前模式的公式分隔符。

- [ ] **Step 4: 运行纯函数测试**

```bash
npm run test -- tests/formula
```

预期：上下文、符号、模板、样式和非法分隔符测试全部通过。

---

### Task 3: 实现数据驱动公式面板

**Files:**
- Create: `src/formula/catalog.ts`, `src/formula/FormulaPanel.ts`
- Modify: `src/main.ts`, `src/styles.css`
- Test: `e2e/editor.spec.ts`

**Interfaces:**
- Consumes: `FormulaItem`, `FormulaMode`, `buildFormulaInsertion`, `EditorAdapter`。
- Produces: `mountFormulaPanel(container, adapter)`，返回 `{ destroy(): void }`。

- [ ] **Step 1: 添加失败端到端测试**

```ts
test('模板直接插入 Markdown 编辑区并更新预览', async ({ page }) => {
  await page.goto('/')
  await page.getByRole('button', { name: '公式助手' }).click()
  await page.getByRole('tab', { name: '模板' }).click()
  await page.locator('[data-formula-id="fraction"]').click()
  const source = page.locator('#editor textarea')
  await expect(source).toHaveValue('$\\frac{a}{b}$')
  await expect(page.locator('.vditor-reset .katex')).toBeVisible()
  await expect(page.getByRole('dialog')).toHaveCount(0)
  await source.fill('$\\frac{a}{b}$')
  await expect(source).toBeFocused()
})
```

再加入以下三个测试：

```ts
test('公式内插入 alpha 不重复美元符', async ({ page }) => {
  await page.goto('/')
  const source = page.locator('#editor textarea')
  await source.fill('$x$')
  await source.evaluate((element: HTMLTextAreaElement) => element.setSelectionRange(1, 1))
  await page.getByRole('button', { name: '公式助手' }).click()
  await page.locator('[data-formula-id="alpha"]').click()
  await expect(source).toHaveValue('$\\alphax$')
})

test('连续插入后面板保持打开且焦点回到源码', async ({ page }) => {
  await page.goto('/')
  const source = page.locator('#editor textarea')
  await page.getByRole('button', { name: '公式助手' }).click()
  await page.locator('[data-formula-id="alpha"]').click()
  await page.locator('[data-formula-id="beta"]').click()
  await expect(page.locator('#formula-panel')).toBeVisible()
  await expect(source).toBeFocused()
  await expect(source).toHaveValue('$\\alpha\\beta$')
})

test('独立模式只影响下一次插入', async ({ page }) => {
  await page.goto('/')
  const source = page.locator('#editor textarea')
  await source.fill('$x$\n')
  await source.evaluate((element: HTMLTextAreaElement) => element.setSelectionRange(4, 4))
  await page.getByRole('button', { name: '公式助手' }).click()
  await page.getByRole('button', { name: '独立', exact: true }).click()
  await page.locator('[data-formula-id="fraction"]').click()
  await expect(source).toHaveValue('$x$\n$$\n\\frac{a}{b}\n$$')
})
```

- [ ] **Step 2: 运行面板测试并确认失败**

```bash
npm run test:e2e -- --grep '模板直接插入|公式内插入|连续插入|下一次插入'
```

预期：找不到“公式助手”按钮，测试失败。

- [ ] **Step 3: 实现目录和面板**

`catalog.ts` 至少包含：常用符号、完整大小写希腊字母、运算符、关系符、箭头，以及 `fraction`、`square-root`、`superscript`、`subscript`、`sum`、`integral`、`limit`、`matrix`、`cases` 模板。每项使用 Task 2 的 `FormulaItem`，例如：

```ts
export const formulaItems: FormulaItem[] = [
  { id: 'alpha', label: 'α', latex: '\\alpha', group: 'greek' },
  { id: 'fraction', label: 'a/b', latex: '\\frac{a}{b}', group: 'template' },
  { id: 'matrix', label: '矩阵', latex: '\\begin{matrix}a&b\\\\c&d\\end{matrix}', group: 'template' },
]
```

`FormulaPanel.ts` 使用 `pointerdown` 的 `preventDefault()` 保护编辑器焦点，点击后读取快照、调用 `buildFormulaInsertion()`、通过适配器应用变更并恢复焦点。分类使用 tab，模式使用“行内／独立”按钮组；面板本身不保存公式文本。

- [ ] **Step 4: 验证面板行为**

```bash
npm run typecheck
npm run test:e2e -- --grep '模板直接插入|公式内插入|连续插入|下一次插入'
```

预期：全部通过，页面没有 dialog，没有第二份公式输入框或预览。

---

### Task 4: 实现文档样式与内置使用文档

**Files:**
- Modify: `src/formula/FormulaPanel.ts`, `src/formula/catalog.ts`
- Create: `src/docs/usage.ts`
- Modify: `src/main.ts`, `src/styles.css`
- Test: `e2e/editor.spec.ts`

**Interfaces:**
- Consumes: `buildStyleChange(snapshot, style, mode)`。
- Produces: 颜色和字号按钮的 `data-style-kind`、`data-style-value` 属性。
- Produces: `usageSections: Array<{ id, title, markdown }>`。

- [ ] **Step 1: 添加失败测试**

```ts
test('颜色作为 LaTeX 写入当前选区', async ({ page }) => {
  await page.goto('/')
  const source = page.locator('#editor textarea')
  await source.fill('$x+y$')
  await source.evaluate((element: HTMLTextAreaElement) => element.setSelectionRange(1, 4))
  await page.getByRole('button', { name: '公式助手' }).click()
  await page.locator('[data-style-kind="color"][data-style-value="red"]').click()
  await expect(source).toHaveValue('${\\color{red} x+y}$')
})

test('使用文档展示语法而不是打开公式编辑器', async ({ page }) => {
  await page.goto('/')
  await page.getByRole('button', { name: '使用文档' }).click()
  await expect(page.locator('#usage-document')).toContainText('行内公式')
  await expect(page.locator('#usage-document')).toContainText('字号与颜色')
})
```

- [ ] **Step 2: 运行并确认样式入口不存在**

```bash
npm run test:e2e -- --grep '颜色作为|使用文档展示'
```

预期：FAIL。

- [ ] **Step 3: 实现样式按钮与文档**

颜色只提供 `red`、`blue`、`green`；字号只提供 `small`、`large`、`Large`、`huge`、`Huge`。按钮只生成 `FormulaStyle` 并调用 `buildStyleChange()`，不修改 CSS 变量。

`usage.ts` 包含 Markdown 基础语法、`$...$` 与 `$$...$$`、模板修改方式、转义美元符、KaTeX 支持范围、字号和颜色作用域，以及公式错误排查。文档显示在 `#usage-document` 内，使用文本和 `<code>`，不嵌入第二个编辑器。

- [ ] **Step 4: 验证样式随源码存在**

```bash
npm run test:e2e -- --grep '颜色作为|使用文档展示'
```

预期：PASS；页面不存在全局公式字号或统一变色控件。

---

### Task 5: 实现本地保存与 Markdown 文件导入导出

**Files:**
- Create: `src/persistence/documentStore.ts`, `src/files/markdownFile.ts`
- Modify: `src/main.ts`
- Test: `tests/persistence/documentStore.test.ts`, `tests/files/markdownFile.test.ts`, `e2e/editor.spec.ts`

**Interfaces:**
- Produces: `loadDocument(storage): string | null`、`saveDocument(storage, value): boolean`。
- Produces: `readMarkdownFile(file): Promise<string>`、`downloadMarkdown(filename, value): void`。

- [ ] **Step 1: 写存储和文件失败测试**

存储测试使用内存 `Storage` 实现，覆盖无缓存、正常读写、读取异常和写入 quota 异常；读取异常不得自动覆盖原值。

文件测试覆盖 UTF-8 中文和公式、拒绝非 `.md`/`.markdown` 扩展名、导出内容包含 `\\frac` 和 `\\color`：

```ts
await expect(readMarkdownFile(new File(['# 标题\n$\\alpha$'], 'note.md', {
  type: 'text/markdown',
}))).resolves.toBe('# 标题\n$\\alpha$')

await expect(readMarkdownFile(new File(['x'], 'note.txt'))).rejects.toThrow('仅支持 .md 或 .markdown 文件')
```

- [ ] **Step 2: 运行并确认模块不存在**

```bash
npm run test -- tests/persistence tests/files
```

预期：FAIL。

- [ ] **Step 3: 实现存储和文件模块**

存储键固定为 `markdown-latex-editor:document:v1`。`saveDocument()` 返回布尔值，失败时在页面状态栏提示“本地保存失败，请导出 Markdown 备份”，但不清空编辑器。

主应用在 Vditor 初始化后恢复缓存，输入后 300ms 防抖保存；导入前使用确认对话框提示替换当前文档，导出文件名默认为 `document.md`，保留 UTF-8 中文和 LaTeX 原文。

- [ ] **Step 4: 添加并运行刷新恢复及导入导出测试**

Playwright 使用 `download.path()` 读取导出文件，使用 `setInputFiles()` 导入，重新 `reload()` 验证恢复：

```bash
npm run test -- tests/persistence tests/files
npm run test:e2e -- --grep '刷新后恢复|导入导出'
```

预期：全部通过，存储异常时编辑和导出仍可用。

---

### Task 6: 完整回归、资源自托管与安全验证

**Files:**
- Modify: `e2e/editor.spec.ts`, `src/main.ts`, `src/styles.css`
- Modify: `vite.config.ts`

**Interfaces:**
- Consumes: 前面所有公开接口，不新增公式状态。

- [ ] **Step 1: 添加完整失败路径测试**

测试必须包含：未闭合公式不使页面崩溃、代码块中的 `$` 不触发公式上下文、导入 HTML 脚本不执行、窄屏下面板可关闭、网络中无公共 CDN、本地存储禁用时可编辑。

```ts
test('错误公式不会导致页面崩溃', async ({ page }) => {
  await page.goto('/')
  const source = page.locator('#editor textarea')
  await source.fill('前文 $\\frac{a}{$ 后文')
  await expect(page.locator('#editor')).toBeVisible()
  await expect(source).toHaveValue('前文 $\\frac{a}{$ 后文')
})

test('生产资源不依赖公共 CDN', async ({ page }) => {
  const external: string[] = []
  page.on('request', request => {
    if (/unpkg\.com|jsdelivr\.net|cdnjs\.cloudflare\.com/.test(request.url())) external.push(request.url())
  })
  await page.goto('/')
  await page.getByRole('button', { name: '公式助手' }).click()
  expect(external).toEqual([])
})
```

- [ ] **Step 2: 执行完整验证**

```bash
npm run typecheck
npm run test
npm run build
npm run test:e2e
```

预期：所有测试通过，`dist/` 包含应用与 `vditor/` 运行资源，无外部 CDN 请求。

- [ ] **Step 3: 人工浏览器检查**

启动 `npm run preview -- --host 127.0.0.1`，检查：源码与预览分屏、公式模板直接编辑、错误公式局部提示、窄屏抽屉、刷新恢复、导入导出和键盘焦点。发现失败时回到对应模块补回归测试，不用全局 innerHTML 重建编辑器掩盖问题。

---

### Task 7: 提供静态部署配置并验证运行产物

**Files:**
- Create: `Dockerfile`, `compose.yaml`, `deploy/nginx.conf`

**Interfaces:**
- Consumes: `npm run build` 生成的 `dist/`。

- [ ] **Step 1: 写多阶段构建和 Nginx 配置**

`Dockerfile`：

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run test && npm run build

FROM nginx:1.27-alpine
COPY deploy/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
```

`deploy/nginx.conf` 监听 80，静态资源使用缓存，`index.html` 使用 `no-cache`，未知前端路径回退到 `/index.html`。`compose.yaml` 只绑定 `127.0.0.1:8080:80`，不开放数据库或其他端口。

- [ ] **Step 2: 构建并运行容器**

```bash
docker compose build
docker compose up -d
curl -f http://127.0.0.1:8080/
curl -f http://127.0.0.1:8080/vditor/index.min.js
```

预期：两个请求均返回成功，容器只有 Nginx 运行进程。

- [ ] **Step 3: 对容器化页面执行浏览器冒烟测试**

将 Playwright `baseURL` 通过环境变量指向 `http://127.0.0.1:8080`，运行公式插入、字号颜色、本地恢复和导出测试。验证后执行：

```bash
docker compose ps
```

预期：服务健康，浏览器控制台无资源 404，页面不访问公共 CDN。

## 完成标准

- `npm run verify` 全部通过。
- Docker 静态站点可访问且资源无 404、无公共 CDN 请求。
- 符号、模板和样式均直接改变 Markdown 原文，预览自动更新。
- 不存在公式弹窗、独立公式编辑器或全局公式阅读偏好。
- 刷新恢复、导入导出、存储失败和错误公式路径均已验证。
