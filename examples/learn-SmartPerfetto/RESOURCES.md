# SmartPerfetto Resources · 聚焦"最终输出结果"管线

> 知识只从这里取。内部实现的真相在源码与官方文档里,不在模型记忆里。
> 下面每条都已**验证存在**(2026-06 通过 GitHub API / raw 确认),并标注"覆盖什么 / 哪一课用"。

## A. 入门与全景(第 1 课主依据)

- [README(Architecture / Key Components / Project Structure 段)](https://github.com/Gracker/SmartPerfetto#architecture)
  系统三层结构(Frontend 插件 / Backend Express / trace_processor_shell 池)、组件清单(ClaudeRuntime / MCP Server / Skill Engine / Verifier / Artifact Store / SQL Summarizer)、目录职责。**建立全局地图的第一站**。
- [docs/architecture/overview.md](https://github.com/Gracker/SmartPerfetto/blob/main/docs/architecture/overview.md)
  官方架构总览(请求流、runtime、skill/strategy 协作)。
- [docs/architecture/technical-architecture.md](https://github.com/Gracker/SmartPerfetto/blob/main/docs/architecture/technical-architecture.md)
  技术架构与扩展指南。
- [CLAUDE.md(根目录)](https://github.com/Gracker/SmartPerfetto/blob/main/CLAUDE.md)
  项目入口指南。**关键规则**:"Preserve the AI output contract: final conclusions, evidence/claim verification, identity resolution, reports, snapshots, CLI output, and frontend chat projection are **separate surfaces**." —— 这是理解"为什么有多个结果出口"的总纲。

## B. 数据契约 / 信封(第 2-3 课主依据)

- [backend/docs/DATA_CONTRACT_DESIGN.md](https://github.com/Gracker/SmartPerfetto/blob/main/backend/docs/DATA_CONTRACT_DESIGN.md) ✅ 已读全文
  **DataEnvelope v2.0** 设计:`meta / data / display` 三段式信封、ColumnDefinition 自描述列、DataType/DataSource/DisplayLayer/DisplayFormat 枚举、Skill→SQL→AI→诊断 四种数据流转成信封、SSE 传输、HTML 报告复用同一信封、迁移策略。**第 3 课核心**。
- 源码:`backend/src/services/skillEngine/skillAnalysisAdapter.ts`(layered 结果解包 + 统一 DisplayResult 转换)、`backend/src/services/agentResultNormalizer.ts`。

## C. 结论契约 —— "最终结果"的字面结构(第 4 课核心)

- 源码:[`backend/src/agent/core/conclusionContract.ts`](https://github.com/Gracker/SmartPerfetto/blob/main/backend/src/agent/core/conclusionContract.ts) ✅ 已读全文
  `ConclusionContract`(`schemaVersion: 'conclusion_contract_v1'`):`mode` / `conclusions` / `clusters` / `evidenceChain` / `claims` / `uncertainties` / `nextSteps` / `metadata`。Claim 的 `kind`(numeric/causal/...)、`references`(artifactId/rowIndex/rowSelector/sourceToolCallId)、`supportLevel`(verified/partial/inference/unsupported)。**这就是"最终输出结果"的形态定义**。
- 源码:`backend/src/agent/core/conclusionGenerator.ts`(产出结论)、`conclusionSceneTemplates.ts`(场景化结论模板)、`emittedEnvelopeRegistry.ts`(已发射信封登记)。
- 配置:`backend/skills/config/conclusion_scene_templates.yaml`(+ `.base.yaml`)。
- 文档:[docs/features/evidence-contract-v1/](https://github.com/Gracker/SmartPerfetto/tree/main/docs/features/evidence-contract-v1) —— 证据契约 v1 设计(待逐课精读)。

## D. 校验闭环:Claim 校验 + 4 层 Verifier(第 5 课核心)

- 源码:`backend/src/agentv3/claudeVerifier.ts`(4 层校验 + 反思重试)、`backend/src/services/verifier/deterministicClaimVerifier.ts`、`backend/src/services/verifier/claimVerificationRunner.ts`、`backend/src/types/claimVerification.ts`。
- 文档:[docs/features/deterministic-claim-verifier/](https://github.com/Gracker/SmartPerfetto/tree/main/docs/features/deterministic-claim-verifier)(含 `README.md`、`review-rounds.md`)。
- 策略:`backend/strategies/verifier-misdiagnosis.strategy.md`、`backend/strategies/scene-reconstruction-verifier.template.md`。

## E. 输出闸门与交付出口(第 6 课核心)

- 源码:[`backend/src/services/finalResultQualityGate.ts`](https://github.com/Gracker/SmartPerfetto/blob/main/backend/src/services/finalResultQualityGate.ts) ✅ 已读部分
  质量闸门:判定 provider 是否产出"可独立交付的完整结论",否则标记 `partial`(issue code: empty_conclusion / plan_summary_fallback / process_narration_conclusion / missing_final_report_heading / sparse_unverified_conclusion / scene_contract_incomplete / ...)。
- 源码:`backend/src/services/finalReportContractGate.ts`、`backend/src/agentv3/claudeSseBridge.ts`(SDK stream → 前端 SSE 事件)、`backend/src/services/htmlReportGenerator.ts`(静态 HTML 报告)、`backend/src/services/analysisResultSnapshotPipeline.ts`(快照)、`backend/src/services/resultExportService.ts`(导出)、`backend/src/routes/agentRoutes.ts` + `analysisResultRoutes.ts`。
- 前端消费(了解即可):`perfetto/ui/src/plugins/com.smartperfetto.AIAssistant/sse_event_handlers.ts`。
- API:[docs/reference/api.md](https://github.com/Gracker/SmartPerfetto/blob/main/docs/reference/api.md) —— `POST /api/agent/v1/analyze`、`GET /api/agent/v1/:id/stream`(SSE)、`status`、`resume`、`scene-reconstruct`。

## F. Token 经济(穿插,服务于"参考实现")

- `backend/src/agentv3/artifactStore.ts`(Skill 结果缓存成紧凑引用,~3000 tokens/skill)、`backend/src/agentv3/sqlSummarizer.ts`(SQL 结果压缩成统计+样本,~85% token 节省)、`backend/src/services/artifactCompression.ts`。

## G. 贯穿性背景(按需查)

- [docs/architecture/agent-runtime.md](https://github.com/Gracker/SmartPerfetto/blob/main/docs/architecture/agent-runtime.md) —— runtime 选择机制(理解结论由谁产出)。
- [backend/docs/state-machines.md](https://github.com/Gracker/SmartPerfetto/blob/main/backend/docs/state-machines.md) —— agent 循环状态机。
- [docs/reference/skill-system.md](https://github.com/Gracker/SmartPerfetto/blob/main/docs/reference/skill-system.md) —— YAML Skill DSL(第 2 课用到结构,不深究业务 SQL)。
- [docs/reference/mcp-tools.md](https://github.com/Gracker/SmartPerfetto/blob/main/docs/reference/mcp-tools.md) —— 20 个 MCP 工具(其中 `submit_*` / `fetch_artifact` 与结果产出相关)。
- [Gracker 博客 androidperformance.com](https://androidperformance.com/) —— 作者 Perfetto/性能背景(理解设计意图)。

## H. 已排除(不是本工作区重点,需要时另开)

- 146 个 Skill 的具体业务 SQL —— 属"输入/分析"侧领域知识。
- 企业功能(多租户/RBAC/OIDC/CI 门禁)—— 见 `docs/features/enterprise-multi-tenant/`。
- Perfetto UI 前端组件实现、`trace_processor_shell` 内部。

## Gaps(逐课精读时再补)

- `evidence-contract-v1/`、`deterministic-claim-verifier/` 目录内具体文件尚未逐个精读——第 4、5 课生成前补读。
- 结论如何从 narrative 反推 claims(`derivedFromNarrativeEvidenceMatch` 分支)的完整实现待第 4 课精读 `conclusionGenerator.ts`。
