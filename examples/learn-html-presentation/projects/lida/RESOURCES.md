# LIDA 课程 · RESOURCES（官方资料清单）

> 全部取自本地调研 JSON，链接均为官方/权威来源。每条标注「覆盖什么 / 何时查」。

## 1. GitHub 仓库（microsoft/lida）
- 链接：https://github.com/microsoft/lida
- **覆盖什么**：README、安装命令（`pip install -U lida`）、minimal example、API 列表、Web UI / docker 启动方式。
- **何时查**：第 1、2、3 课——装环境、跑通第一个例子、起 Web UI 时回查安装与命令。

## 2. 官方文档站
- 链接：https://microsoft.github.io/lida/
- **覆盖什么**：概念说明（summarize / goals / visualize / edit / explain / evaluate / repair / recommend / infographics）、各 API 参数、provider 切换（OpenAI / Azure OpenAI / PaLM / Cohere / HuggingFace）。
- **何时查**：任何一课想确认 API 参数、library 选项（matplotlib / seaborn / ggplot / altair）时查。

## 3. ACL 2023 论文（arXiv）
- 链接：https://arxiv.org/abs/2303.02927
- **覆盖什么**：LIDA 的完整 pipeline 设计、数据保真（data-faithful）信息图理念、评估方法。
- **何时查**：想理解「为什么这么设计」、写自己的总结/汇报时引用。日常使用不必读。

## 4. 官方教程 Notebook
- 链接：notebooks/tutorial.ipynb（仓库内）
- **覆盖什么**：可逐格运行的端到端示例——summarize、goals、visualize、edit、explain、evaluate、recommend、infographics 全流程。
- **何时查**：第 1、2 课动手时的最佳参照；改 library / persona 时抄参数。

---

## 关键事实速记（来自调研，供课程直接引用）
- **安装**：`pip install -U lida`（Python 3.10+，建议 Conda）；`pip install -U llmx openai`；`export OPENAI_API_KEY=<key>`。
- **可选信息图**：`pip install lida[infographics]`（需 GPU）。
- **Web 起法**：`lida ui --port 8080` 或 `docker compose up`。
- **核心 pipeline**：summarize 数据 → goals 生成目标 → visualize 生成并执行代码出图 → edit / explain / evaluate / repair / recommend。
- **关键 API**：
  - `Manager(text_gen=llm('openai'))`
  - `lida.summarize(data)`
  - `lida.goals(summary, n=N, persona=...)`
  - `lida.visualize(summary, goal, library='matplotlib')`
  - `lida.edit(code, summary, instructions)`
  - `lida.explain(code, summary)`
  - `lida.evaluate` / `lida.recommend`
  - `lida.infographics(visualization.raster, n=3, style_prompt)`（实验性）
- **可复用理念**：① summarize→goals→visualize 三段式数据叙事；② 可视化即代码（生成+执行+改+修）；③ grammar-agnostic（换库不换流程）。
