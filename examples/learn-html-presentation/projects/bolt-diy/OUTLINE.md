# bolt.diy · 课程大纲(use 模式)

> 共 5 课。每课单一紧密目标,最后落到「抽取可复用 HTML 模板」。
> 所有命令/事实取自仓库调研,未编造。

---

## 第 1 课 · 把 bolt.diy 跑起来:本地安装与最小样例
- **目标**:用 `pnpm install` + `pnpm run dev` 起服务,在 http://localhost:5173 填一个 API key,输入 "Build a snake game" 跑通 AI→生成→预览全链路。
- **为什么需要它**:不亲手跑一遍,后面所有「协议」「模板」都是空谈。第一课必须让你拿到「我让它生成了一个能玩的页面」这个具体小胜利。
- **文件**:`lessons/0001-run-and-minimal-example.html`

## 第 2 课 · 读懂产物语言:boltArtifact / boltAction 协议
- **目标**:搞清 `type=file/shell/start` 各自如何被解析、为何必须写完整文件、file 内容如何去 markdown 代码块包裹,看懂 AI 实际吐出的协议长什么样。
- **为什么需要它**:你想抽模板,就必须先看懂 AI 在「说什么」。这课是 use 模式里最接近协议本质的一课,也是第 5 课抽 prompt 骨架的前置。
- **文件**:`lessons/0002-boltartifact-and-boltaction-protocol.html`

## 第 3 课 · WebContainer 运行时与 iframe 预览
- **目标**:理解 `WebContainer.boot` 的 `coep`/`workdirName` 参数、dev server 如何暴露 `*.local-credentialless.webcontainer-api.io` URL、iframe 的 `sandbox`/`allow` 白名单如何设定。
- **为什么需要它**:「生成的东西在哪跑、为什么能在 iframe 里看到」是预览链路的核心,也是第 5 课抽「iframe 沙箱预览壳」模板的前置。
- **文件**:`lessons/0003-webcontainer-and-iframe-preview.html`

## 第 4 课 · 多模型接入与 Starter 模板体系
- **目标**:掌握如何配/换一个 provider(填 key)、如何用 14 个 STARTER_TEMPLATES 把整个 `githubRepo` 灌进 WebContainer 作为起点。
- **为什么需要它**:日常用最大的两个开关就是「换模型」和「选模板」。学会这俩,你才算真正在「用」它。
- **文件**:`lessons/0004-providers-and-starter-templates.html`

## 第 5 课 · 动手抽取可复用模板(落点)
- **目标**:产出两个模板——①一套通用的 `<boltArtifact>/<boltAction>` system-prompt 骨架(含 `{{cwd}}`/`{{examples}}` 占位符),让任意 LLM 生成可运行项目;②一个 Vite 最小可跑 Web 应用产物骨架(`package.json`+`index.html`+`main.tsx`+`App.tsx` 四文件占位符)+ 一个简化版 iframe 沙箱预览壳。
- **为什么需要它**:这是本套课的落点——把 bolt.diy 的能力「固化」成你能带走、能在别处复刻的东西。
- **文件**:`lessons/0005-extract-reusable-templates.html`

---

## 配套速查表
- **文件**:`reference/cheatsheet.html`
- 内容:核心协议标签(`boltArtifact`/`boltAction`)、安装命令、API key 配置、WebContainer 限制、Starter 模板清单。打印友好。
