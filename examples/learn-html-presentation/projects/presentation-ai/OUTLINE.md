# Outline · Presentation-AI (ALLWEONE)

基于 `lessonsProposal`（共 4 课）。use 模式：学会用 + 抽取可复用 HTML 模板。

---

## 第 1 课 · 跑起来：clone + .env + Postgres + pnpm dev
- **目标**：完成依赖与数据库初始化，访问 `:3000` 登录，理解全栈结构。
- **为什么需要它**：这是一个依赖较重的全栈应用（Next.js + Postgres + OAuth + 多个 AI provider key），不先把环境跑起来，后面所有「生成 / 接本地模型」都没法实操。这一课解决「门槛高」这个最大拦路虎。
- **文件**：`lessons/0001-run-locally-clone-env-postgres-pnpm-dev.html`

## 第 2 课 · 生成流程：大纲优先 + 38 主题
- **目标**：走完「主题 → 大纲 → 主题/图片源 → 生成」的全流程，理解大纲优先与主题化机制。
- **为什么需要它**：项目的核心价值就在这条流水线。「大纲优先」是它区别于黑盒生成器的关键设计，理解了它，才知道后面怎么把这套模式抽成自己的模板。
- **文件**：`lessons/0002-generate-flow-outline-first-38-themes.html`

## 第 3 课 · 接本地模型：Ollama / LM Studio
- **目标**：让模型选择器发现本地模型并用其生成，理解多 provider 架构。
- **为什么需要它**：默认接 OpenAI 需要 key + 联网 + 花钱；接本地模型能零成本、离线跑通整条链路，也最能体现「provider 可插拔」的设计。
- **文件**：`lessons/0003-local-models-ollama-lm-studio.html`

## 第 4 课 · 借鉴理念：大纲驱动 + 内容/样式分离的模板思路
- **目标**：提炼「大纲 → 逐页渲染 + 主题配置」模式，迁移到自己的可复用 deck 模板设计。
- **为什么需要它**：把前三课的实操升华为可迁移的设计原则，落到「抽取 / 固化一个可复用 HTML 模板」——这是本套课程的终极产出。
- **文件**：`lessons/0004-reusable-template-outline-driven-content-style-split.html`

---

**配套速查表**：`reference/cheatsheet.html`（核心命令 / API / 主题机制一页纸）。
