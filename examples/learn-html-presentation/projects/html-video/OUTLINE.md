# html-video · 课程大纲（use 模式）

> 基于 `research.lessonsProposal` 生成，共 4 课。第 1 课 = 跑起来 / 最小样例。

---

## 第 1 课 · 装好 studio + doctor 自检 + 浏览 21 模板

- **目标**：`pnpm install` / build，起 studio，`doctor` 看到可用 agent / 引擎，浏览模板画廊。
- **为什么需要它**：use 模式的第一关永远是「能在自己机器上跑起来」。这课确认环境就绪、确认 agent 和渲染引擎被识别，否则后面所有命令都是空中楼阁。

---

## 第 2 课 · 一句话 / 一链接出视频：prompt 与 article/repo → video

- **目标**：用一句描述或贴一篇文章 / 仓库链接，走完抓取 → agent → content-graph → 渲染 MP4 全流程。
- **为什么需要它**：这是 html-video 的主流程。跑通一次完整 pipeline，你才真正「用过」这个项目，而不是只在门外看画廊。

---

## 第 3 课 · 读懂模板范式：动画 HTML + template.html-video.yaml

- **目标**：理解「每个模板 = standalone 动画 HTML + manifest（inputs / license / best_for）」，会用 `search-templates --intent` 找模板。
- **为什么需要它**：模板是 html-video 最具复用价值的部分。看懂范式，你才能从「用别人给的模板」过渡到「理解这套模板为什么好、好在哪里」。

---

## 第 4 课 · 抽取模板：standalone 动画单帧 HTML + manifest（终课）

- **目标**：仿 html-video 理念，做一个可复用的「动画单帧 HTML 模板」（带占位符 + 简版 manifest 注释），落地到自己的模板库。
- **为什么需要它**：本课程的最终目标是「抽取 / 固化一个可复用 HTML 模板」。这一课把 html-video 的核心理念内化成你自己的资产。
