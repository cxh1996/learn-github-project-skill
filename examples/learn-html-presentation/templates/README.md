# 可复用 HTML 模板库

一套 **standalone HTML 模板**：CDN 依赖、零构建、双击即开。把你的内容塞进去，就是一份漂亮、可分享的呈现。

---

## 模板清单

| 文件 | 呈现什么 | 占位符（替换这些） |
|---|---|---|
| `index.html` | 模板库画廊首页 | 各卡片标题/描述 |
| `presentation-deck.html` | 演讲/课件幻灯片（←/→ 或方向键翻页） | 每页 `TITLE` / `SUBTITLE` / 正文要点 |
| `infographic-card.html` | 步骤/要点/对比信息图卡 | `HEADLINE` / `items[]`(label+desc) |
| `timeline.html` | 纵向时间线 | `TITLE` / `events[]`(时间+标题+描述) |
| `mindmap.html` | 思维导图（Markdown 标题层级→节点） | 一段 Markdown |
| `flowchart-diagram.html` | 流程/架构/决策图 | 一段 Mermaid 文本 |
| `data-dashboard.html` | 多图数据看板 | `TITLE` / 各图表的 labels+data |
| `animated-frame.html` | 单帧炫酷动画（标题/数据卡） | `HEADLINE` / `SUB` |

---

## 三种用法

### ① 手动填充
打开模板，找到 `<!-- ▼ 替换区 ▼ -->` 注释块，把 `{{占位符}}` 换成你的内容。保存、双击打开。

### ② 让 AI 填充（推荐）
把模板文件 + 你的素材丢给 AI（Claude / GPT / Trae），说：

> 「用 `presentation-deck.html` 这个模板，把下面这份会议纪要做成 6 页演示幻灯片，替换占位符、保持结构，输出完整 HTML。」

AI 会照模板结构填充、保持视觉一致。这是「可复用」的核心价值——**结构稳定，只换内容**。

### ③ 程序化生成
模板里留了清晰的「数据段」（如 `mindmap` 的 Markdown、`flowchart` 的 Mermaid、`data-dashboard` 的 labels/data）。用脚本/AI pipeline 把数据填进去，批量产出。

---

## 设计原则（从 12 个项目提炼）

1. **standalone 优先**：CDN 依赖，不依赖构建工具，便于直接分享/截图/导出 PDF。
2. **内容与样式分离**：数据集中在顶部「替换区」，样式在 `<style>` 里。换内容不动样式。
3. **占位符显式**：`{{TITLE}}` / `items[]` 这种，AI 和人都一眼看懂该填什么。
4. **打印友好**：用类似 `lesson-template` 的排版，白底、清晰字号、支持 `Ctrl+P` 导 PDF。
5. **可参数化**：关键变量（主题色、模板名）抽到顶部注释，方便整批替换。

---

## 灵感溯源

每个模板都标注了「灵感来源」（见各文件头注释），对应 `projects/` 里的课程。学完那门课，你就能更深地改造这个模板。
