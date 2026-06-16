# Notes

- 学习者目标偏"理解 + 能改",不是"会用"。所以课程主线是"架构 → 请求生命周期 → skill/strategy 编写",
  动手反馈(写 YAML skill 跑验证)放在第 2-3 课。
- 关键设计洞察(ADR 级,值得反复强调):**prompt 与场景逻辑不硬编码在 TS 里**,而在
  `backend/strategies/*.strategy.md` / `*.template.md`——这让非 TS 开发者也能调、可单独做回归测试。
- Smart mode(scene-reconstruct)是个易混点:它发生在"深度分析之前",先把混合动作 trace 切成场景区间。
- 验证手段:`npm run verify:pr` / `npm run validate:skills` / `npm run test:scene-trace-regression`(6 条 canonical trace 回归)。

## 本工作区聚焦:最终输出结果管线(2026-06 收窄)

- 学习者目标从"全量内部实现"收窄到"**最终输出结果**如何被组织/校验/交付 + 参考实现一个类似项目"。
- 这条链路的"三个关键数据形状"要讲透:**DataEnvelope**(数据信封,一切结果的最小传输单元)、**ConclusionContract**(结论契约,最终结果形态)、**Claim + supportLevel**(可验证断言)。
- 关键设计洞察(贯穿多课,值得反复强调):
  - **结论里的每个断言(Claim)都要带证据引用**(`references: artifactId/rowIndex/rowSelector/sourceToolCallId`)——这是"evidence-backed analysis"区别于"AI 自由发挥"的根本。
  - **质量闸门**会把"provider 降级文本/计划摘要/过程旁白"识别为 `partial`,不当正常完成交付——避免"看起来有结论其实没有"。
  - **多个结果出口是分开的表面**(CLAUDE.md 明确):聊天投影 / 报告 / 快照 / CLI / 前端 chat——为可读性投影时不能丢掉报告/快照的 provenance。
  - **Token 经济**是结果管线能跑通的前提:artifactStore(~3000 tokens/skill)、sqlSummarizer(~85% 节省)——没有这层压缩,context 早就爆了,更谈不上产出可信结论。
- "参考实现"角度(第 7 课):必须保留 = 数据契约 + 证据闭环 + 质量闸门;可简化 = 多 runtime / 146 skill / 企业功能。
