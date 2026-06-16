# Mission · Presentation-AI (ALLWEONE)

> 注:这是 skill 基于调研数据推断的「学习目标初稿」,不对请直接改。

## Why（为什么要学它）

Presentation-AI 是一个开源、AI 驱动的演示文稿（幻灯片）生成器，定位是 Gamma.app 的开源自托管替代。它把「AI 生成大纲 → 选主题 → 逐页渲染成可编辑幻灯」整条流水线做成了一个完整的 Next.js 全栈应用，内置 38 个主题、支持 OpenAI / Ollama / LM Studio 等多种模型 provider，还能导出 PPTX。

学它的价值有两层：

1. **会用来生成幻灯**——几分钟后拿到一份带富文本编辑、可换主题、可分享、可导出的演示文稿。
2. **从它的「大纲优先 + 主题即配置 + 可拖拽卡片页」理念里，抽出可复用的「大纲 → 多页 deck」HTML 模板设计思路**，迁移到你自己的项目里。

## Success looks like（学成什么样）

学完这套课程，你应该能够：

- 把项目跑起来：clone → 配 `.env` → 起 Postgres → `pnpm dev`，在浏览器里登录并看到主界面。
- 走完整条生成流程：输入主题 → 选模型 → 生成大纲 → 审阅 → 选主题/图片源/风格 → 生成完整演示文稿，并能切到演讲模式 / 导出 PPTX。
- 让本地模型（Ollama 或 LM Studio）被模型选择器发现并用于生成。
- 把「大纲驱动 + 内容与样式分离」这套模式，固化成一个可在自己项目里复用的 HTML deck 模板。

## Constraints（纪律）

- 全中文叙述；命令、代码、文件路径保留英文原样。
- 所有事实必须来自本地调研 JSON（`_research/allweonedev-presentation-ai.json`），不编造命令、参数或文件路径。
- 关键事实带官方来源链接（GitHub 仓库 / 官方站点）。
- use 模式：目标是「学会用」+「抽取可复用 HTML 模板」，不是逐行走读源码。

## Out of scope（不在这套课里）

- 深入 Plate Editor / ProseMirror / DND Kit 的源码级实现细节（只到「知道它们各负责什么」的程度）。
- PPTX 导出的二进制格式逆向（项目本身标注「部分完成」，本课不展开）。
- 生产部署（Docker、Nginx 反代、域名/HTTPS），本课只覆盖本地 `pnpm dev`。
- 38 个主题逐个讲解，只讲「主题化机制」与「如何选/自定义主题」。
