# MISSION — HTML Anything(use 模式)

> 说明:本 Mission 由 learn-github-project skill 基于调研 JSON 推断的目标初稿,不对请改。

## Why(为什么学这个)

「Markdown 是草稿,HTML 才是给人读的。」HTML Anything(Open Design 团队出品)是 agent 时代的 HTML 编辑器:本地 agent 把任意输入(Markdown/CSV/Excel/JSON/SQL/笔记)秒变成可直发的单文件 HTML,一键导微信/X/知乎。它本质是「75 个可复用 HTML 模板 + 让 agent 填充」的集合,与「内容→HTML 呈现」目标完全同构,是抽取可复用 HTML 模板的最佳范本。

它与 html-video 同源:Open Design 是设计 meta-layer 母体,HTML Anything 是 75 skill 的 agent HTML 编辑器,Hyperframes 是 HTML→MP4 渲染引擎。三者构成「设计→HTML→视频」一条链。

## Success(学成什么样)

- 能 clone、装依赖、起 `:3000`,自动探测已登录 CLI,选 skill 模板粘贴内容,看到 agent 流式产出 HTML。
- 能读懂 skill 文件夹结构(SKILL.md + example.html),理解 mode×scenario 两轴。
- 能读懂 8px 网格/CJK 字体/对比度/真实数据等硬约束,并一键导出到微信/X/知乎。
- **最终落到:把「SKILL.md 填充指令 + 硬约束 + example.html」的 skill 范式抽取成自己可复用的 HTML 模板。**

## Constraints(约束)

- 复用已登录的 CLI 会话(claude login / cursor login / gemini auth 等),不另付 API key;前提是 PATH 上有并已登录。
- pnpm workspace;`next/` 是主应用,`e2e/` 是 Playwright。
- 安全:`/api/*` 有 Host 头白名单防 DNS rebinding;LAN/反代需 `HTML_ANYTHING_ALLOWED_HOSTS` / `HTML_ANYTHING_ALLOW_ANY_HOST`。
- 只用 Read/Write,不联网;命令/代码/路径保留英文。

## Out of scope(不做什么)

- 不深读 next/ 源码原理(那是 internals 模式)。
- 不讲 Hyperframes→mp4 的 Remotion 交接(README 标注尚在开发中)。
- 不讲自建 coding-agent CLI 的登录流程(假设你已有可用会话)。
