# 课程大纲 · SmartPerfetto(internals · 完整设计与扩展机制)

> **这是给你 review 的对象。** 大纲批准后,才会逐课生成正文(lessons/)。
> 觉得哪课该加 / 删 / 换顺序 / 改侧重,直接说;改到你满意为止。

- **项目**:[Gracker/SmartPerfetto](https://github.com/Gracker/SmartPerfetto)
- **模式**:`internals`
- **学习者目标假设**(来自 MISSION):读懂 SmartPerfetto 的完整设计与扩展机制(架构 / skill / 输出 / 场景 / 厂商 / 知识库 / 自改进),目标是参考实现一个类似项目。
- **结构**:分 4 大部分共 12 课。Part A 架构骨架 → Part B 输出结果管线 → Part C 领域适配与扩展(你的三个新问题) → Part D 进化与落地。
- **第 1 课选点理由**:internals 第一课必须先建全景地图——把所有子系统画在一张图上,用"一次分析请求的生命周期"串起来。后面 11 课都挂回这张图。

---

# Part A · 架构骨架(系统是怎么搭起来的)

### 第 1 课 · 系统全景:SmartPerfetto 的完整地图
- **目标**:画出全景图——四 runtime(共享 `IOrchestrator` 合约)/ MCP 工具(`McpToolRegistry` 单一事实源)/ Skill Engine / 场景与厂商适配 / 知识库(RAG + code-aware)/ 输出管线 / self-improve;用"一次分析请求从 `/analyze` 到最终交付"的生命周期把它们串起来;每个组件对应到真实源码目录。
- **为什么需要它**:整门课的坐标系。
- **配套产出**:`reference/architecture-overview.html`、`reference/source-map.html`。

### 第 2 课 · Agent 编排设计:runtime-agnostic 的"大脑"
- **目标**:解释"模型 SDK"与"分析能力"分层、`IOrchestrator` 如何让四 runtime 输出归一化成同一组 SSE/AnalysisResult/HTML;说清 `McpToolRegistry` 为何是工具单一事实源(Claude in-process MCP / OpenAI function tool 适配同一 descriptor);复述 agent 循环(scene 分类 → 动态 system prompt → SDK+MCP → verifier loop)与 fast/full/auto 三模式。
- **为什么需要它**:复刻 SmartPerfetto 先复刻大脑——这套 runtime-agnostic 设计是最该抄的架构决策。
- **精读**:`agentRuntime/runtimeSelection.ts`、`runtimeRegistry.ts`、`agentv3/claudeRuntime.ts`、`mcpToolRegistry.ts`、`sceneClassifier.ts`、`docs/architecture/agent-runtime.md`(已读全文)。

### 第 3 课 · Skill 系统设计:声明式 YAML 分析流水线
- **目标**:读懂 skill YAML(steps/sql/display/fragments);解释四类 taxonomy——atomic/composite/pipeline/deep;说清 modules(app/framework/hardware/kernel)/ vendors / fragments / `_template` 组合机制;论证"为什么不硬编码在 TS 里"。
- **为什么需要它**:Skill 是 agent 的知识单元。理解它的设计,你才知道怎么把自己领域的分析能力喂给 agent。
- **精读**:`docs/reference/skill-system.md`、`backend/skills/_template/*`、`backend/src/services/skillEngine/`、`pipelineSkillLoader.ts`。

---

# Part B · 输出结果管线(结果怎么被组织 / 校验 / 交付)

### 第 4 课 · 分层结果与 DataEnvelope:从 skill 产出到自描述信封
- **目标**:解释 L1-L4 分层结果;讲清 `skillAnalysisAdapter` 如何解包+归一化成统一 DisplayResult;逐段讲透 DataEnvelope 的 `meta/data/display` 与 ColumnDefinition;对照 `DATA_CONTRACT_DESIGN.md` 的 5 个老问题说清信封怎么化解。
- **为什么需要它**:结果可消费的地基——所有出口消费同一个信封。
- **精读**:`backend/docs/DATA_CONTRACT_DESIGN.md`(已读全文)、`skillEngine/skillAnalysisAdapter.ts`、`agentResultNormalizer.ts`。

### 第 5 课 · 结论契约 ConclusionContract:"最终输出结果"的字面结构
- **目标**:逐字段讲透 `conclusionContract.ts`(mode/conclusions/clusters/evidenceChain/claims/uncertainties/nextSteps/metadata);解释 Claim 的 `kind`+`references`(artifactId/rowIndex/rowSelector/sourceToolCallId);区分 claim 两种来源(`explicit_model_contract` vs `narrative_evidence_match`)。
- **为什么需要它**:"最终输出结果"的字面定义本身。
- **精读**:`agent/core/conclusionContract.ts`(已读全文)、`conclusionGenerator.ts`、`docs/features/evidence-contract-v1/`。

### 第 6 课 · 证据闭环与 4 层校验:结论为什么可信
- **目标**:说清 `claudeVerifier` 4 层校验(启发式/计划/假设/LLM)各查什么;解释 `deterministicClaimVerifier` 如何用 trace 数据回验每条 Claim 打 supportLevel(verified/partial/inference/unsupported);解释反思重试权衡;说清 verifier 误诊规则为何来自 strategy frontmatter。
- **为什么需要它**:可信度来源,最该原样抄的设计。
- **精读**:`agentv3/claudeVerifier.ts`、`services/verifier/deterministicClaimVerifier.ts`、`claimVerificationRunner.ts`、`docs/features/deterministic-claim-verifier/`。

### 第 7 课 · 输出闸门与多交付出口:结果怎么落到用户手里
- **目标**:解释 `finalResultQualityGate` 如何识别降级文本并标 `partial`;讲透 `claudeSseBridge` 如何把 SDK stream 转 SSE 8 类事件;说清为什么报告/快照/CLI/聊天是**分开的表面**;看懂 `htmlReportGenerator` 如何复用 DataEnvelope。
- **为什么需要它**:交付落地——"最终结果"是一组各司其职的交付物。
- **精读**:`services/finalResultQualityGate.ts`(已读部分)、`finalReportContractGate.ts`、`agentv3/claudeSseBridge.ts`、`services/htmlReportGenerator.ts`。

---

# Part C · 领域适配与扩展(怎么针对你的场景 / 设备 / 知识定制)★你的三个新问题

### 第 8 课 · 场景系统:覆盖了哪些场景 + 如何新增一个场景 ★(问题②)
- **目标**:列出当前 21 个场景(scrolling/startup/anr/game/memory/power/pipeline/network/...)并理解它们如何被 `sceneClassifier` 用 keywords 路由;读懂 `scrolling.strategy.md` 的结构(YAML frontmatter: `priority`/`required_capabilities`/`keywords`/`phase_hints`/`final_report_contract` + markdown body);**能照着写一个新场景的 `.strategy.md`**(定义 keywords 做路由、phase_hints 做阶段编排、final_report_contract 驱动质量门);理解 `validate:strategies` 校验 + `npm run test:scene-trace-regression` 回归。
- **为什么需要它**:你的应用有自己的性能场景(比如直播、IM、地图导航)。学会新增场景,你才能让分析覆盖你的业务,而不是只用现成的 21 个。
- **精读**:`backend/strategies/scrolling.strategy.md`(已读 frontmatter + phase_hints)、`sceneClassifier.ts`、`scenePlanTemplates.ts`、`.claude/rules/skills.md` / `prompts.md`、`skills/docs/*.sop.md`。

### 第 9 课 · 厂商适配:荣耀/某厂商手机使用时要注意什么 ★(问题①)
- **目标**:解释 vendor override 机制——`extends` 继承基础 skill、`vendor_detection`(signature patterns + confidence)自动探测、`additional_steps`(OEM 专属 SQL)、`thresholds_override`(专属阈值)、`additional_diagnostics`;用 **honor override 做案例**:荣耀跑 MagicOS,要关注 TurboX/GPUTurbo/LinkTurbo 优化引擎、Honor 系统服务、专属冷启动阈值 420/850/1400ms、MagicOS.* 等专属 Trace tag;理解运行时合同(`SkillRegistry.loadVendorOverrides` → `claudeRuntime.detectVendor` → `invoke_skill` 挂 `vendorOverrideHint`)+ Lint rule 5;知道 8 个支持的厂商与"如何为新厂商加 override"。
- **为什么需要它**:不同厂商(尤其国产 MagicOS/ColorOS/MIUI/OriginOS)有专属优化引擎、调度策略、Trace tag 和基线阈值。不针对厂商适配,结论会误判(比如把厂商加速引擎的耗时当成 app 问题)。这是你做"针对某厂商手机"分析的关键。
- **精读**:`backend/skills/vendors/honor/startup.override.yaml`(已读全文)、`backend/skills/_template/vendor_override_template.yaml`(已读全文)、其它 vendors/(mtk/qualcomm/samsung/...)、`renderingPipelineDetectionSkillGenerator.ts`、`docs/skills-audit-2026-05.md §5`。

### 第 10 课 · 知识库与 code-aware 修复建议:从结论到 file:line + diff ★(问题③)
- **目标**:回答"能否结合知识库给出专业的深入修复建议"——**能,这正是 codebase-aware 分析**;解释两套机制:(1) **RAG 知识库**(Plan 55,索引 androidperformance/AOSP/OEM SDK,`lookup_knowledge`/`lookup_aosp_source`/`lookup_oem_sdk` 工具,6 种 `RagSourceKind`);(2) **code-aware 分析**(四类源码库 App/AOSP/Kernel/OEM + `SymbolResolver`(R8 retrace/kallsyms/DWARF/breakpad 反查到 file:line)+ `propose_patch` 三态 `patchStatus`(verified 给可复制 diff / sketch 只给思路 / unverified 隐藏));理解强约束(prior-lookup 校验 + diff hunk vs chunk lineRange + `git apply --check`)与降级(无 build_id → `symbol_only_low_confidence`);理解隐私护栏(**LLM 永不回显源码原文**,只输出 `CodeRef`,服务端 `LLMEchoOutputFilter` 在 token 流出前拦截 + `PathSecurityGate`);知道 conclusionContract 的 `nextSteps` 如何承载建议。
- **为什么需要它**:这才是"专业、深入的修复建议"的真正实现路径——不只是泛化文字建议,而是定位到具体代码行并给出可落地的 diff。这也是你 build-similar 时最有差异化价值的能力。
- **精读**:`docs/features/codebase-aware-analysis/README.md`(已读全文)、`services/codebase/`(patchProposer/codeAwareFeature/codebaseRegistry/pathSecurityGate)、`services/rag/`(ingesters/lookupResponseFilter/toolResultProjectionFilter)、`services/symbol/symbolResolver.ts`、`strategies/code-aware.template.md`。

---

# Part D · 进化与落地

### 第 11 课 · 自我改进闭环 self-improve:四层架构 ★(上轮你的诉求)
- **目标**:解释 Hermes 三子系统→SmartPerfetto 适配的设计哲学(拒绝改 `.skill.yaml`、只用 `.notes.json` 侧车);复述 L1-L4(L1 闭合断链 / L2 后台 review agent / L3 strategy 自动 patch / L4 占位);讲清 `failureModeHash` 让三种学习产物共享同一"失败身份"、token budget、trust boundary(**LLM 永不写文件/YAML**)、三阶段 rollout(shadow→注入→auto-patch,永不 auto-merge)、状态机与 canary 观察期。
- **为什么需要它**:SmartPerfetto 区别于"一次性 agent"的地方——它能从每次分析学习。最高级也最值得理解的设计。
- **精读**:`docs/architecture/self-improving-design.md`(已读全文)、`agentv3/selfImprove/`。

### 第 12 课 · 参考实现:抽出可复用的"agent 分析系统"最小骨架
- **目标**:把 1-11 课抽象成最小骨架图(`IOrchestrator` 合约 + 单一工具源 + 声明式 skill + 场景/厂商适配 + 统一信封 + 结论契约 + 证据闭环 + 质量闸门 + 多出口 + 知识库/code-aware + 可选 self-improve);明确**必须保留**(runtime-agnostic 合约 / 单一工具源 / 结论+证据闭环 / 质量闸门)vs **可按场景简化**(多 runtime 先单 runtime / 海量 skill 先少量 / self-improve 后期加 / code-aware 按需);给出针对你场景的最小可跑骨架设计(接口草图 + 文件划分 + 取舍清单)。
- **为什么需要它**:服务于终极目标——参考实现一个类似项目。前 11 课是"读懂",这一课是"转化成你自己的设计"。
- **配套产出**:`reference/minimal-agent-pipeline.html`、`reference/build-vs-skip-checklist.html`。

---

## 配套产出(随课程推进)
- `reference/architecture-overview.html` / `source-map.html`(第 1 课)
- `reference/data-shapes.html`(DataEnvelope/ConclusionContract/Claim/supportLevel,第 4-6 课)
- `reference/scene-vendor-extension.html`(场景新增 + 厂商 override 流程,第 8-9 课)
- `reference/code-aware-pipeline.html`(知识库→符号反查→diff 三态,第 10 课)
- `reference/self-improve-layers.html`(第 11 课)
- `reference/minimal-agent-pipeline.html` + `build-vs-skip-checklist.html`(第 12 课)
- `GLOSSARY.md`:逐课补充(IOrchestrator / runtime-agnostic / McpToolRegistry / scene / phase_hints / final_report_contract / vendor override / RagSourceKind / SymbolResolver / patchStatus / DataEnvelope / ConclusionContract / Claim / failureModeHash / canary / shadow mode …)
- `learning-records/`:每课测验后写一条

---

## 可精简方案(如果你觉得 12 课太长)

- **压成 10 课**:合并第 8+9 课为"场景与厂商适配";合并第 4+5 课(DataEnvelope 进结论契约的背景段)。
- **压成 7-8 课(聚焦"能扩展/能复刻")**:1 全景 / 2 agent 设计 / 3 skill 设计 / 4 输出管线一课过(信封+结论+证据+交付合并)/ 5 场景 / 6 厂商 / 7 知识库+code-aware / 8 self-improve+参考实现。
- **只走 Part A+C**(架构 + 适配扩展,跳过输出深挖):6 课,最快拿到"能扩展/能复刻"的能力。

<!--
review 要点:
1. 4 大部分 / 12 课的结构和顺序 OK 吗?尤其 Part C(场景/厂商/知识库)放在输出管线之后、self-improve 之前。
2. Part C 三课(8 场景 / 9 厂商 / 10 知识库)要不要合并?分开讲更透,但占 3 课。第 10 课内容很厚(RAG + code-aware),可能值得保持独立。
3. 12 课体量接受吗?上面给了 10 / 7-8 / 6 三种压缩路径。
4. 还有遗漏吗?Token 经济(artifactStore/sqlSummarizer)仍穿插讲没单列,要单列吗?
5. 你更想要"全面读懂"(12 课)还是"快速能复刻"(7-8 课)?
-->
