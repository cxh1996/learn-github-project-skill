# Resources · Presenton 官方资料沉淀

> 所有事实来自本地 research JSON(`presenton-presenton.json`),命令/参数均引自官方文档约定。

## 官方资料清单

| 资料 | 链接 | 覆盖什么 | 何时查 |
| --- | --- | --- | --- |
| GitHub 仓库 | https://github.com/presenton/presenton | README、Docker 启动命令、环境变量、Roadmap、release | 装它、查可用环境变量、看最新功能进度 |
| 官方文档 | https://docs.presenton.ai | 详细安装、API、MCP、自定义模板文档 | 写代码集成、查 API body 字段、查 MCP 接法 |
| 官网 | https://presenton.ai | 项目介绍、特性总览、托管版入口 | 想了解它是什么 / 给别人介绍时 |

## research 沉淀要点(随时可查)

### 它是什么
开源、**本地运行**的 AI 演示文稿生成器。用 OpenAI / Gemini / Claude 或自托管模型(Ollama),从 prompt 或上传文档生成演示。支持自定义 HTML + Tailwind CSS 模板/主题、AI 从现有 PPTX 生成模板、导出 PPTX/PDF。**内置 MCP server**,可作 API 服务部署。许可证 Apache 2.0。

### 安装(Docker 一行)
```
docker run -it --name presenton -p 5000:80 -v "./app_data:/app_data" ghcr.io/presenton/presenton:latest
```
浏览器开 `http://localhost:5000`。可用 `-e` 注入 `LLM=` / `*_API_KEY` / `IMAGE_PROVIDER` 等环境变量。

### HTML 输出机制(关键)
幻灯片本身用 **HTML + Tailwind CSS 模板**渲染。生成流程:
```
输入 prompt → 生成大纲 → 选主题 → AI 逐页填充 → 应用内呈现/编辑 → 导出 PPTX/PDF
```
**每页 = 一份 HTML 模板的渲染结果。** API/MCP 可程序化生成。

### 核心语法 / API / CLI 速查
- **Docker**:`ghcr.io/presenton/presenton:latest`,映射端口 5000、挂载 `./app_data`
- **环境变量**:
  - `LLM=openai/google/anthropic/ollama/custom`
  - 对应 `*_API_KEY` / `*_MODEL`
  - `IMAGE_PROVIDER=dall-e-3/gemini_flash/pexels/pixabay/comfyui` 等
- **API**:`POST /api/v1/ppt/presentation/generate`
  - body 含 `content / n_slides / language / template / tone / verbosity / export_as / include_*`
- **自定义模板**:开发者可用 HTML + Tailwind CSS 写演示模板,可经 API 取用(Roadmap 已勾选完成)
- **MCP server**:内置,可让 AI agent 直接生成演示
- **UI 流程**:prompt → 大纲审阅 → 选主题 → 实时生成 → 导出 PPTX/PDF

### 可复用模式(reusablePatterns)
1. 「**HTML + Tailwind 单页幻灯片**」即模板的最小单位:一张幻灯 = 一段结构化 HTML(标题/正文/要点/配图),AI 填占位。
2. **大纲 → 逐页填充**的生成 pipeline 模式。
3. 把品牌主题固化为 **Tailwind 主题变量**复用。

### Gotchas(坑)
- 默认端口 **5000**;数据落在挂载的 `./app_data`。
- `CAN_CHANGE_KEYS=false` 可**隐藏并锁定 API Key**(团队部署用)。
- 支持 GPU:`--gpus=all` 配合 NVIDIA Container Toolkit 跑本地 Ollama。
- **导出 PDF 走 PPTX 转换**;PPTX 是主输出。
