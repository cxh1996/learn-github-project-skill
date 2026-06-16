# RESOURCES · AntV Infographic

> 所有链接来自调研 JSON 的 `officialLinks`，配合每条「覆盖什么 / 何时查」使用。

## 官方资料清单

| 资料 | 链接 | 覆盖什么 | 何时查 |
| --- | --- | --- | --- |
| GitHub 仓库 | https://github.com/antvis/infographic | 源码、issues、版本、Skills 目录、模板源 | 查最新版本、报 bug、看官方 Skills 集成、确认命令是否最新 |
| 官网首页 | https://infographic.antv.vision | 项目定位、特性概览、入口 | 第一次接触项目，了解「它是什么、解决什么」 |
| Learn 教程站 | https://infographic.antv.vision/learn | 官方语法教程、示例 | 想系统学语法、查模板示例、对照本课程内容 |
| Gallery 模板画廊 | https://infographic.antv.vision/gallery | 约 200 个内置模板的真实效果 | 选模板、挑主题、看渲染效果再决定用哪个 |

## 调研要点沉淀（来自 research JSON）

### 它是什么
- AntV 下一代「声明式信息图可视化引擎」，用一套信息图语法快速渲染高质量信息图。
- 专为 **AI 生成 / 流式输出** 调优：语法高容错，AI 边吐边 `render(buffer)` 渐进呈现。
- 内置约 **200 个信息图模板** + 数据项组件与布局，分钟级产出专业信息图。
- 内置**编辑器**可二次编辑 AI 结果；默认 **SVG** 输出保证保真与可编辑性。

### 怎么用（HTML 输出机制）
- 提供 npm 包 `@antv/infographic`。
- `new Infographic({container, ...}).render(信息图语法字符串)` 即在容器渲染。
- 语法是「声明式文本 DSL」：`infographic <模板名>` 首行 + `data` 段 + `lists`（`- label` / `desc` 缩进表达层级）。
- 默认渲染输出 SVG；`editable: true` 开启内置编辑器。

### 安装
```
npm install @antv/infographic
```

### 最小样例（取自 research.minimalExample）
```js
import { Infographic } from '@antv/infographic';
const ig = new Infographic({
  container: '#container', width: '100%', height: '100%', editable: true,
});
ig.render(`
infographic list-row-simple-horizontal-arrow
data
  lists
    - label Step 1
      desc Start
    - label Step 2
      desc In Progress
    - label Step 3
      desc Complete
`);
```

### 核心 API / 语法（取自 research.keySyntaxOrApis）
- `new Infographic({container, width, height, editable})`：创建实例，`editable` 开启内置编辑器。
- `instance.render(语法字符串)`：按声明式语法渲染信息图。
- 信息图语法 DSL：首行 = 模板名（如 `list-row-simple-horizontal-arrow`）；随后 `data` 段 + `lists` 列表（`- label` / `desc` 缩进表达层级）。
- 流式渲染：循环 chunk 累加 buffer 后反复 `render(buffer)`，渐进呈现（语法高容错）。
- 约 200 个内置模板 + 主题系统（手绘 / 渐变 / 图案 / 预设主题，可深度定制）。
- 默认 SVG 输出（高保真、易编辑）。
- Skills 集成 AI agent：`infographic-creator`（出 HTML）/ `infographic-syntax-creator` / `structure-creator` / `item-creator`。

### 易踩的坑（取自 research.gotchas）
- 包名是 `@antv/infographic`；npm 装的是渲染引擎，模板随包内置。
- 信息图语法是容错的 DSL，适合 AI 流式输出，但要遵循「模板名 + data 段」结构。
- `editable: true` 启用内置编辑器，AI 生成后可继续可视化编辑。
- 默认 SVG 渲染，便于二次编辑与高保真。

### 可复用模式（取自 research.reusablePatterns）
1. **极简页面**：一个挂载容器 + `render(DSL)`，AI 输出 DSL 文本即得信息图。
2. **流式渲染循环**：AI 边生成边渲染，做「实时信息图生成」演示。
3. **模板选型**：200 内置模板做选型（list / timeline / 流程 / 对比），配主题快速出图。

---

配套：[MISSION.md](./MISSION.md) · [OUTLINE.md](./OUTLINE.md) · [速查表](./reference/cheatsheet.html)
