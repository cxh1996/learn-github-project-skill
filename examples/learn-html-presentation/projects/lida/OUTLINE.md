# LIDA 课程 · OUTLINE（大纲）

> 基于 research.lessonsProposal，共 4 课。每课单一紧密目标。

## 第 1 课 · 装好 LIDA + 跑通 summarize/goals/visualize
- **文件**：`lessons/0001-install-and-first-chart.html`
- **目标**：pip 装 lida、设 key、对一份 csv 跑出第一张自动生成的图。
- **为什么需要它**：先让整条 pipeline 端到端跑通，建立「数据进、图出」的直观信心；后续所有进阶操作都建立在这条主干上。

## 第 2 课 · 可视化即代码：edit / explain / evaluate / repair
- **文件**：`lessons/0002-viz-as-code.html`
- **目标**：用自然语言改图、生成解释、评估并修复，理解「可视化为代码」范式。
- **为什么需要它**：这是 LIDA 区别于普通图表库的核心——图是代码，所以可被 LLM 二次改写、解释、评估和修复。掌握它才真正「会用」LIDA。

## 第 3 课 · Web UI 与 API：lida ui / docker compose
- **文件**：`lessons/0003-web-ui-and-api.html`
- **目标**：起本地 Web UI 与 API，理解如何把 LIDA 嵌入应用。
- **为什么需要它**：实际产品里你不会一直在 notebook 里调；用 `lida ui` 或 `docker compose up` 才能把 LIDA 变成可分享/可嵌入的服务。

## 第 4 课 · 迁移理念：数据叙事三段式 → HTML 看板模板（收官）
- **文件**：`lessons/0004-extract-html-dashboard-template.html`
- **目标**：把 summarize→goals→visualize 的思路迁移成一个可复用的多图 HTML 数据看板模板。
- **为什么需要它**：本课程的终极目标之一是「抽取可复用 HTML 模板」。LIDA 出的是图片，但它的「数据摘要→可视化目标→多图组合」理念可迁移成一个 standalone HTML 数据看板（用 ECharts/Chart.js）。这一课把理念固化成一个模板文件。

---

## 配套
- 速查表：`reference/cheatsheet.html`（打印友好，核心 API/CLI 速查）
