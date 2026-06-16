# Mission · Mermaid（use 模式）

> 这是 skill 推断的目标初稿，不对请改。

Mermaid 用 Markdown 风格的文本生成流程图、时序图、甘特图、类图、状态图、饼图、Git 图、C4 图等，在浏览器里渲染成 SVG。本课程的目标是 **学会使用 Mermaid，并能从中抽取一个可复用的 HTML 模板**——把「用文本把结构/流程讲清楚」这件事固化成一份随手就能用的资产。

---

## Why（为什么学它）

- 文档会腐烂，图尤其容易腐烂。Mermaid 让图变成可写进文档、可版本管理、可 diff 的文本。
- 非程序员也能用 Live Editor 生成图；开发者可以把它嵌进 HTML / README / Markdown。
- GitHub 等平台原生渲染 ` ```mermaid ` 代码块，零配置就能在文档里出图。
- 一份带 CDN 的「单文件 HTML 图表查看器」可复用：贴任意 mermaid 文本即可渲染。

## Success looks like（成功的样子）

学完整套课程后，你应该能：

1. **跑起来**：从零写一个单文件 HTML，引入 mermaid ESM CDN，看到第一张流程图在浏览器里渲染成 SVG。
2. **写出主流图**：照着骨架写出流程图、时序图、甘特图、饼图、状态图。
3. **调到满意**：用 `mermaid.initialize` 切主题、用 `themeVariables` 改配色。
4. **导出与复用**：用 `mmdc` 命令把文本导成 SVG/PNG；把第一课的 HTML 固化成可复用的「图表查看器」模板。

## Constraints（约束）

- **只用本地调研 JSON 的事实**：命令、参数、CDN 链接、语法都来自 `mermaid-js-mermaid.json`，不编造。
- 命令 / 代码 / 路径保留英文；其余文字全中文。
- 每课单一紧密目标，开头关联回本 Mission，结尾 3 题操作型测验。
- 代码示例直接取自 research 的 `install` / `minimalExample` / `keySyntaxOrApis`。

## Out of scope（不在范围内）

- 源码原理与内部实现（那是 internals 模式的事，本课程是 use 模式）。
- 主题深度自定义、插件开发、第三方 Mermaid 集成的细节。
- 在沙箱 / 安全策略下的进阶 XSS 防护工程（只点一句 `securityLevel` 的存在）。
- 实验性图（mindmap 等）只提一句，不展开。
