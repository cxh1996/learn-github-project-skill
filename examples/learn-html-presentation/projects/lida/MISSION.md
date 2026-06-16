# LIDA 课程 · Mission（use 模式）

> skill 推断的目标初稿,不对请改

## Why（为什么要学这个项目）
LIDA 是微软推出的「用 LLM 从数据自动生成可视化」的库（ACL 2023 论文）。它的核心价值不是某一个图表库，而是一种**范式**：把可视化当作「代码」——让 LLM 写出绘图代码、在沙箱执行、再用自然语言改图、解释、评估、修复。理解这套 pipeline，比单纯会用一个图表库更有迁移价值。

本课程的目标是**学会用 LIDA**，并**从中抽取一个可复用的 HTML 模板**（数据叙事三段式 → 多图数据看板）。

## Success（学完算成功的标志）
1. 能在本地装好 LIDA、设好 OpenAI key，对一份 csv 跑出第一张自动生成的图。
2. 能用自然语言对生成的图执行 edit / explain / evaluate / repair，理解「可视化为代码」。
3. 能起 LIDA 的 Web UI / API，知道如何把它嵌入自己的应用。
4. 能把「summarize → goals → visualize」的思路迁移成一个 standalone 的多图 HTML 数据看板模板。

## Constraints（约束 / 边界）
- **安全**：LIDA 会生成并**执行**代码，务必在沙箱环境运行；课程不教如何把 LIDA 部署到生产安全环境。
- **数据规模**：对列数多的数据集效果差，**≤10 列**为佳；大表需预处理取子集。
- **LLM 选择**：小 OSS LLM 指令遵循弱，课程示例默认用 OpenAI（GPT-3.5+/GPT-4）。
- **信息图（infographics）**为实验性功能，需额外 `pip install lida[infographics]` + GPU，本课程不深入。
- 课程**不**讲 LIDA 内部源码原理（那是 internals 模式的任务）。

## Out of scope（本课程不覆盖）
- LIDA 源码走读与架构剖析（属 internals 模式）。
- 信息图（stable diffusion / peacasso）的深度使用。
- 生产级沙箱安全方案与多用户隔离。
- ACL 论文的学术细节（仅作为延伸资料链接）。
