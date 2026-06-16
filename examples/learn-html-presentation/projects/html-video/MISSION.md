# html-video · Mission（use 模式）

> 这是 skill 推断的目标初稿，不对请改。

## Why（为什么要学它）

html-video 是 Open Design 团队出品的一个开源工具：让你的本地 coding agent（Claude / Cursor / Codex 等 14 种）把「一句话 / 一篇文章链接 / 一个 GitHub 仓库」变成多帧、全动画的视频，并在本机用 headless Chromium + ffmpeg 渲染成真实 MP4。Apache-2.0，无单次渲染费、无供应商锁定。

学它的价值有两条：

1. **直接用**：用本地 agent + 精选模板画廊，几分钟把一段文案或一个仓库变成可导出的动画视频。
2. **可复用抽取**：它最具复用价值的不是 CLI，而是「**每个模板 = 一个 standalone 动画 HTML + 一个 yaml manifest**」的范式。这套范式可以直接搬到自己的 HTML 模板库里——每个模板自描述（输入槽 / 占位符 / 许可证 / 适用场景），license-clean by construction。

## Success looks like（学完长什么样）

- 能在本地装好 studio，用 `doctor` 看到可用 agent 与渲染引擎。
- 能用一句话描述或贴一篇文章 / 仓库链接，走完「抓取 → agent → content-graph → 渲染 MP4」全流程。
- 能读懂模板范式，用 `search-templates --intent` 找到合适模板。
- 能仿照 html-video 的理念，**抽取并固化一个可复用的「动画单帧 HTML + 简版 manifest」模板**，落到自己的模板库。

## Constraints（约束）

- 当前**仅 Hyperframes 引擎**真正能渲染 MP4；Remotion / Motion Canvas / Manim 适配器尚未完成。
- 渲染依赖本地 headless Chromium + ffmpeg(libx264)，必须本机具备。
- agent 跑在本地 CLI，文章抓取由 studio 服务端完成。
- 模板 license 各自带 SPDX 与 attribution，商用需逐模板核对。

## Out of scope（不在本课程范围）

- 不讲如何实现一个新的渲染引擎适配器（Remotion/Motion Canvas/Manim）。
- 不深读 content-graph 的拓扑排序源码细节（use 模式只要会用）。
- 不讲 MiniMax 配乐 / TTS 解说的 API 接入细节（只演示怎么在 studio 里加）。
- 不做与 Open Design 云服务的集成。
