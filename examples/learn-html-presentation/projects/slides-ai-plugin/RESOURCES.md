# RESOURCES · Slides AI Plugin 官方资料清单

> 全部为 proyecto26/slides-ai-plugin 仓库一手文件。引用时以 raw main 分支为准（仓库仍在快速迭代）。

## 1. 仓库主页（含 README + 截图 + 安装总览）

- 链接：https://github.com/proyecto26/slides-ai-plugin
- **覆盖什么**：项目定位、整体架构（slide-design 编排器 + html-slides + pptx-slides 三个 skill）、所有安装方式、目录结构、版本标注（slide-design 0.5.0 / html-slides 0.2.1）。
- **何时查**：第一次了解项目 / 选安装方式 / 确认目录布局时。

## 2. 官方文档站（人类可读导览）

- 链接：https://proyecto26.com/slides-ai-plugin/
- **覆盖什么**：HTML 模板的叙述版说明、风格 preset 的可视化、最佳实践。
- **何时查**：想看「成品长什么样」、对比 preset 视觉差异、向同事介绍项目时。

## 3. html-slides · SKILL.md（HTML 路径的总说明）

- 链接：https://raw.githubusercontent.com/proyecto26/slides-ai-plugin/main/skills/html-slides/SKILL.md
- **覆盖什么**：HTML 输出的全部规则——viewport-base.css 的使用、15 种 slide 类型词汇表、密度上限（grid≤6 / timeline≤5 / code≤15 行 / metrics 3-4 个）、contenteditable 编辑、print 导出、reduced-motion 支持。
- **何时查**：写 deck 前确认「这页该用哪种 slide 类型」「密度有没有超」、查 inline 编辑与打印导出细节。**本课程第 1、5 课的核心依据。**

## 4. html-template.md（HTML 模板的逐段拆解）

- 链接：https://raw.githubusercontent.com/proyecto26/slides-ai-plugin/main/skills/html-slides/references/html-template.md
- **覆盖什么**：`<!DOCTYPE html>` 到 `</html>` 的完整结构说明——`<head>` 里 viewport meta / Google Fonts / 内联 `<style>` 的写法，`<body>` 里 `<section class="slide">` 的组织，底部 nav-dots + IntersectionObserver + 键盘/触摸脚本。
- **何时查**：手写或抽取 HTML 模板时。**本课程第 2、6 课的核心依据。**

## 5. viewport-base.css（不可变基线样式表）

- 链接：https://raw.githubusercontent.com/proyecto26/slides-ai-plugin/main/skills/html-slides/assets/viewport-base.css
- **覆盖什么**：强制视口规则（每页 `.slide{height:100vh;height:100dvh;overflow:hidden}`）、clamp() 字号、图片 `max-height:min(50vh,400px)`、三个 height 断点、`.reveal` 动画家族、`@media (prefers-reduced-motion)` 与 `@media print`。
- **何时查**：理解「为什么单文件不滚动」、复制规则做最小 deck、排查 iOS Safari 溢出。**本课程第 2 课的逐条精读对象。**

## 6. style-presets.md（12 个 preset 的变量速查）

- 链接：https://raw.githubusercontent.com/proyecto26/slides-ai-plugin/main/skills/slide-design/references/style-presets.md
- **覆盖什么**：12 个 preset 各自的 `:root` 变量取值——`--bg-primary / --bg-secondary / --text-primary / --text-secondary / --accent / --accent-secondary / --font-heading / --font-body / --title-size / --body-size / --ease-out-expo`。常用：darkMonospace、boldSignal、warmMinimal。
- **何时查**：换皮、做 mixed-background deck（`data-theme` 切换）、抽取模板时填 preset 速查表。**本课程第 3、6 课的核心依据。**

---

## 选用建议

- **想最快跑出第一份 deck**：看 #1 + #3。
- **想懂产物机制 / 抽模板**：#5 + #4 + #6（本课程主线）。
- **想看视觉效果对比**：#2。
