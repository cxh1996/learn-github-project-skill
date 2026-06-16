# Mission: 读懂 SmartPerfetto 的完整设计与扩展机制,抽出可复用骨架

## Why
你想**参考 SmartPerfetto 自己实现一个类似的 AI trace 分析项目**。要复刻一个这样的系统,需要搞懂它的完整设计与扩展机制:**自己设计的 agent 怎么搭的**(runtime-agnostic 大脑)、**skill 知识体系怎么设计的**(声明式流水线)、**结果怎么组织/校验/交付**(输出管线)、**怎么针对场景/厂商/知识库定制**(领域适配与扩展),以及**怎么自我进化**(self-improve)。SmartPerfetto 在每一块都沉淀了成熟、可迁移的设计决策。搞懂这些,你就能直接复用到自己的项目里。

## Success looks like
- 能用一张全景图复述 SmartPerfetto 的完整结构(四 runtime / MCP 工具 / Skill Engine / 输出管线 / 场景/厂商适配 / 知识库 / self-improve),并用"一次分析请求的生命周期"串起来。
- **(架构)** 能解释 `IOrchestrator` 合约为什么让"模型 SDK"与"分析能力"分层,以及 `McpToolRegistry` 为什么是工具的单一事实源。
- **(skill 设计)** 能读懂 skill YAML DSL,解释四类 taxonomy 与 modules/vendors/fragments 组合机制。
- **(输出)** 能逐字段讲透 **DataEnvelope** 和 **ConclusionContract**;能说清 **4 层校验 + Claim 证据闭环**为什么让结论可信;能区分报告/快照/CLI/聊天这些**分开的交付表面**。
- **(场景,问题②)** 能列出当前场景覆盖,能照着 `scrolling.strategy.md` 写一个新的 scene strategy(frontmatter + phase_hints + final_report_contract)。
- **(厂商,问题①)** 能解释 vendor override 机制,知道荣耀/某厂商手机使用时要注意什么(Trace tag、特有优化引擎如 TurboX、专属阈值),以及运行时如何自动探测厂商。
- **(知识库/修复,问题③)** 能解释 RAG 知识库 + code-aware 分析如何把性能现象映射到 **file:line + 源码 + diff 修复建议**,理解 `SymbolResolver` 与 `propose_patch` 三态(verified/sketch/unverified),以及为什么有"LLM 永不回显源码"的隐私护栏。
- **(自改进)** 能复述 self-improve 四层架构与"按风险分层 + 永不让 LLM 越权写盘"的核心取舍。
- 能抽出一条**可复用的最小骨架**:哪些设计必须保留、哪些可按场景简化。

## Constraints
- **模式**:`internals`(搞懂实现原理与设计决策,而非只是会用)。
- **聚焦**:SmartPerfetto 的**架构 + skill + 输出管线 + 领域适配(场景/厂商/知识库)+ 自我改进**几大块。**不**逐个深入 146 个 Skill 的具体业务 SQL、21 个 Jank 根因码等领域"内容"——我们学的是"设计"与"扩展机制",不是"内容"本身。
- **目标**:参考实现,不是逐行复刻。
- 资料来源全部基于仓库真实内容。关键文档已逐字精读:`agent-runtime.md`、`self-improving-design.md`、`DATA_CONTRACT_DESIGN.md`、`conclusionContract.ts`、`finalResultQualityGate.ts`、`codebase-aware-analysis/README.md`、honor override + vendor override 模板、`scrolling.strategy.md`、`CLAUDE.md`。

## Out of scope
- 单个 Skill 的具体业务 SQL 细节。
- Perfetto UI 前端组件实现(Mithril 层)。
- 企业 / SaaS 功能:多租户、RBAC、OIDC、配额、CI 门禁。
- `trace_processor_shell` 内部实现——当黑盒 HTTP RPC。
- self-improve 的 **L4(Skill SQL 自动 patch)**——占位 stub,不实现。
- code-aware 的 **patch 自动 apply / git 推 PR**——明确是非目标(只给 verified diff,不自动落地)。
- 4 个 runtime 各自 provider 接线细节——只学"为什么能 runtime-agnostic"。

<!--
说明:本 MISSION 已覆盖你三轮反馈的全部诉求(架构 / 输出 / 场景 / 厂商 / 知识库 / 自改进),贴合"参考实现一个类似项目"。
若想再聚焦某一部分或砍掉某块,直接说。
-->
