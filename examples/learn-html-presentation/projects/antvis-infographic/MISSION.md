# MISSION · AntV Infographic（use 模式）

> 这是 skill 根据仓库调研推断的目标初稿。如果与你真实意图不符，请直接改。

## Why（为什么学它）

AntV Infographic 是蚂蚁 AntV 的下一代「声明式信息图可视化引擎」。它能让你用一段**文本 DSL**（模板名 + data 段）在浏览器里秒级渲染出高质量、默认 SVG 输出的信息图，并且**专为 AI 生成 / 流式输出调优**——语法高容错，AI 边吐边渲染即可渐进呈现。

对学习者而言，它的价值是：

- 把「要点 / 步骤 / 对比」这类结构化文本，立刻变成一张精美的可编辑信息图。
- AI agent 直接产出 DSL 文本，前端一个 `render()` 就成图，省掉手写 SVG/Canvas。
- 内置约 200 个模板 + 主题系统，选型即出图，分钟级产出专业结果。

## Success looks like（学成的样子）

学完这套课程，你应当能够：

1. **跑起来**：装好 `@antv/infographic`，用 `new Infographic({...}).render(DSL)` 在浏览器看到一张 SVG 信息图。
2. **读懂并写对语法**：掌握「首行模板名 + data 段 + lists 的 label/desc 层级」结构，照着写出不同类型的信息图。
3. **流式渲染**：用 chunk 累加 + 反复 `render(buffer)` 的循环，实现「AI 边生成边出图」的实时效果。
4. **抽取可复用模板**：从约 200 个内置模板里选型、切主题，并把它固化成一个可复用的 standalone HTML 模板（挂载容器 + 示例 DSL + 注释占位）。

## Constraints（约束）

- 本课程是 **use 模式**：聚焦「怎么用」，不深挖源码实现原理。
- 所有命令 / 代码 / 参数均来自本地调研 JSON（`_research/antvis-infographic.json`），不臆造。
- 包名严格写作 `@antv/infographic`；npm 装的是渲染引擎，模板随包内置。
- 默认输出是 SVG；`editable: true` 才会启用内置编辑器。

## Out of scope（不在范围内）

- 源码内部实现 / 渲染管线原理（属于 internals 模式）。
- 模板贡献 / 引擎二次开发 / 自研新模板组件。
- 与其他 AntV 库（G2 / G6 / L7）的横向对比。
- 部署到生产环境的高并发 / 权限 / 性能调优。

---

相关文件：[RESOURCES.md](./RESOURCES.md) · [OUTLINE.md](./OUTLINE.md) · [速查表](./reference/cheatsheet.html)
