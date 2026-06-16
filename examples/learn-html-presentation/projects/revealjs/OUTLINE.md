# reveal.js(use 模式)· 课程大纲

> 基于 research.lessonsProposal,共 6 课。目标=学会用 + 抽取可复用 HTML 模板。

## 第 1 课 · 跑起来:单文件最小样例
- **目标**:用 CDN 引入 reveal.js,复制一份含 2 张 `<section>` 的 deck.html,双击在浏览器里翻页成功;理解 `.reveal>.slides>section` 骨架与 `Reveal.initialize()`。
- **为什么需要它**:任何学习都要先「跑起来看到东西」。这一课用零构建的 CDN 方案让你 5 分钟内拿到一个能翻页的真实 deck,建立对骨架的肌肉记忆。

## 第 2 课 · Markdown 写稿与分页
- **目标**:用 `<section data-markdown>` 内联 + 外部 `.md` 两种方式写幻灯片;掌握 `data-separator` / `data-separator-vertical` 分页、`Note:` 演讲者备注、`<!-- .slide -->` / `<!-- .element -->` 属性注入。
- **为什么需要它**:HTML 手写每张 section 太累。Markdown 让你像写文档一样写演讲稿,分页/备注/属性注入都有约定俗成的写法,是高频日常操作。

## 第 3 课 · 主题、背景与布局参数化
- **目标**:切换 `dist/theme/*.css` 主题;用 `data-background`(颜色/图片/视频/iframe)做全屏背景;调 `width/height/center/margin` 控制比例与留白,理解 `r-fit-text` 等布局类。
- **为什么需要它**:默认黑底白字 deck 看久了腻。主题与背景决定 deck 的「长相」,比例与留白决定在不同屏幕/投影上是否好看——这是 deck 从「能跑」到「能用」的关键。

## 第 4 课 · 动画:Fragment 与 Auto-Animate
- **目标**:用 `class="fragment"` + 动画类做逐条出现与 `data-fragment-index` 排序;用相邻 section 的 `data-auto-animate` + 元素 `data-id` 做跨页连续插值(代码块生长、图形位移变形)。
- **为什么需要它**:演讲的节奏感靠动画——逐条揭示要点、跨页把一个元素「变」到下一个位置。Fragment 是基础语法,Auto-Animate 是 reveal.js 的招牌特性。

## 第 5 课 · 插件化与运行期 API
- **目标**:启用 Highlight/Notes/Math/Search/Zoom 插件(两步:引脚本 + 注册数组);用 `Reveal.slide()/next()/on('slidechanged')` 做编程导航,加 `hash/history` 实现深链与刷新保持。
- **为什么需要它**:代码高亮、演讲者备注、数学公式都靠插件,且必须「引脚本 + 注册数组」两步都做。运行期 API 让你能从外部代码控制翻页、监听换页事件——做交互式 deck 必备。

## 第 6 课 · 抽取可复用模板 + PDF/部署交付(终课)
- **目标**:把前 5 课固化成一个 deck.html 生成器:占位符 `TITLE/THEME/TRANSITION/SECTIONS/PLUGINS` + 页型片段库(标题/要点/代码/引用/全图/结尾);用 `?print-pdf` 导出 PDF 并把单文件部署到静态服务器,完成「一份 HTML = 一份可演讲交付物」的闭环。
- **为什么需要它**:这套课的终极目标不是「学会一个工具」,而是「沉淀一个可复用模板」。有了模板,以后任何新演讲都是填空题而不是开卷考;PDF/部署闭环让交付完整。
