# Markmap 课程 · 大纲(use 模式)

基于 research.lessonsProposal,共 4 课。每课单一紧密目标。

## 第 1 课 · 最快路径:用 CLI 把 Markdown 一键变思维导图 HTML
- **目标**:跑通 `npx markmap-cli notes.md -o notes.html`,浏览器打开看到思维导图。
- **为什么需要它**:零配置、零代码,30 秒验证"这东西到底好不好用";导出的是单文件,可直接发给别人。
- **关键产出**:一张本地 `notes.html`。

## 第 2 课 · 嵌入到任意页面:markmap-lib + markmap-view
- **目标**:用 `Transformer` 解析 Markdown、用 `Markmap.create` 渲染到一个 `<svg>` 容器。
- **为什么需要它**:CLI 是黑盒;做产品/博客/仪表盘时要的是"我能控制的组件"。本课拆开解析与渲染两层。
- **关键产出**:一个内嵌思维导图的自建 HTML 页。

## 第 3 课 · 配置与交互:配色/间距/折叠/fit
- **目标**:调 `create` 的 `opts`,用实例 `setData`/`fit` 动态更新。
- **为什么需要它**:默认样式未必合适;数据要变(比如 AI 流式输出)时必须会更新。
- **关键产出**:一张可交互(缩放/折叠/自适应)的导图。

## 第 4 课 · 抽取模板:单文件 Markdown→思维导图查看器
- **目标**:把前 3 课固化成一个 standalone HTML 模板,占位 Markdown 即插即用。
- **为什么需要它**:这是本套课的终点——把"会用"沉淀为"可复用资产"。
- **关键产出**:`templates/mindmap/` 一个可复用的 standalone HTML 模板。
