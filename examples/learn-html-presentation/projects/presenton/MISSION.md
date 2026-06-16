# Mission · Presenton(use 模式)

> 注:这是 skill 根据 research 推断的学习目标初稿,不对请直接改。

## Why(为什么要学它)

Presenton 是一个**完全本地运行**的开源 AI 演示文稿生成器,被定位为 Gamma / Beautiful AI 的本地替代品。它的核心价值有两个:

1. **隐私 + 可控**:演示内容、上传的文档、API Key 都在你自己的机器/容器里,不经过任何中间云。对内训、商业方案、涉密内容尤其重要。
2. **可抽取的 HTML 模板理念**:它的每一张幻灯片本质上就是「一段 HTML + Tailwind CSS 模板,AI 把内容填进占位」。这意味着我们学会用它之后,可以把这套理念抽出来——自己写一份 standalone 的单页幻灯 HTML 模板,让任意 LLM 填充,脱离这个应用也能用。

## Success looks like(怎样算学会)

学完这套课程,你应该能做到:

- 用 **Docker 一行命令**把 Presenton 跑起来,在 `http://localhost:5000` 用 prompt 生成一份 5 页演示并导出 PPTX。
- 用**环境变量**在 OpenAI / Gemini / Anthropic / Ollama(本地)之间切换 LLM,并切换图片来源 provider,理解 BYOK(Bring Your Own Key)组合。
- 用 **HTTP API 或 MCP server** 让程序/AI agent 程序化生成演示,而不是手点 UI。
- **抽取出一个可复用的「单页幻灯 HTML 模板」**(HTML + Tailwind CDN,含标题/副标题/要点/配图占位),让它能脱离 Presenton 被任意 LLM 填充——这是本课的最终交付物。

## Constraints(边界 / 必须遵守)

- 所有命令、API 路径、环境变量名**只取自本地 research JSON**,不臆造。
- 默认端口 `5000`;数据落在挂载的 `./app_data` 目录——别丢容器就丢数据。
- PPTX 是主输出格式,**PDF 走 PPTX 转换**;不是原生 PDF。
- 本课程是 **use 模式**:学怎么用,不深读源码实现。

## Out of scope(不在这套课里)

- 不读源码、不讲架构原理(那是 internals 模式的事)。
- 不做主题/模板市场的二次开发,不深入 Tailwind 进阶用法。
- 不覆盖 Docker / GPU / NVIDIA Container Toolkit 的底层安装细节(只点到为止)。
