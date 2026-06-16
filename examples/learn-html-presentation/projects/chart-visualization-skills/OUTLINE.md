# OUTLINE · 课程大纲（use 模式）

> 基于 `research.lessonsProposal` 的 6 课大纲。每课给「标题 / 目标 / 为什么需要它」。

---

## 第 1 课 · 跑起来：装技能并生成第一张图
- **标题**：跑起来：装技能并生成第一张图
- **目标**：用 `/plugin marketplace add` 或 `npx skills add` 装技能包；在 Agent 里触发 chart-visualization 技能；用一行 `curl` 调 `https://antv-studio.alipay.com/api/gpt-vis` 拿到一张折线图的图片 URL。
- **为什么需要它**：先建立「产物是图片 URL、不是 HTML」这个关键认知，否则后面所有 HTML 模板的讨论都会被这个误解带偏。

## 第 2 课 · 26+ 图表类型选型与 data schema 速查
- **标题**：26+ 图表类型选型与 data schema 速查
- **目标**：对照图表选择指南（时间序列 / 比较 / 占比 / 关系 / 层级 / 流程 / 多维 / 表格）按数据特征选对 `type`，掌握每种 `type` 的 `data` 字段格式，做出一张「type → data schema」查表。
- **为什么需要它**：选错 type 或 data 字段格式不对，API 会失败；这张查表是后面所有调用的地基。

## 第 3 课 · 通用参数与样式调控
- **标题**：通用参数与样式调控
- **目标**：掌握 `theme(default/academy/dark)`、`width/height`、`title`、`style.texture(rough 手绘)`、`axisXTitle/axisYTitle`、`innerRadius`、`stack/group` 等通用与特定参数，对同一份数据产出 3 种不同风格的图。
- **为什么需要它**：默认图够用但不够「贴场景」；这节课让你把一张图调到能直接放进报告的样子。

## 第 4 课 · antv CLI 与 retrieve API：技能知识库检索
- **标题**：antv CLI 与 retrieve API：技能知识库检索
- **目标**：`npm i -g @antv/chart-visualization-skills`，跑通 `antv retrieve/list/info` 三条命令；在 Node 里 `import { retrieve, info }` 做 BM25 检索；理解 `content=true` 才返回正文、默认 `library=g2`。
- **为什么需要它**：技能知识库里有大量「type → data schema → 示例」的片段，会用检索才能把这份知识库当工具用，而不是背。

## 第 5 课 · 产出 HTML：Infographic 单文件骨架
- **标题**：产出 HTML：Infographic 单文件骨架
- **目标**：用 infographic-creator 技能生成 `demo-infographic.html`；掌握 DSL 语法（`infographic <模板>` + `data/theme` 两段缩进块、54 个内置模板、`icon/theme.palette/stylize rough`）；在浏览器直开并导出 SVG。
- **为什么需要它**：这是本课的转折——前 4 课的产物都是图片 URL，从这里开始才真正拿到可复用的 HTML。

## 第 6 课 · 抽取可复用 HTML 模板
- **标题**：抽取可复用 HTML 模板
- **目标**：把第 5 课的 HTML 固化成模板：占位符 `{{TITLE}}/{{TEMPLATE_NAME}}/{{DSL}}/palette/字体/stylize`，配一张「模板名 → 主数据字段（lists/sequences/values/nodes+relations/root）→ 单条 schema」查表；额外派生一份 T8 叙事报告 HTML 模板作为补充。
- **为什么需要它**：这是 Mission 的终点——把一次性产物变成可复用资产，让以后任何一份数据都能往模板里一填就出图。
