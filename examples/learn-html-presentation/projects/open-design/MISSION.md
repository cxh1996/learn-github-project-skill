# Open Design(use 模式)· Mission

> skill 推断的目标初稿,不对请改。

## Why(为什么学这个)

Open Design(OD)是 Claude Design 的开源替代 —— 一个本地优先、agent 原生的设计平台。它的独特之处在于:不锁死你用某个内置 agent,而是直接复用你笔记本上已经登录好的 coding agent CLI(claude / codex / cursor / copilot / gemini / kimi 等 21 种),把「理解 brief → 锁定方向 → 流式产出 artifact → 评审 → 交付」这套循环交给 agent 跑,产出 web/desktop/mobile 原型、实时看板、演示、图片、HyperFrames 视频。

更重要的是:**它是 html-video 与 html-anything 的「母体」生态**。三者同源:
- Open Design = 设计 meta-layer 母体(本课程),提供 DESIGN.md 品牌契约 + SKILL.md 技能 + plugin 工作流三层架构
- HTML Anything = 把 OD 的 skill 机制抽成 75 个通用 skill 的 agent HTML 编辑器
- Hyperframes = 把 OD 的「HTML artifact → 视频」能力抽成独立 HTML→MP4 渲染引擎

学会 OD 的「品牌契约令牌化」思路,就拿到了后面两个项目的钥匙。

## Success(怎样算学会)

- 能在三种安装路径里挑一条把 OD 跑起来,在入口页选 skill + design system + 写 brief,看到第一个 HTML artifact。
- 说清 SKILL.md(技能) / DESIGN.md(品牌) / plugin(流程)三件套如何组合,并能做到「换一个 DESIGN.md 看产出换皮」。
- 会用 `od mcp install` 把 OD 装进某个 agent,用 `od search-files` / `od get-file` / `od plugin apply` 程序化产出。
- **最终落地**:把「DESIGN.md 9 段品牌契约」的思路迁移成自己 `templates/` 里每个 HTML 模板的「设计令牌块」(配色/字体/间距/圆角 CSS 变量),实现换品牌不换内容 —— 即抽取一个可复用的 HTML 模板。

## Constraints(纪律)

- 事实来源:仅取自本地调研 JSON,不编造命令/参数/链接。
- use 模式:重点是「会用 + 会抽模板」,不深入走读 OD 源码。
- 命令/代码/路径保留英文,讲解全中文。

## Out of scope(本课程不覆盖)

- OD 桌面应用 GUI 的逐像素截图教程(版本在变,以官方 Releases 为准)。
- 21 种 coding agent CLI 的各自安装与登录(假设你已有至少一个)。
- OD 源码结构 / monorepo 内部实现 / daemon 进程模型等 internals 话题。
