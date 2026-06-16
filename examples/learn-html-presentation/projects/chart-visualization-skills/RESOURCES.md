# RESOURCES · 官方资料清单

> 每条注明「覆盖什么 / 何时查」。事实取自本地调研 JSON，未引入调研之外的资料。

## 1. 仓库主页
- **GitHub**: <https://github.com/antvis/chart-visualization-skills>
- **覆盖什么**：项目定位、技能目录结构（`skills/*/SKILL.md` + `references`）、安装方式（`/plugin marketplace add`、`npx skills add`、`npm install`）、贡献规则（提 issue 后指派给 @copilot，不接受人工 PR）。
- **何时查**：装技能、找某个技能的 SKILL.md、确认技能清单与目录结构时。

## 2. npm 包
- **npmjs**: <https://www.npmjs.com/package/@antv/chart-visualization-skills>
- **覆盖什么**：`@antv/chart-visualization-skills` 包的 CLI（`antv`）与 Node API（`retrieve`、`info`），用于技能知识库 BM25 检索。
- **何时查**：要在 Node 里 `import { retrieve, info }` 或跑 `antv retrieve/list/info` 命令时。

## 3. zread 文档站
- **zread.ai**: <https://zread.ai/antvis/chart-visualization-skills>
- **覆盖什么**：仓库的文档、issue、commit 的可读化呈现。
- **何时查**：想快速读 issue / commit / 散落文档时。

## 4. Infographic 在线试玩
- **infographic.antv.vision**: <https://infographic.antv.vision/>
- **覆盖什么**：infographic-creator 技能对应的在线编辑器，54 个内置模板与 DSL 语法的可视化预览。
- **何时查**：想在线试 infographic DSL、挑模板名、看渲染效果时。

## 5. T8 叙事文本仓库
- **GitHub**: <https://github.com/antvis/T8>
- **覆盖什么**：narrative-text-visualization 技能背后的 T8 引擎，实体标注语法、渲染 API。
- **何时查**：要产 T8 叙事报告 HTML、查 `[文本](entityType, key=value)` 标注语法时。

## 6. T8 快速上手
- **Quick Start**: <https://github.com/antvis/T8/blob/main/site/en/tutorial/quick-start.md>
- **覆盖什么**：`new Text(container).theme('light').render(T8字符串)` 的最小用法、t8.min.js 的 CDN 地址。
- **何时查**：拼 T8 单文件 HTML 骨架、查 CDN script 与渲染调用时。

---
**首要资料**（每课结尾推荐的 `officialLinks[0]`）：GitHub 仓库主页
<https://github.com/antvis/chart-visualization-skills>
