# Hyperframes 课程大纲(use 模式 · 共 4 课)

> 基于 `_research/heygen-com-hyperframes.json` 的 `lessonsProposal`。
> 目标:学会用 Hyperframes + 从中抽取一个可复用的 HTML composition 模板。

---

## 第 1 课 · init + preview + render:第一个 HTML→MP4
- **文件**:`lessons/0001-init-preview-render-first-mp4.html`
- **目标**:用 `npx hyperframes init / preview / render` 三条命令跑通第一个 HTML→MP4,理解 composition = HTML、确定性渲染。
- **为什么需要它**:任何渲染引擎的第一步都是「先让它在本机跑起来」。这一课让你在 10 分钟内拿到一个真实 MP4 文件,确认环境(Node.js 22+ / FFmpeg)就绪,并第一次直观看到「写 HTML,渲染视频」的闭环。

## 第 2 课 · composition 时序:data-start/duration/track-index + 音视频轨
- **文件**:`lessons/0002-composition-timing-data-attrs.html`
- **目标**:掌握 composition 骨架与 `data-*` 时序属性,能组织多个 `.clip` 元素和 `<audio>` 轨道。
- **为什么需要它**:视频的本质是「多个片段在时间轴上排列」。`data-start` / `data-duration` / `data-track-index` 就是 Hyperframes 把时间轴嵌进 HTML 的方式——学会这一套,你就能用纯 HTML 表达任意多轨剪辑。

## 第 3 课 · 可寻址动画:GSAP timeline → window.__timelines + catalog 块
- **文件**:`lessons/0003-seekable-animation-gsap-timelines.html`
- **目标**:用 GSAP `paused:true` timeline 注册到 `window.__timelines[composition-id]`,理解为什么「可寻址(seekable)」是确定性渲染的关键;用 `npx hyperframes add` 装 catalog 块。
- **为什么需要它**:确定性渲染靠的是「逐帧 seek 到精确时刻再截图」。只有 seekable 动画才能被准确 seek——用 wall-clock 计时的动画会让逐帧渲染错乱。这是 Hyperframes 与「随便录个屏」最根本的区别,也是你抽取模板时必须遵守的纪律。

## 第 4 课 · 抽取模板:把 animated-frame 升级成可渲染 composition
- **文件**:`lessons/0004-extract-reusable-composition-template.html`
- **目标**:把 `templates/animated-frame.html` 按 Hyperframes 模式升级成一个**可逐帧 seek 的 composition 骨架**,配 `npx hyperframes render` 说明,固化成一个可复用 HTML 模板。
- **为什么需要它**:这是整套课的落点。html-video 课程里你写的单帧动画 HTML 一直是「半成品」——能预览、不能渲染成视频。这一课把它接上 Hyperframes 的渲染引擎,得到一块「单文件 HTML 动画 → 可确定性渲染成 MP4」的可复用拼图。

---

### 配套速查
- `reference/cheatsheet.html` —— CLI / composition 属性 / 可寻址动画 / catalog 块 一页速查(打印友好)。
