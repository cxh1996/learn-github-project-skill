# Resources · Mermaid 官方资料清单

> 所有事实来自本地调研 `mermaid-js-mermaid.json`。下表列出官方资料 + 「覆盖什么 / 何时查」。

## 官方资料

| 资料 | 链接 | 覆盖什么 / 何时查 |
|---|---|---|
| **GitHub 仓库** | https://github.com/mermaid-js/mermaid | 项目主页、安装、版本、issue。当你想确认最新版本号、看 README 的安装示例、报 bug 时查。 |
| **Live Editor（在线编辑器）** | https://mermaid.live/ | 浏览器里实时编辑预览、切主题、导出。当你不想搭环境、只想快速试一段文本时用——「5 分钟出图」的非编程路径。 |
| **官方语法参考** | https://mermaid.js.org/intro/syntax-reference.html | 所有图类型的语法文档。当你写某种图忘了语法、想查细节（节点形状、连线类型、loop/alt 等）时查——本课程的首选权威资料。 |
| **Mermaid CLI 仓库** | https://github.com/mermaid-js/mermaid-cli | 命令行 `mmdc` 的安装与参数。当你想把文本批量导成 SVG/PNG、或写进构建脚本时查。 |

## 调研要点沉淀

- **HTML 输出机制**：引入 mermaid CDN 脚本后，页面里的 `<div class='mermaid'>…</div>` 或 `<pre class='mermaid'>` 会在浏览器端被解析成 SVG 图表；也可用 CLI 导出 SVG/PNG。GitHub / 很多 Markdown 工具内置渲染。
- **三种使用方式**：
  1. 浏览器直用 CDN（`mermaid@11` 的 ESM 版 `mermaid.esm.min.mjs`，走 `module` 导入）。
  2. npm 安装到项目：`npm install mermaid`。
  3. CLI 导出：`npm install -g @mermaid-js/mermaid-cli`（命令 `mmdc`）。
- **最小样例**：`mermaid.initialize({ startOnLoad: true })` 后，`<pre class='mermaid'>` 里的 `flowchart LR` 文本会被自动渲染。
- **核心 API/语法**：`flowchart LR/TD`、`sequenceDiagram`、`gantt`、`pie`、`stateDiagram-v2`、`classDiagram` / `gitGraph` / `journey` / `C4Context` / `mindmap(实验)`；`mermaid.initialize(config)`（`theme` / `themeVariables` / `startOnLoad` / `securityLevel`）；CLI `mmdc -i input.mmd -o out.svg -t dark`。
- **易踩的坑（gotchas）**：
  - 公共站点渲染用户输入有 XSS 风险，可用 `securityLevel:'sandbox'` 在 iframe 沙箱里渲染（会损失部分交互）。
  - CDN 用 ESM 版（`mermaid.esm.min.mjs`）走 `module` 导入；老版本用 `mermaid.min.js` + 全局 `mermaid`。
  - GitHub 原生渲染 ` ```mermaid ` 块，无需任何脚本。
- **可复用模式**：
  1. 一个带 CDN 的「单文件 HTML 图表查看器」模板：把任意 mermaid 文本贴进 `<pre class='mermaid'>` 即可渲染，支持主题切换。
  2. 把流程图/时序图/架构图做成可参数化片段（节点用占位符 `{{A}}/{{B}}`）。
  3. GitHub README / 文档里直接用 ` ```mermaid ` 代码块零配置渲染。

## 本课程派生模板

- `templates/flowchart-diagram/`（在第 4 课产出）：一个 standalone HTML，内嵌 mermaid ESM CDN，提供 `<pre class='mermaid'>` 占位区 + 一段示例 flowchart，带注释说明如何替换文本与换主题。可作为「把任何结构/流程讲清楚」的通用图表模板。
