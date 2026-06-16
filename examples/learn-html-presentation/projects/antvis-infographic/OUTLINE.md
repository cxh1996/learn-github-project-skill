# OUTLINE · AntV Infographic（use 模式）

> 基于 `_research/antvis-infographic.json` 的 `lessonsProposal` 生成。共 4 课。
> 第 1 课 = 跑起来 / 最小样例；最后一课落到「抽取可复用 HTML 模板」。

| # | 标题 | 目标（学完能做到什么） | 为什么需要它 |
| --- | --- | --- | --- |
| 1 | 5 分钟第一张信息图：Infographic 实例 + render | 装 `@antv/infographic`，`new Infographic + render(list-row DSL)`，浏览器看到 SVG 信息图 | 一切的前提：先让它「跑起来出一张图」，建立信心，再谈语法细节 |
| 2 | 读懂声明式语法：模板名 + data/lists | 掌握「首行模板名 + data 段 + lists 的 label/desc 层级」结构，照着写不同类型 | 出图前必须先把 DSL 写对；DSL 结构清楚了，AI 才能稳定产出可用文本 |
| 3 | 流式渲染：AI 边吐边出图 | 用 chunk 累加 + 反复 `render(buffer)` 的循环，实现实时渐进式信息图渲染 | 这是项目最大的卖点（专为 AI 流式输出调优）；不会流式就浪费了它 |
| 4 | 模板与主题：选内置模板 + 换主题 + 固化可复用模板 | 从约 200 模板里选型、切手绘/渐变主题，并把结果固化成可复用 HTML 模板 | 学了就要能复用；抽出「容器 + 示例 DSL + 注释占位」的 standalone HTML，下次秒出图 |

## 课程文件清单

- `lessons/0001-first-infographic-render.html` — 第 1 课
- `lessons/0002-declarative-syntax-template-and-data.html` — 第 2 课
- `lessons/0003-streaming-render.html` — 第 3 课
- `lessons/0004-templates-themes-and-reusable-html.html` — 第 4 课
- `reference/cheatsheet.html` — 核心语法 / API 速查表

## 节奏建议

- 第 1 课务必亲手敲一遍，看到 SVG 出现才算过关。
- 第 2 课重点在「缩进层级」，多改 label/desc 看效果。
- 第 3 课可结合任意 AI 接口（边生成边 render）做演示。
- 第 4 课把成果存成 standalone HTML，作为你自己的「信息图生成器」模板。

---

相关：[MISSION.md](./MISSION.md) · [RESOURCES.md](./RESOURCES.md) · [速查表](./reference/cheatsheet.html)
