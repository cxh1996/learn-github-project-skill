# Resources · Presentation-AI (ALLWEONE)

官方资料清单 + 「覆盖什么 / 何时查」。所有要点沉淀自本地调研 JSON。

## 官方资料

### 1. GitHub 仓库（首要资料）
- 链接：https://github.com/allweonedev/presentation-ai
- **覆盖什么**：安装步骤、`.env` 配置项、目录结构说明、README 路线图（导出/功能完成度）、issue 与已知问题。
- **何时查**：跑不起来 / 配 `.env` 卡住 / 想确认某个命令（`pnpm dev`、`pnpm db:push` 等）时，先回 README。

### 2. 官方在线 Demo
- 链接：http://presentation.allweone.com
- **覆盖什么**：成品长什么样、生成流程的真实交互（不配环境也能体验）。
- **何时查**：想先看效果再决定要不要本地部署、或对照本地版确认 UI 行为时。

## 调研要点沉淀（来自 `_research/allweonedev-presentation-ai.json`）

### 它是什么
开源、AI 驱动的演示文稿生成器，Gamma.app 的开源替代。Next.js + React + Tailwind CSS 全栈应用；富文本与内容编辑用 **Plate Editor**（基于 ProseMirror）。

### 核心特性
- **大纲优先工作流**：先让 AI 生成可编辑大纲，确认后再逐页转成幻灯——避免一次性黑盒生成。
- **38 个内置主题** + 自定义主题（颜色/字体/布局，可保存复用）+ PPTX 主题导入。
- **实时生成 + 自动保存**。
- **演讲模式**、**公开分享链接**、**录制**（摄像头 + 麦克风）。
- **导出 PPTX**。

### 安装与运行
```
git clone → cd → pnpm install
→ 配 .env(DATABASE_URL Postgres、NEXTAUTH_*、GOOGLE_CLIENT_*、OPENAI_API_KEY 等)
→ pnpm db:push
→ pnpm dev   # 开 :3000
```
要求：Node 18+、PostgreSQL。

### 关键命令 / API
- `pnpm dev` / `pnpm build` / `pnpm start` —— 开发、构建、生产启动。
- `pnpm db:push` / `pnpm db:studio` —— 推送 schema 到数据库 / 打开 Prisma Studio 看表。
- **本地模型**：Ollama（`ollama pull llama3.1`）或 LM Studio（开 Server + CORS）；模型选择器会自动发现。

### 目录结构
- `src/ai` —— agents / tools（AI 调用层）。
- `src/app` —— 路由 / API / server actions（Next.js App Router）。
- `src/components/{notebook, presentation, plate, prose-mirror, ui}` —— UI 组件。
- `src/lib` —— models / themes / export。

### 媒体能力
图片生成（Together AI / FAL / Unsplash）、图表、信息图、嵌入。

### 可借鉴的复用模式（写课程时反复用到）
1. **「大纲优先」生成模式**：先结构化大纲、再逐页渲染——可迁移到自己的 AI→HTML 流水线。
2. **主题即配置**：38 主题 + 自定义，体现「内容与样式分离」。
3. **每页 = 一个可拖拽卡片 + 富文本块（Plate）**。

### 已知坑（Gotchas）
- 依赖重：需要 PostgreSQL + Google OAuth + 多个 provider key，自托管门槛较高。
- PPTX 导出「部分完成」，图片/组件未必 1:1 还原；PDF 导出尚未完成（README 路线图）。
- 本地模型需 LM Studio 开 CORS 或 Ollama 常驻。
- 38 主题库仍在扩充。

### 信心度
调研 `confidence: high`——以上事实可信度较高。
