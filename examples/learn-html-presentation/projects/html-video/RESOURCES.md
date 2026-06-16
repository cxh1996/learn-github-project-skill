# html-video · Resources（官方资料清单）

> 所有事实来自本地调研 JSON，未做网络调用。

## 官方资料（research.officialLinks）

| 资料 | 覆盖什么 | 何时查 |
| --- | --- | --- |
| [github.com/nexu-io/html-video](https://github.com/nexu-io/html-video) | 主仓库：README（唯一真相，列明哪些引擎已完成 / 路线图）、安装步骤、CLI 命令、21 个模板画廊、目录结构 | 装环境、查命令、确认引擎可用性时**首先**看这里 |
| [open-design.ai](https://open-design.ai) | Open Design 团队主页 / 云服务入口、产品理念介绍 | 想了解团队背景与商业版能力时 |
| [github.com/nexu-io/open-design](https://github.com/nexu-io/open-design) | Open Design 上游仓库（html-video 的母项目背景） | 想看整体架构、上下游关系时 |
| [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Hyperframes 渲染引擎（html-video 当前唯一能跑的引擎：Chromium 录 + ffmpeg 编） | 想理解「动画 HTML 帧 → webm → mp4」是怎么被录制成的时候 |

## 沉淀要点（research 关键事实）

**它做什么**：让本地 coding agent 把一句话 / 文章链接 / GitHub 仓库变成多帧全动画视频，本地渲染真实 MP4。

**HTML 输出机制（pipeline）**：

```
prompt / 链接 / repo
  → ① 抓取并展平成 Markdown
  → ② agent 读材料+模板风格,输出 content-graph(多帧故事板 IR)+ 每帧一个 HTML 块
  → ③ 每个节点变成一个自包含「动画 HTML 帧」文件
  → ④ Hyperframes 引擎用 headless Chromium 逐帧录制动画 HTML → webm
  → ⑤ ffmpeg(libx264) 编码成 mp4 并拼接,可选 MiniMax 配乐/解说混入
```

**核心抽象**：每帧 = 一个 standalone 动画 HTML。

**安装前置**：Node 20+、pnpm 9+、ffmpeg、Chromium；若无系统 Chromium 用 `npx playwright install chromium`。

**目录结构**：`packages/{core, content-graph, runtime, adapter-hyperframes, cli, project-studio}` + `templates/`(21 个)。

**CLI 三件套**：`studio`（开本地工作室）/ `doctor`（检测已装 agent + 引擎）/ `search-templates --intent <i> --top N`（按意图找模板）。

**模板 manifest**：21 个模板各由 `template.html-video.yaml` 描述，字段含 category / tags / best_for / inputs(JSON schema) / resolution / aspect / fps / duration / SPDX license / attribution。

**可复用范式（重点）**：

1. 「每个模板 = 一个 standalone 动画 HTML + 一个 yaml manifest」可直接照搬到自己的模板库。
2. content-graph 故事板：把内容拆成节点 + 关系（sequence/dependency/contrast），每节点渲染一帧，组成多场景。
3. license-clean by construction：manifest 带 SPDX 与 attribution，商用零审计。

## 注意事项（research.gotchas）

- README「In html-video」一节是唯一真相，别假设未列出的引擎能用。
- headless Chromium + ffmpeg(libx264) 缺一不可。
- agent 无自身网络，登录态外页面（如微信公众号）的抓取由 studio 服务端完成。
- 商用前逐模板核对 SPDX 与 attribution。
