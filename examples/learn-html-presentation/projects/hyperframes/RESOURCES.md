# Hyperframes 官方资料清单

> 来源:`_research/heygen-com-hyperframes.json` 的 `officialLinks` + 调研结论。每条标注「覆盖什么 / 何时查」。

## 1. GitHub 仓库
- 链接:https://github.com/heygen-com/hyperframes
- 覆盖什么:源码、README、`composition` 示例、catalog 块、包结构(hyperframes CLI / @hyperframes/core / engine / producer / studio / player / shader-transitions / aws-lambda)、Apache-2.0 许可。
- 何时查:想看真实 composition 文件长什么样、确认 data-* 属性拼写、查 catalog 块源码、想 clone 下来本地开发时。

## 2. 官方文档 · Introduction(入门介绍)
- 链接:https://hyperframes.heygen.com/introduction
- 覆盖什么:Hyperframes 是什么、HTML 原生视频的理念、与 Remotion 的对比(纯 HTML 无构建 vs React 组件)、确定性渲染概念。
- 何时查:第 1 课前读一遍建立全局观;想跟人解释「为什么不用 Remotion」时。

## 3. 官方文档 · Quickstart(快速开始)
- 链接:https://hyperframes.heygen.com/quickstart
- 覆盖什么:`npx hyperframes init / preview / render` 三步、Node.js 22+ 与 FFmpeg 依赖、composition = 带 data-* 属性的 HTML 文件、可寻址动画要点。
- 何时查:第 1、2 课动手时的第一手参照;忘了命令顺序时。

## 4. Showcase(作品展示)
- 链接:https://hyperframes.heygen.com/showcase
- 覆盖什么:用 Hyperframes 做出来的真实视频样例、对应 composition 源码。
- 何时查:想抄一个完整作品结构时;第 3、4 课抽取模板时找参考实现。

## 5. 官网主页
- 链接:https://www.hyperframes.dev/
- 覆盖什么:项目定位、slogan(「写 HTML,渲染视频,为 agent 而生」)、整体生态位置。
- 何时查:给同事 / 朋友一句话介绍这个项目时。

## 6. Catalog · data-chart 块(可复用图表块)
- 链接:https://hyperframes.heygen.com/catalog/blocks/data-chart
- 覆盖什么:`npx hyperframes add <block>` 机制的一个具体块示例、catalog 浏览入口(hyperframes.heygen.com/catalog)。
- 何时查:第 3 课装 catalog 块(转场 / overlay / 字幕 / 图表 / 地图 / 特效)时;想知道有哪些现成动画片段可直接用。

---

### 额外速查(课程自产)
- **核心语法/API/CLI 速查表**:`reference/cheatsheet.html`(打印友好,套用课程排版)。
