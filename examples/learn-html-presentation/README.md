# 学习 + 模板库：把内容用 HTML 漂亮地呈现

> 一个「**学会用 15 个开源项目**」并最终沉淀出「**可复用 HTML 模板**」的学习工作区。
> 目标：你产出的内容（想法 / 数据 / 文档），能被一套现成模板快速变成漂亮、可分享的 HTML。

---

## 这是什么

两件事的合体：

1. **一套精简中文课程**（`projects/`）——教你怎么用 15 个「内容 → HTML 呈现」类开源项目。
2. **一个可复用 HTML 模板库**（`templates/`）——这是**最终目的**：从这些项目里抽取出的、即开即用的 standalone HTML 模板。

为什么是这 15 个？它们都回答同一个问题：**「怎么把内容更好地用 HTML 呈现给别人」**，只是答案的「AI 含量」和「呈现形态」不同。

---

## 项目全景（15 个）

> ⭐ 为 GitHub Stars（截至 2026-06，量级参考）。课程在 `projects/<slug>/`。

### 🤖 核心 12 个：AI 直接生成 / 渲染 HTML 呈现

| 项目 | ⭐ | 一句话 | 课程 |
|---|---|---|---|
| **Mermaid** | 88.7k | 文本 → 流程/时序/架构/甘特图（浏览器渲染，GitHub 原生） | [projects/mermaid](projects/mermaid) |
| **Reveal.js** | 71.7k | 最成熟的 HTML 演示框架（Markdown 友好） | [projects/revealjs](projects/revealjs) |
| **Slidev** | 47.2k | Markdown → 开发者向现代演示（Vue/代码高亮） | [projects/slidev](projects/slidev) |
| **bolt.diy** | 19.5k | AI 全栈网页生成（bolt.new 开源版，自选 LLM） | [projects/bolt-diy](projects/bolt-diy) |
| **Markmap** | 12.9k | Markdown → 交互式思维导图 | [projects/markmap](projects/markmap) |
| **Presenton** | 8.3k | 开源 AI 演示生成（Gamma 替代，HTML+Tailwind 模板） | [projects/presenton](projects/presenton) |
| **AntV Infographic** | 5.5k | 声明式信息图引擎（蚂蚁，专为 AI 流式输出调优） | [projects/antvis-infographic](projects/antvis-infographic) |
| **LIDA** | 3.3k | 数据 → 自动可视化/信息图（微软，「可视化即代码」） | [projects/lida](projects/lida) |
| **html-video** | 3.1k | 一句话/链接 → 单文件动画 HTML → 本地渲染 MP4（21 模板） | [projects/html-video](projects/html-video) |
| **Presentation-AI** | 2.9k | 开源 AI 幻灯生成（Next.js+Tailwind，38 主题） | [projects/presentation-ai](projects/presentation-ai) |
| **Chart-Viz-Skills** | 0.4k | 数据 → 智能选 26+ 图表类型（AI agent skill） | [projects/chart-visualization-skills](projects/chart-visualization-skills) |
| **Slides-AI-Plugin** | — | AI 生成单文件、零依赖、带动画 HTML 幻灯的 skill | [projects/slides-ai-plugin](projects/slides-ai-plugin) |

### 🌿 同源延伸：html-video 生态（3 个）

> 由同一团队（nexu-io / HeyGen）出品，补齐「**设计系统 → HTML → 视频**」全链路。尤其 **HTML Anything** 与你的目标（内容→HTML）最直接对口。

| 项目 | ⭐ | 一句话 | 课程 |
|---|---|---|---|
| **Open Design** | 65.5k | 开源 Claude Design / Figma 替代：agent 原生设计平台（150 `DESIGN.md` 设计系统 · 261 插件 · 21 coding agent） | [projects/open-design](projects/open-design) |
| **Hyperframes** | 27.9k | 「写 HTML，渲染视频」——HeyGen 引擎，headless Chrome + FFmpeg 产确定性 MP4 | [projects/hyperframes](projects/hyperframes) |
| **HTML Anything** | 6.8k | 「Markdown 是草稿，HTML 给人读」——agent HTML 编辑器（75 skill，一键发微信/X/知乎） | [projects/html-anything](projects/html-anything) |

> 三者关系：**Open Design** 是设计 meta-layer 母体；**HTML Anything** 是其静态 HTML 交付的聚焦版（75 skill 模板）；**Hyperframes** 是 html-video 实际搭载的 HTML→MP4 渲染引擎。

---

## 🎯 可复用 HTML 模板库（核心交付物）

在 `templates/` 下，**每个模板都是 standalone HTML**（CDN 依赖、零构建、双击即开），带清晰的占位符与「如何让 AI 填充」注释。

| 模板 | 适合呈现 | 灵感来源 |
|---|---|---|
| [`index.html`](templates/index.html) | 模板库总览/画廊首页 | — |
| [`presentation-deck.html`](templates/presentation-deck.html) | 演讲/课件（键盘翻页） | Reveal.js · Slidev · Presenton |
| [`infographic-card.html`](templates/infographic-card.html) | 步骤/要点/对比卡片 | AntV Infographic |
| [`timeline.html`](templates/timeline.html) | 时间线 / 发展历程 | Infographic list 模板 |
| [`mindmap.html`](templates/mindmap.html) | 思维导图 / 结构拆解 | Markmap |
| [`flowchart-diagram.html`](templates/flowchart-diagram.html) | 流程 / 架构 / 决策图 | Mermaid |
| [`data-dashboard.html`](templates/data-dashboard.html) | 多图数据看板 / 报告 | LIDA · Chart-Viz |
| [`animated-frame.html`](templates/animated-frame.html) | 单帧炫酷动画（标题/数据卡） | html-video · Hyperframes · AI_Animation |

**怎么用**（见 [`templates/README.md`](templates/README.md) 详解）：
1. 打开模板，看顶部的「占位符说明」。
2. 把你的内容填进 `{{占位符}}`，或直接把模板 + 内容丢给 AI：「用这个模板，把下面内容渲染成 HTML」。
3. 双击打开，或截图/导出 PDF 分享。

---

## 推荐学习路径

按「上手快 → 表达力强 → 可控度高」递进：

1. **Mermaid**（写几行文本出图，5 分钟见效）→ `flowchart-diagram` 模板
2. **Markmap**（笔记秒变思维导图）→ `mindmap` 模板
3. **Reveal.js / Slidev**（做演示）→ `presentation-deck` 模板
4. **AntV Infographic**（信息图，AI 流式）→ `infographic-card` / `timeline` 模板
5. **LIDA**（数据叙事）→ `data-dashboard` 模板
6. **html-video**（单帧动画→视频）→ `animated-frame` 模板
7. **Presenton / Presentation-AI / bolt.diy**（端到端 AI 生成，需要环境）
8. **同源延伸**：**HTML Anything**（最对口，把任意输入变可直发 HTML）→ **Hyperframes**（把 `animated-frame` 升级成可确定性渲染的 composition）→ **Open Design**（设计系统令牌化全家桶）

---

## 目录结构

```
learn-html-presentation/
├── README.md                 ← 你在这里
├── templates/                ← ★ 可复用 HTML 模板库
├── projects/<15 项目>/       ← 每项目一套课程
│   ├── MISSION.md / RESOURCES.md / OUTLINE.md
│   ├── lessons/*.html        ← 正文课页（含测验）
│   └── reference/*.html      ← 速查表
└── _research/                ← 15 份结构化调研 JSON（课程的事实来源）
```

> 所有课程的事实均来自真实仓库资料（README/文档/示例），沉淀在 `_research/`，可溯源。
