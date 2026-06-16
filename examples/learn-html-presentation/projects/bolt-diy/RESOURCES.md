# bolt.diy · 官方资料清单

> 每条标注「覆盖什么 / 何时查」。所有事实均来自本地调研,命令/链接保留英文。

## 首要权威资料(按优先级)

### 1. GitHub 仓库主页
- 链接:https://github.com/stackblitz-labs/bolt.diy
- 覆盖什么:README 安装方式(桌面/Node/Docker/Git 四条)、功能列表、配置说明、社区入口。
- 何时查:**第 1 课装环境时**;任何「官方推荐怎么装」的疑问都先翻 README。

### 2. 官方文档站
- 链接:https://stackblitz-labs.github.io/bolt.diy/
- 覆盖什么:用户文档、配置项、常见问题、各 LLM 接入说明。
- 何时查:**配 API key、加新 provider、调参数**时;比 README 更细的使用文档。

### 3. 在线 demo / 项目主页
- 链接:https://bolt.diy
- 覆盖什么:不装环境直接在线试用;快速验证「它到底能干什么」。
- 何时查:**想先眼见为实、不想本地装**时;但在线版功能/模型可能受限。

## 辅助资料

### 4. 桌面端下载
- 链接:https://github.com/stackblitz-labs/bolt.diy/releases/latest
- 覆盖什么:Win/macOS/Linux 二进制桌面应用;macOS 若报「已损坏」执行 `xattr -cr /path/to/Bolt.app`。
- 何时查:**想要桌面端、不想折腾 Node 环境**时。

### 5. 社区(ottomator)
- 链接:https://thinktank.ottomator.ai
- 覆盖什么:社区讨论、问题求助、经验分享。
- 何时查:**踩坑搜不到答案、想看别人怎么用**时。

### 6. bolt.diy Expert(实验性 agent)
- 链接:https://studio.ottomator.ai
- 覆盖什么:实验性 agent 平台,进阶玩法。
- 何时查:**想看 bolt.diy 团队在做什么新东西**时(本课不深入)。

### 7. 路线图
- 链接:https://roadmap.sh/r/ottodev-roadmap-2ovzo
- 覆盖什么:项目发展方向、待办。
- 何时查:**评估要不要押注这个项目**时。

## 关键事实沉淀(来自仓库调研)

### 它怎么工作(一句话)
LLM 在回复中输出 `<boltArtifact>` 包裹的若干 `<boltAction>`,action 的 type 有 `file`(写文件,必须写**完整文件内容**)、`shell`(跑命令,如 `npm install`)、`start`(启动 dev server)、`supabase`(数据库迁移)。`app/lib/runtime/message-parser.ts` 的 `StreamingMessageParser` 边流式接收边解析,把 file 内容写入 WebContainer 的虚拟文件系统(工作目录 `/home/project`)。WebContainer(`@webcontainer/api` 1.6.1,`coep:'credentialless'` boot)跑起 Vite dev server 并暴露形如 `https://<id>.local-credentialless.webcontainer-api.io` 的预览 URL,`Preview.tsx` 用 `<iframe sandbox="allow-scripts allow-forms ... allow-same-origin">` 渲染。

### 四种安装方式(来自 README)
- **A 桌面**:去 releases/latest 下二进制(macOS 报损坏用 `xattr -cr`)。
- **B Node(推荐新手)**:装 Node.js LTS → `npm install -g pnpm` → `pnpm install` → `pnpm run dev`(默认 http://localhost:5173)。
- **C Docker**:`cp .env.example .env` 与 `.env.local` 填 key → `pnpm run dockerbuild`(开发)或 `dockerbuild:prod`(生产)→ `docker compose --profile development up` 或 `docker run --rm -p 5173:5173 --env-file .env.local bolt-ai:latest`。
- **D Git(开发者)**:`git clone -b stable https://github.com/stackblitz-labs/bolt.diy.git` → `cd bolt.diy` → `pnpm install` → `pnpm run dev`。

### 协议关键约束
- 每个项目用一个 `<boltArtifact title="..." id="...">` 包裹(系统提示要求每项目一个综合 artifact)。
- `<boltAction type="file">` **必须写整个文件**——WebContainer 不支持 diff/patch;`filePath` 相对 `/home/project`。
- `<boltAction type="shell">` 可用命令见白名单:`cat/cp/ls/mkdir/node/python3/curl/jq` 等,**无 git、无 C 编译**。
- `<boltAction type="start">` 启动 dev server,触发 Preview iframe 刷新(仅在必要时或装完依赖后用)。

### API key 两种存法
- `.env.local`:`OPENAI_API_KEY=…`、`ANTHROPIC_API_KEY=…`、`OLLAMA_BASE_URL=http://127.0.0.1:11434`、`LMSTUDIO_BASE_URL=http://127.0.0.1:1234` 等(生产推荐)。
- UI 设置面板:存浏览器 cookie(换浏览器会丢)。

### 14 个内置 Starter 模板(`STARTER_TEMPLATES`,`app/utils/constants.ts`)
Expo / Astro / NextJS+shadcn / Vite+shadcn / Qwik / Remix / Slidev / SvelteKit / Vanilla Vite / Vite React / Vite TS / Vue / Angular / SolidJS。每个指向一个 `githubRepo`,新建项目时可选。
> 注意:SvelteKit 那条的 `githubRepo` 写成 `bolt-sveltekit-template`(缺 owner 前缀,疑似笔误),用该模板时可能拉取失败。

### 易踩的坑
- 默认 `http://localhost:5173`;Docker 生产镜像也暴露 5173,注意 `0.0.0.0` 绑定。
- API key 换浏览器会丢(cookie 方式);生产用 `.env.local`。
- macOS 桌面端首次打开若报「已损坏」需 `xattr -cr`。
- 商用生产跑 WebContainer API 需商业授权(POC/原型免费)。
