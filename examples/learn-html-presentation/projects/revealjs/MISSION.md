# reveal.js(use 模式)· Mission

> 注:本 Mission 为 skill 推断的目标初稿,不对请改。

## Why(为什么要学)
reveal.js 是最成熟的开源 HTML 演示框架:你写一份带多个 `<section>` 的 HTML(或在 `<section data-markdown>` 里写 Markdown),引入 reveal.js 后调用 `Reveal.initialize()`,它就在浏览器里渲染成可用方向键/空格翻页、带过渡动画、自动缩放居中、支持代码高亮、数学公式、演讲者备注的演示文稿。产物本质上就是一个普通 HTML 文件——可单文件部署、可静态托管、可打印成 PDF。学会它,你就拥有「一份 HTML = 一份可演讲交付物」的能力。

## Success(怎样算成功)
学完这套课程后,你应该能做到:
1. 用 CDN 在一个 HTML 文件里跑起 reveal.js,双击即可在浏览器翻页播放。
2. 用 Markdown 或 HTML 写多张幻灯片,掌握分页、主题、背景、Fragment、Auto-Animate、插件、运行期 API。
3. 从中抽取并固化一个「可复用 HTML 演示模板」(占位符 + 页型片段库),后续任何新演讲都套这个模板秒出 deck,并能 `?print-pdf` 导出 PDF / 部署到静态服务器。

## Constraints(约束/原则)
- 全部命令、代码、API 取自本地调研 JSON 与仓库官方示例,不编造任何参数。
- 路径与代码保持英文原样;叙述用中文。
- 以「最快跑起来 + 抽模板」为导向,优先 CDN 单文件方案(零构建),不深入源码原理(那是 internals 模式的事)。

## Out of scope(不在这套课里)
- reveal.js 源码走读、TypeScript 构建链(vite/tsc)内部细节。
- slides.com(同团队商业可视化编辑器)的使用。
- 与 React/Vue 等框架的深度集成(只给最小 import 示例)。
- 自定义主题/插件的开发。
