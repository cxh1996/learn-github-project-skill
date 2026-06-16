# Outline · Presenton(use 模式)课程大纲

> 基于 `research.lessonsProposal` 生成,共 4 课。第 1 课 = 跑起来 + 最小样例;最后一课落到「抽取可复用 HTML 模板」。

---

## 第 1 课 · Docker 一行跑起来 + 第一份 AI 演示
- **文件**:`lessons/0001-docker-run-and-first-deck.html`
- **目标**:启动容器、打开 `http://localhost:5000`,用 prompt 生成一份 5 页演示并导出,理解「本地隐私运行」。
- **为什么需要它**:不先跑起来,后面所有能力都无从谈起。这是最小可重复的成功路径——一条 `docker run` 就拥有一个 Gamma 的本地替代品。

## 第 2 课 · 模型与图片源:BYOK + Ollama 本地
- **文件**:`lessons/0002-models-and-image-providers.html`
- **目标**:用环境变量在 OpenAI / Gemini / Anthropic / Ollama(本地)之间切换 LLM,并切换图片 provider,理解多 provider 组合。
- **为什么需要它**:成本、隐私、可用性都取决于「用哪个模型 + 哪个图片源」。掌握 BYOK 组合,才能真正把它当成自己的工具,而不是被默认配置绑死。

## 第 3 课 · API / MCP 程序化生成
- **文件**:`lessons/0003-api-and-mcp-generation.html`
- **目标**:用 `POST /api/v1/ppt/presentation/generate` 或 MCP 让 agent 生成演示,理解集成点。
- **为什么需要它**:UI 手点适合一次性;要批量、要嵌入产品、要让 AI agent 自动产出,就必须走 API/MCP。这是从「用户」变成「集成者」的临门一脚。

## 第 4 课 · 抽取模板:HTML + Tailwind 单页幻灯骨架
- **文件**:`lessons/0004-extract-single-slide-template.html`
- **目标**:仿 Presenton「幻灯 = HTML + Tailwind 模板」的理念,做一个 standalone、Tailwind(CDN)驱动的**单页幻灯片骨架**,含标题/副标题/要点/配图占位,注释说明「让 AI 把每页内容填进对应占位」,供 AI 填充。
- **为什么需要它**:这是本课的最终交付——把应用里的能力抽成一份**脱离应用也能用的可复用 HTML 模板**,完成「学会用 → 能复用」的闭环。
