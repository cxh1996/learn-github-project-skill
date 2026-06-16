# Mission · AntV Chart Visualization Skills（use 模式）

> 注：以下「skill 推断的目标初稿，不对请改」。

## Why（为什么学它）
AntV 官方把一组「可视化技能」（SKILL.md + references 知识库）打包成了 `chart-visualization-skills`，可以直接挂到 Claude Code / 通用 Agent 上：丢一份数据进来，它自动按规则选 26+ 种图表类型、构造请求体、渲染成图。核心技能走云端 API 返回**图片 URL**；另外两个技能（infographic-creator、narrative-text-visualization）产出**单文件 HTML**，浏览器直开、可导出 SVG。这套课程就是要让学习者把这条链路跑通，并顺手抽出一个真正可复用的 HTML 模板。

## Success（怎样算学会）
- 能安装技能包并触发核心技能，用一行 `curl` 拿到一张真实图表的图片 URL。
- 能按数据特征选对 `type`，并配出每种 type 的 `data` schema（line/pie/scatter/sankey/network-graph/liquid …）。
- 能用 `theme`、`width/height`、`style.texture` 等通用参数对同一份数据产出多种风格。
- 能用 `antv` CLI 与 `retrieve` API 做技能知识库 BM25 检索。
- 能用 infographic-creator 生成单文件 HTML 信息图，在浏览器打开并导出 SVG。
- **终点产出**：把上面的 HTML 固化成一份「AntV 信息图可复用 HTML 模板」，配一张「模板名 → 主数据字段 → 单条 schema」查表。

## Constraints（纪律）
- 全中文叙述；命令、代码、参数、路径保留英文原文。
- 所有事实取自本地调研 JSON，不编造命令、参数或返回值。
- 区分两类产物：**核心图表技能 = 图片 URL（不是 HTML）**；**infographic / T8 技能 = 单文件 HTML**。不混为一谈。
- API 请求体必带 `source:"chart-visualization-skills"`，endpoint 是 `https://antv-studio.alipay.com/api/gpt-vis`。

## Out of scope（本课不教）
- G2 v5 Spec 的深度定制与原理（只在速查表里点出硬约束）。
- antv-s2 透视表、icon-retrieval 的细部用法。
- 仓库的「仅合并 AI 生成代码、不接受人工 PR」贡献流程。
- 仓库内部实现 / 源码走读（那是 internals 模式的事，本课是 use 模式）。
