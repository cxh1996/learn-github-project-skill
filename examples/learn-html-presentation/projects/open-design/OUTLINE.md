# Open Design(use 模式)· 课程大纲

> 基于 research.lessonsProposal,共 4 课。每课单一紧密目标,最后一课落到「抽取一个可复用的 HTML 模板」。

---

## 第 1 课 · 装好 OD(桌面应用 / 装进 agent / Docker)
- **目标**:从三条路径里选一条把 Open Design 跑起来,在入口页选 skill + design system + 写一句 brief,看到第一个 HTML artifact。
- **为什么需要它**:OD 没有单一「正确」装法 —— 桌面应用零配置但吃 GUI、装进 agent 无 UI 但最贴你的工作流、Docker 适合服务器。先跑通一条,才有后面三课。

## 第 2 课 · 三层组合:SKILL.md 技能 + DESIGN.md 品牌 + plugin
- **目标**:理解 OD 的核心架构是「技能 / 设计系统 / 插件」三件套可组合,亲手换一个 DESIGN.md 看产出换皮。
- **为什么需要它**:OD 的全部价值都在「品牌、品味、流程各自成文件、可版本化」上。不搞清三层关系,用 OD 就只是个聊天框。

## 第 3 课 · 从 agent 里用:`od` CLI 与 MCP server
- **目标**:用 `od mcp install <agent>` 把 OD 的 MCP server 装进某个 agent,用 `od search-files` / `od get-file` / `od plugin apply` 程序化产出。
- **为什么需要它**:GUI 模式逐次点选不可复现。CLI/MCP 才能把 OD 嵌进脚本、CI、或你自己的 agent 流水线,让产出可批量、可抽取。

## 第 4 课 · 抽取模板理念:DESIGN.md 令牌化迁移到自己模板(终点课)
- **目标**:把「9 段品牌契约」迁移成自己 `templates/` 各 HTML 模板的「设计令牌块」(配色/字体/间距/圆角 CSS 变量),实现换品牌不换内容。
- **为什么需要它**:OD 是桌面应用,搬不动它的代码;但它的「换 DESIGN.md 即换皮」可以下沉为一个 CSS 变量块,落到你自己的 HTML 模板库里。这是本课程的终点 —— 固化一个可复用的、令牌化的 HTML 模板。
