# Mission · Slidev(use 模式)

> 这是 skill 基于 research 推断的目标初稿，不对请改。

## Why（为什么学它）

Slidev 是面向开发者的 Markdown 演示工具：写一份 `slides.md`，Vite + Vue 3 把它实时渲染成一套可交互的 Web 幻灯片，并能导出 PDF/PPTX/PNG 或构建为可托管的 SPA。

如果你受够了 PPT/Keynote 的对齐地狱，又想要代码高亮、逐行点击讲解、Monaco 实时编辑这类「程序员友好」的演示能力，Slidev 是目前最顺手的选择——内容用纯文本写，版本控制友好，产物是一套标准 Web 应用。

本课程目标 = **学会用 Slidev 写一套技术演讲幻灯片**，并且**从中抽取一份可复用的 HTML/Markdown 骨架模板**，下次开新分享时直接填占位符即可。

## Success looks like（学成什么样）

- 能用 `npm init slidev` 起一个项目，本地跑起来并翻页；
- 能用 `layout` + `theme` + `<v-clicks>` + 代码块高亮搭出一份像样的技术分享；
- 能把它构建成 SPA 部署到 GitHub Pages，并导出 PDF/PPTX；
- **最终交付：一份带 `{{THEME}}`/`{{TITLE}}`/`{{CODE_BLOCK}}` 占位符的三页式 slides.md 骨架模板**，配 `deploy.yml`，可一键复用。

## Constraints（约束）

- use 模式：偏动手操作，不深挖源码实现（那是 internals 模式的事）；
- 全中文叙述；命令/代码/路径保留英文原样；
- 所有事实来自本地 research（`slidevjs-slidev.json`），不臆造命令/参数；
- 每课单一紧密目标 + 一次小胜利 + 课末 3 题技能测验。

## Out of scope（不在范围内）

- Slidev 内部 Vite 插件链、Vue 组件编译原理（internals 模式）；
- 自己开发一个 Slidev 主题/插件（属进阶，可单开）；
- 与 reveal.js / Marp / Spectacle 的横向对比。
