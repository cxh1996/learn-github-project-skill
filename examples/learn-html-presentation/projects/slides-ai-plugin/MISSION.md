# Mission · Slides AI Plugin（use 模式）

> 注：本文件是 learn-github-project skill 推断的「目标初稿」，如果与你真实意图不符，请直接改。

## Why（为什么要学它）

`slides-ai-plugin` 不是库、不是 CLI，而是一组 **Claude Code skill/plugin**：你用一句自然语言（主题 + 时长 + 风格），Claude 就在工作目录写出一个**单文件、零运行时依赖、带 GSAP/CSS 动画、视口自适应**的 HTML 幻灯片（`.html`），可选再生成一个可编辑的 `.pptx`。

它代表了「**LLM 即渲染器**」的范式——没有构建步骤、没有模板引擎、没有打包器，HTML 由 LLM 按 SKILL.md 逐字手写。学它的价值有两个：
1. **会调**：用一句话产出可直接用的演讲幻灯片。
2. **会抽**：它产出的 HTML 高度结构化（viewport-base.css 不可变基线 + :root 主题变量 + .reveal 动画 + 15 种 slide 类型），非常适合抽取出**可复用的 HTML 模板**，套到任何「单文件幻灯片」场景。

## Success（怎样算学会）

- [x] 能在 Claude Code 里装好 skill，用一句话生成一份可在浏览器双击查看的 `deck.html`。
- [x] 能看懂 `assets/viewport-base.css`：知道为什么每页 `.slide{height:100vh;height:100dvh;overflow:hidden}`、为什么字号必须用 `clamp()`、为什么 iOS Safari 必须配 `100dvh`。
- [x] 能在同一份 deck 上用「换 :root 变量」换皮（darkMonospace / boldSignal / warmMinimal），并理解「换变量 = 换皮」的设计哲学。
- [x] 能写 CSS-first 动画（`.reveal` + `nth-child` 交错 + IntersectionObserver），并能可选地开 GSAP 时间线。
- [x] 能按 15 种 slide 类型与密度上限（grid≤6 / timeline≤5 / code≤15 行）组装一份 12-18 页的演讲。
- [x] **最终交付**：抽出一份 `reusable-slide-template.html`——填占位符（`{{PRESET_VARS}}` / `{{SLIDES_LOOP}}` / `{{GSAP_TOGGLE}}` 等）即可产出新 deck，并附 12 个 preset 变量速查表。

## Constraints（约束 / 边界）

- 事实来源仅限本地调研 JSON；不编造命令、参数或 API。
- 聚焦 **HTML 路径**（`.pptx` 经 PptxGenJS+Bun+skia-canvas 那条线只在「安装」一课顺带提一句，不展开）。
- 模式 = **use**（学会怎么用），不是 internals（源码原理）。讲解偏动手任务，课末测验考操作。
- 仓库非常新（调研时点仅 5 次提交、10 star），API 仍可能变动；引用具体文件一律以 raw main 分支为准。

## Out of scope（本课程不讲）

- PPTX 生成流水线的 TS 源码（PptxGenJS / skia-canvas / fontkit 细节）。
- `python-pptx` 做 PPTX→JSON 抽取的脚本内部实现（只给 CLI 调用方式）。
- hooks/hooks.json 里 `type:"prompt"` 的校验逻辑（属于 internals）。
- 自行为 slides-ai-plugin 贡献代码 / 改 skill 内部 SKILL.md。
