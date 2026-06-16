# Outline · Mermaid（use 模式）

> 基于 `mermaid-js-mermaid.json` 的 `lessonsProposal` 生成。共 4 课，第 1 课 = 跑起来 / 最小样例。

## 第 1 课 · 5 分钟出第一张图：CDN 单文件 + flowchart
- **文件**：`lessons/0001-first-flowchart-cdn.html`
- **目标**：建一个 HTML 引入 mermaid ESM CDN，写第一个 `flowchart LR` 并在浏览器看到 SVG 渲染。
- **为什么需要它**：跑不起来一切免谈。先拿到「文本 → SVG」这个最小闭环，建立信心。
- **可复用资产种子**：这一课的 HTML 就是后续「图表查看器」模板的原型。

## 第 2 课 · 核心图类型速成：时序图 / 甘特图 / 饼图 / 状态图
- **文件**：`lessons/0002-core-diagram-types.html`
- **目标**：掌握 `sequenceDiagram`、`gantt`、`pie`、`stateDiagram-v2` 的语法骨架，能照着写。
- **为什么需要它**：流程图只是入口；真实场景里「谁对谁说了什么」「任务时间线」「占比」「状态转移」才是大头。一次掌握四类，覆盖大半日常需求。

## 第 3 课 · 美化与配置：theme / themeVariables / 初始化
- **文件**：`lessons/0003-theme-and-config.html`
- **目标**：用 `mermaid.initialize` 切主题、用 `themeVariables` 改配色，把图调到符合品牌。
- **为什么需要它**：默认主题够用，但出文档/汇报时要调风格。`initialize` 是所有配置的入口，先理解它。

## 第 4 课 · 导出与复用：mmdc 导 SVG/PNG + 模板化
- **文件**：`lessons/0004-export-and-reusable-template.html`
- **目标**：用 `mermaid-cli` 导出图片；把第 1 课的 HTML 固化成可复用「图表查看器」模板。
- **为什么需要它**：浏览器渲染只在本地有用，要嵌入 PPT / 文档 / 邮件时得导出静态图；模板化让本课产出可长期复用的资产——落到 Mission 的「抽取可复用 HTML 模板」。
