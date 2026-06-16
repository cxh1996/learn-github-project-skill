# Outline · Slidev(use 模式)课程大纲

> 基于 `research.lessonsProposal`。第 1 课 = 跑起来/最小样例。共 6 课。

## 第 1 课 · 5 分钟跑起来：脚手架 + 第一份 slides.md
- **目标**：用 `npm init slidev` 建项目，理解 slides.md 三段结构（headmatter/分隔符/frontmatter），本地 `slidev` 启动并翻页，确认 Node>=20.12.0 前置。
- **为什么需要它**：连项目都跑不起来，后面全是空中楼阁；这课建立「写 Markdown → 浏览器里看到幻灯片」的最小心智回路。

## 第 2 课 · 布局与主题：用 layout + theme 搭页面骨架
- **目标**：掌握 cover/center/two-cols/image-right/iframe 等内置布局与 `::right::`/`::left::` 插槽，切换 theme（seriph/default），理解封面页渐变 `<style>` 写法。
- **为什么需要它**：布局决定信息密度，主题决定调性；这是把「一堆字」变成「一套幻灯片」的关键。

## 第 3 课 · 代码块全家桶：高亮 / 点击逐行 / magic-move / Monaco
- **目标**：写 `{1|2-3|all}` 行高亮、`twoslash` 类型悬浮、四反引号 `magic-move` 多片段变形、`{monaco}`/`{monaco-run}` 实时编辑运行，并配 `<arrow v-click>` 指向。
- **为什么需要它**：技术分享 80% 在讲代码，这是 Slidev 相对传统 PPT 的杀手锏。

## 第 4 课 · 动画与交互：v-click / v-clicks / v-motion / transition
- **目标**：用 `<v-clicks>` 逐步揭晓列表、`v-motion` 做 enter/click/leave 变体、headmatter `transition: slide-left` 设翻页过渡；理解 click 相对/绝对定位。
- **为什么需要它**：演讲节奏靠点击控制，不会动画就只能一页纸糊脸。

## 第 5 课 · 导出与部署：build SPA + export PDF/PPTX + 上 GitHub Pages
- **目标**：装 playwright-chromium 后 `slidev export --format pdf|pptx`；`slidev build --base /repo/` 产 SPA，配 hosting.md 的 deploy.yml 部署到 GitHub Pages，用 `--without-notes` 去演讲注释。
- **为什么需要它**：本地好看不算完，要能分享出去（PDF/PPTX）和托管（在线访问）。

## 第 6 课 · 抽取可复用模板：技术分享三页式 slides.md 骨架（终课）
- **目标**：把第 2-4 课的封面/目录/代码/封底固化为一份带 `{{THEME}}`/`{{TITLE}}`/`{{CODE_BLOCK}}` 占位符的模板，配 deploy.yml/netlify.toml，落地为可一键 `npm init slidev` 复用的 HTML/Markdown 骨架。
- **为什么需要它**：这是 Mission 的最终交付——把一次性成果变成可复用资产，下次开新分享直接填空。
