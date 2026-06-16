# OUTLINE · Slides AI Plugin 课程大纲（use 模式）

> 基于 `proyecto26-slides-ai-plugin.json` 的 `lessonsProposal`，共 6 课。每课「标题 / 目标 / 为什么需要它」。

---

## 第 1 课 · 装好 skill，跑出第一份 deck.html

- **文件**：`lessons/0001-install-and-first-deck.html`
- **目标**：用 `npx skills add proyecto26/slides-ai-plugin`（或 git clone）装 skill；在 Claude Code 里说一句「Create a 5-min lightning talk about caching, darkMonospace style, HTML only.」，得到 `deck.html`，双击在浏览器打开，确认每页锁一屏、可滚动翻页、reduced-motion 生效。
- **为什么需要它**：这是「LLM 即渲染器」范式的体感入口——不亲手跑一次，后面所有「为什么这样设计」都是空谈；同时验证安装链路通。

## 第 2 课 · 读懂 viewport-base.css：单文件不滚动的基石

- **文件**：`lessons/0002-viewport-base-css.html`
- **目标**：精读 `assets/viewport-base.css`，亲手复制其规则写一个最小 2 页 deck：`.slide` 的 `100vh/100dvh/overflow:hidden`、`clamp()` 字号、图片 `max-height:min(50vh,400px)`、三个 height 断点。
- **为什么需要它**：所有 hook 校验项（100vh/dvh、clamp、reduced-motion）都来自这份 CSS；不懂它就抽不出可靠模板，也解释不了「iOS Safari 为什么必须配 100dvh」。

## 第 3 课 · 主题即变量：12 个 preset 的换皮术

- **文件**：`lessons/0003-theme-as-variables.html`
- **目标**：对照 `style-presets.md`，在同一个 3 页 deck 上分别套 darkMonospace / boldSignal / warmMinimal，只改 `:root` 不动结构；再用 `data-theme` 做 mixed-background。
- **为什么需要它**：这是项目最核心的设计哲学「换变量 = 换皮」，也是可复用模板「主题层」抽出来的关键——换肤不动结构，模板才通用。

## 第 4 课 · CSS-first 动画与可选 GSAP 时间线

- **文件**：`lessons/0004-animation-css-and-gsap.html`
- **目标**：先纯 CSS：`.reveal` + `nth-child` 交错 + IntersectionObserver；再开 GSAP 开关（CDN 3.12.5）做时间线编排，用 position 参数 `'<0.2'` 无缝衔接；验证 `prefers-reduced-motion` 下动画全关。
- **为什么需要它**：动画是幻灯片的「灵魂」，但本项目坚持 CSS-first、GSAP 仅作可选增强——理解这条边界，模板才能保留「默认零 CDN」的纯净态。

## 第 5 课 · slide 类型 × 密度上限：组装一份 15 分钟演讲

- **文件**：`lessons/0005-slide-types-and-density.html`
- **目标**：按 slide 类型词汇表（title / content / comparison / feature-grid / timeline / code / quote / metrics）与密度上限（grid≤6、timeline≤5、code≤15 行），手动组装一份 12-18 页 outline 并落地成 deck.html。
- **为什么需要它**：抽模板时「内容槽」要按类型分版式（7 种 layout），密度上限是 hook 硬校验项；不掌握这套约束，抽出的模板会鼓励「塞内容、缩字号」的反模式。

## 第 6 课 · 抽取一个可复用 HTML 幻灯片模板（课程交付）

- **文件**：`lessons/0006-extract-reusable-template.html`
- **目标**：把前 5 课沉淀成 `reusable-slide-template.html`——viewport-base 不可变基线 + `:root` 占位变量 + 7 种 layout 内容槽 + nav/IO/键盘/触摸固定运行时 + GSAP 开关注释块；附 12 个 preset 变量速查表。
- **为什么需要它**：这是课程的总目标——填占位符（`{{PRESET_VARS}}` / `{{SLIDES_LOOP}}` / `{{GSAP_TOGGLE}}` 等）即可产出新 deck，达成「学会用 + 抽取可复用 HTML 模板」。
