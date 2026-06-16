# bolt.diy 课程 · Mission（use 模式）

> 注:这是 skill 基于仓库调研推断的目标初稿,不对请改。

## Why（为什么要学它）

[bolt.diy](https://github.com/stackblitz-labs/bolt.diy) 是 Bolt.new 的官方开源版:你用一句自然语言描述需求,选定 LLM(支持 OpenAI、Anthropic、Ollama 等 19+ 提供商),AI 直接在浏览器里生成完整的多文件 Node/Web 项目并实时预览。它把「对话 → 写文件 → 装依赖 → 启动 dev server → iframe 预览」整条链路全部跑在 **WebContainer**(浏览器内 Node 运行时)里,无需后端执行用户代码。

本课程聚焦 **use 模式**:不深挖源码原理,而是让你**真正会用它**——能在本机跑起来、能看懂 AI 产出的协议、能把这套「生成即预览」的能力抽取成自己可复用的 HTML 模板与提示词骨架。

## Success looks like（学成的样子）

学完这套课,你应该能做到:

1. 在本机用 `pnpm install` + `pnpm run dev` 起服务,填一个 API key,输入一句 prompt,亲眼看到「AI 文本 → 可玩页面」的全链路跑通。
2. 读得懂 AI 输出的 `<boltArtifact>` / `<boltAction type="file|shell|start">` 协议,知道它们如何被解析成 WebContainer 里的文件与命令。
3. 把「Vite 最小可跑 Web 应用」与「AI 项目生成 system-prompt 骨架」抽成两个带占位符的可复用模板,能在别处复刻「生成即预览」体验。

## Constraints（约束 / 边界）

- **WebContainer 限制**:浏览器内运行时,不支持 pip(仅 Python 标准库)、无 C/C++ 编译器、无原生 git、不能跑 diff/patch —— 所以提示词强制 LLM 写【完整文件】而非增量补丁。
- **浏览器要求**:必须用支持 SharedArrayBuffer/COEP 的现代浏览器;WebContainer boot 用 `coep:'credentialless'`,老浏览器或非 HTTPS 本地可能起不来。
- **包管理器**:pnpm 是硬性要求(`packageManager: pnpm@9.14.4`),用 npm/yarn 可能 lock 不一致;Node 需 `>=18.18.0`。
- **默认模型**:`claude-3-5-sonnet-latest`;新手建议用 Anthropic Claude Sonnet 系列,小模型/本地模型因 system prompt 未针对优化可能效果差。
- **商用授权**:商用生产环境跑 WebContainer API 需向 StackBlitz 购买商业授权(POC/原型免费),自托管做产品给客户用要留意许可。
- **stable 分支**:README 建议普通用户用 `stable` 分支(`git clone -b stable`),`main` 含 beta 功能更易出 bug。

## Out of scope（本课不覆盖）

- 深度源码原理(如 message-parser 的状态机细节、WebContainer 内部实现)—— 那是 `internals` 模式的事。
- 二次开发 / 给 bolt.diy 提 PR / 自定义主题。
- bolt.diy Expert(实验性 agent)的高级用法。
- 各 LLM 提供商账号申请与计费细节。
