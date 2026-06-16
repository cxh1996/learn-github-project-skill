# reveal.js · 官方资料清单

> 每条注明「覆盖什么 / 何时查」。全部来自调研 JSON 的 officialLinks。

| 资料 | URL | 覆盖什么 | 何时查 |
|---|---|---|---|
| GitHub 仓库 | https://github.com/hakimel/reveal.js | 源码、examples/ 目录(barebones.html、markdown.html 等)、package.json(Node 版本要求)、Release | 想 clone 源码、看真实示例 HTML、查版本与构建脚本时 |
| 官网 / 文档站 | https://revealjs.com | 全部文档入口、特性总览 | 第一次接触项目,或想确认某特性的官方说法 |
| 在线 Demo | https://revealjs.com/demo | 一份完整 deck 的在线实机演示(过渡/Fragment/Auto-Animate/代码高亮都在里头) | 想亲眼看到效果、对照自己 deck 的差异时 |
| 安装指南 | https://revealjs.com/installation | 三种安装方式(直接下载/CDN、npm 全套、作为依赖) | 第 1 课、想从 CDN 切到本地构建时 |
| API 参考 | https://revealjs.com/api | `Reveal.slide()/next()/on('slidechanged')/sync()` 等运行期 JS API | 第 5 课、需要编程导航/事件挂钩时 |
| 配置项参考 | https://revealjs.com/config/ | `controls/progress/hash/history/center/transition/width/height/plugins` 全部 config 字段 | 第 1、3、5 课,调比例/过渡/视图时 |
| Markdown 用法 | https://revealjs.com/markdown/ | `data-markdown` 内联/外部、`data-separator`、`Note:`、`<!-- .slide -->` / `<!-- .element -->` 属性注入 | 第 2 课、用 Markdown 写稿时 |
| Auto-Animate | https://revealjs.com/auto-animate/ | 相邻 section `data-auto-animate` + 元素 `data-id` 跨页插值,以及 `data-auto-animate-duration/easing` | 第 4 课、做连续动画时 |
| PDF 导出 | https://revealjs.com/pdf-export/ | `?print-pdf` + 浏览器打印,以及 `view:'print'`、`pdfMaxPagesPerSlide` 等配置 | 第 6 课、交付 PDF 时 |
| 可视化编辑器 slides.com | https://slides.com | 同团队商业产品(所见即所得在线编辑器) | 想跳过手写 HTML 用图形界面做 deck 时(本课程不用) |

> 推荐首要资料(每课末尾都会再指一次):官网文档站 https://revealjs.com
