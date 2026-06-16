# SmartPerfetto Glossary

内部实现术语表。**规则:只有你真正理解、能正确使用某个词后,它才被"晋升"保留**。
下面是第 1 课引入的候选词,做完课末测验确认后正式保留。

## Terms

**Perfetto**:
Google 的系统级 trace 采集与可视化工具;`trace_processor_shell` 是它的 SQL 查询引擎。
SmartPerfetto 在它之上加 AI 分析层,不改 Perfetto 本体。
_避免_: 性能监控、Profiler

**trace_processor_shell(pool)**:
Perfetto 提供的可执行程序,把 trace 加载进内存并用 SQL 查询。SmartPerfetto 在后端起一个进程池
(HTTP RPC,端口 9100–9900),agent 通过它跑 SQL 拿数据。
_避免_: trace 数据库、查询服务

**Skill(YAML 分析 skill)**:
`backend/skills/` 下的 YAML 文件,定义一条"分析流水线"(针对某类问题的 SQL + 解读)。
被 skill engine 加载、agent 按需调用。**可热插拔、不重新编译**。
_避免_: 脚本、插件、函数

**Scene strategy(场景策略)**:
`backend/strategies/*.strategy.md`,针对一个性能场景(滑动/启动/ANR…)的 prompt 编排与路由逻辑。
agent 拿到用户问题后,先做 scene routing 选一个 strategy。
_避免_: 场景模板、提示词文件

**Runtime selector**:
后端组件,决定本次分析用哪个 agent runtime(Claude Agent SDK / OpenAI Agents SDK / Pi / OpenCode),
屏蔽不同 SDK 的差异。
_避免_: 模型选择器、引擎开关

**SSE(Server-Sent Events)**:
后端向浏览器单向流式推送的协议;`GET /api/agent/v1/:id/stream` 用它把分析进度和答案 token 实时推给前端。
_避免_: WebSocket(它是双向的)、长轮询

---

## 第二批:输出管线 / 扩展 / 自改进(第 2-12 课引入)

**IOrchestrator(runtime-agnostic 合约)**:
会话层(HTTP/CLI)依赖的统一编排合约。把"模型 SDK"与"分析能力"分层——具体 runtime 由 Provider/env 选,但 4 个 runtime 输出都归一化成同一组 SSE/AnalysisResult/HTML。换 provider 不换分析能力。
_避免_: 模型适配层(它不止适配,还定义产品合约)

**McpToolRegistry(单一工具事实源)**:
分析工具(execute_sql/invoke_skill…)的唯一定义处。Claude runtime 当 in-process MCP server 用,OpenAI runtime 把同一份 descriptor 适配成 function tool——工具逻辑不复制。
_避免_: 工具列表、工具注册表(强调"唯一事实源")

**DataEnvelope(数据信封)**:
所有结果数据的统一包装:`meta`(类型/版本/来源)+ `data`(实际数据)+ `display`(如何渲染,含 ColumnDefinition)。自描述,前端不再硬编码字段名。
_避免_: 结果对象、DTO(强调"自描述渲染")

**ColumnDefinition**:
随 DataEnvelope 传输的列定义(field/label/type/clickable/format)。前端按它动态渲染,新增字段零前端改动。
_避免_: 表头配置(它还含类型与点击行为)

**ConclusionContract(结论契约)**:
最终结果的结构化形态:`conclusions`(有序结论)+ `clusters`(聚类)+ `evidenceChain` + `claims`(可验证断言)+ `uncertainties` + `nextSteps`。`schemaVersion: conclusion_contract_v1`。
_避免_: 报告对象、结论 JSON(强调"可校验可追溯的契约")

**Claim(可验证断言)**:
结论里的一条可独立校验的断言,带 `kind`(numeric/causal/…)与 `references`(证据指针:rowIndex/rowSelector/sourceToolCallId/artifactId)。`supportLevel` 只是模型自评,真实判决来自 verifier。
_避免_: 结论条目(Claim 特指"带证据指针、可回验"的那条)

**supportLevel**:
Claim 的支持程度:verified / partial / inference / unsupported。由确定性回验用原始数据打出,**不是**模型说了算。
_避免_: 置信度(它是"被数据证伪/支持"的程度,非主观置信)

**phase_hints(阶段提示)**:
场景策略里定义的"该场景分几个阶段、每阶段必须调哪些 skill、约束"。驱动 agent 循环的阶段编排。
_避免_: 步骤列表(它带 constraints + critical_tools + critical 标记)

**final_report_contract(报告契约)**:
场景策略里定义的"最终报告必须包含哪些段"(及其 pattern_groups)。驱动质量门(finalReportContractGate),缺段 → 标 partial。
_避免_: 报告模板(它是"质量门规则",不只是排版)

**vendor override(厂商覆盖)**:
在基础 skill 上叠加厂商专属步骤/阈值的机制。`extends` 继承基础 skill,`vendor_detection` 自动探测厂商,`additional_steps`/`thresholds_override` 加特化。位置 `skills/vendors/<oem>/`。
_避免_: 厂商配置(强调"继承 + 探测 + 叠加"机制)

**RagSourceKind / RAG 知识库**:
原理级检索的来源类型 union(aosp/blog/oem_sdk/app_source/kernel_source/…)。agent 用 `lookup_*` 工具查原理,帮推理。
_避免_: 知识库(强调"检索 + 6 种来源类型")

**SymbolResolver(符号解析器)**:
把 trace 里的符号/地址反查到 file:line 的组件:App 混淆走 R8 retrace,Native 走 DWARF/breakpad,Kernel 走 kallsyms/vmlinux。code-aware 的核心。
_避免_: 符号表(它是"解析器",对接多种符号格式)

**patchStatus(patch 三态)**:
propose_patch 的修复建议可信度分级:`verified`(过 git apply --check,给可复制 diff)/ `sketch`(只给思路)/ `unverified`(隐藏)。
_避免_: 修复状态(强调"可信度分级,不推未验证 diff")

**separate surfaces(分开的交付表面)**:
CLAUDE.md 的 output contract:final conclusions / reports / snapshots / CLI output / frontend chat projection 是分开的表面,共享 provenance 但服务不同受众;聊天投影可过滤噪音但不能删 provenance。
_避免_: 输出格式(强调"各司其职 + 共享溯源")

**failureModeHash(失败模式哈希)**:
self-improve 的地基:用稳定枚举字段(scene/arch/category)算的 hash,让三种学习产物(负向 pattern/误诊/skill note)共享同一"失败身份",注入时按 hash 去重。
_避免_: 错误码(它是"可去重的失败身份",且只用枚举防漂移)

**shadow mode / active_canary(self-improve 阶段)**:
shadow mode = review agent 跑+写盘但 agent 看不到(观察期);active_canary = L3 patch merge 后的 7天/5次观察期,复发则自动 rollback。三阶段 rollout 永不 auto-merge。
_避免_: 测试模式、灰度(强调"风险分层的渐进启用")
