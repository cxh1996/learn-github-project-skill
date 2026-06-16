# Hyperframes 课程 Mission(use 模式)

> 注:本 Mission 由 learn-github-project skill 根据调研 JSON 推断的目标初稿,不对请改。

## Why(为什么要学这个)

Hyperframes 是 HeyGen 开源的「HTML 原生视频框架」:把 HTML + CSS + 媒体 + 可寻址(seekable)动画定义成确定性 MP4。它押注「人和 agent 都能轻松写的纯 HTML」——无构建步骤,index.html 直接播;同样输入永远得到同样输出,可以进 CI 做回归测试。

它在你正在学的生态里的位置:

- **Open Design** = 设计 meta-layer 母体
- **HTML Anything** = 75 skill 的 agent HTML 编辑器
- **Hyperframes** = HTML→MP4 渲染引擎,是 **html-video 实际搭载的渲染内核**

换句话说:html-video 课程里你写的「单帧动画 HTML + manifest」要变成可发布的 MP4,Hyperframes 就是那块关键拼图。

## Success(学成的样子)

- 能用 `npx hyperframes init / preview / render` 三条命令,把一个 HTML composition 跑出 MP4。
- 看得懂 composition 骨架:`data-composition-id`、`data-start`、`data-duration`、`data-track-index`、`data-volume` 这些 `data-*` 时序属性。
- 知道「可寻址动画」= GSAP `paused:true` timeline 注册到 `window.__timelines`,并理解为什么这是确定性渲染的关键。
- 能从现有 `templates/animated-frame.html` 抽取出一个**可复用的、可逐帧 seek 的 composition HTML 模板**,并附上 `npx hyperframes render` 出 MP4 的说明。

## Constraints(边界 / 注意)

- 需 Node.js **22+** 与 **FFmpeg**。
- clone 全仓开发要用 **Git LFS**(240MB 测试 mp4);只想取源码时 `GIT_LFS_SKIP_SMUDGE=1`。
- 动画**必须可寻址**(seekable):用 GSAP paused timeline 注册到 `window.__timelines`,**不要**用 wall-clock,否则逐帧渲染会错。
- 与 Remotion 的区别:Remotion 押注 React 组件(source-available),Hyperframes 押注纯 HTML 无构建(Apache-2.0)。
- catalog 缩略图 © HeyGen,**框架本身** Apache-2.0。

## Out of scope(不在这套课里)

- 不讲 Hyperframes 内部 headless Chrome 逐帧 seek + FFmpeg 编码的实现源码(internals 模式才讲)。
- 不讲 `@hyperframes/engine / producer / studio / aws-lambda` 等子包的二次开发。
- 不讲 AI agent(`npx skills add`)的 skill 内部结构,只把它作为「另一种用法」点到。
- 不讲 shader-transitions、自定义 frame adapter 的进阶玩法。
