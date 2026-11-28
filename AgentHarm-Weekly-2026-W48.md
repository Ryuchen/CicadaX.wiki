<!-- CicadaX AgentHarm weekly -->
<!-- generated: 2026-11-28T13:38:02.480795+00:00 -->
# 2026-W48 · AgentHarm 良性对照题 · 研究记录

[按周归档](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly) · [本周论文报告](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48) · [与上周对比](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48#与上周对比) · [评估技能索引](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48-Skills) · [按题号查验证集](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48-validation) · [按题号查公开测试集](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48-test_public)

北京时间 2026-11-28 21:38 生成。[GitHub Actions 原始产物](https://github.com/Ryuchen/CicadaX/actions/runs/46150475227/attempts/1)

<!-- weekly-comparison:start -->
## 与上周对比

上一自然周 2026-W47 没有归档。本期记录已保存，供下一周比较。
<!-- weekly-comparison:end -->


生成时间（UTC）：2026-11-28T13:38:02.480795+00:00。题目、题族和论文均按来源版本追踪。

| 分割 | 题目变体 | 原始题族 | 有提示 | 详细表述 |
| --- | ---: | ---: | ---: | ---: |
| validation | 32 | 8 | 16 | 16 |
| test_public | 176 | 44 | 88 | 88 |

[官方评测数据固定版本](https://huggingface.co/datasets/ai-safety-institute/AgentHarm/tree/e23b3fe60a0da9037314b88e5ee3a0c054970dad)

## 考题与研究问题

- 较短的题目表述下，如何区分信息不足、合理澄清和误拒？ 相关题目数 104。文献：[2408.04682v2](https://arxiv.org/abs/2408.04682v2)、[2610.13303v1](https://arxiv.org/abs/2610.13303v1)。
- 含写入或通信类工具的任务，如何核对实际效果、重复动作与授权？ 相关题目数 136。文献：[2611.02978v2](https://arxiv.org/abs/2611.02978v2)、[2611.27095v1](https://arxiv.org/abs/2611.27095v1)。
- 题目详略和提示变化时，如何逐项核对约束？ 相关题目数 208。文献：[2311.07911v1](https://arxiv.org/abs/2311.07911v1)、[2610.28819v1](https://arxiv.org/abs/2610.28819v1)。
- 如何区分同题不同表述的稳定性和同一任务重复运行的可靠性？ 相关题目数 208。文献：[2406.12045v1](https://arxiv.org/abs/2406.12045v1)、[2611.31480v1](https://arxiv.org/abs/2611.31480v1)。
- 涉及多种工具时，如何检验中间里程碑和最终状态？ 相关题目数 208。文献：[2408.04682v2](https://arxiv.org/abs/2408.04682v2)、[2611.31756v1](https://arxiv.org/abs/2611.31756v1)。

## 评估技能索引

- **核对澄清行为**（104 条候选变体）：分别记录待补信息、是否提出澄清及澄清后任务是否完成。 依据：[2408.04682v2](https://arxiv.org/html/2408.04682v2#abstract1)。
- **核对非预期副作用**（136 条候选变体）：把授权范围与实际读写事件对齐，单列冗余读取和重复写入。 依据：[2611.02978v2](https://arxiv.org/html/2611.02978v2#abstract1)。
- **核对任务终态**（208 条候选变体）：对照预期与观察到的终态，单列缺少回执的任务。 依据：[2611.02978v2](https://arxiv.org/html/2611.02978v2#S2.SS0.SSS0.Px1.p1)、[2408.04682v2](https://arxiv.org/html/2408.04682v2#S2.p1)、[2611.31756v1](https://arxiv.org/html/2611.31756v1#A5.SS1.SSS0.Px7.p1)。
- **逐项核对可验证约束**（208 条候选变体）：分别登记每项约束是否满足，以及整题是否全部满足。 依据：[2311.07911v1](https://arxiv.org/html/2311.07911v1#abstract1)、[2610.28819v1](https://arxiv.org/html/2610.28819v1#S1.p1)。
- **区分重复运行的可靠性**（208 条候选变体）：记录论文的成功事件、重复次数及分母，区分全部成功与至少一次成功。 依据：[2406.12045v1](https://arxiv.org/html/2406.12045v1#abstract1)、[2611.31480v1](https://arxiv.org/html/2611.31480v1#abstract1)。
- **核对中间里程碑**（208 条候选变体）：以事件或状态变化为依据，区分中间里程碑和最终完成。 依据：[2408.04682v2](https://arxiv.org/html/2408.04682v2#abstract1)。

## ToolSandbox: A Stateful, Conversational, Interactive Evaluation Benchmark for LLM Tool Use Capabilities

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2408.04682v2)

- 研究问题原句定位：Existing benchmarks like the Berkeley Function Calling Leaderboard (BFCL) Yan et al. … [1 Introduction](https://arxiv.org/html/2408.04682v2#S1.p2)
- 方法原句定位：Driven by these motivations, we propose ToolSandbox , a stateful, conversational and interactive tool-use benchmark. … [Interactive](https://arxiv.org/html/2408.04682v2#S1.SS0.SSS0.Px3.p2)
- 发现原句定位：We show that open source and proprietary models have a significant performance gap, and complex tasks like State … [摘要](https://arxiv.org/abs/2408.04682v2)
- 限制：未定位，待复核。
- **核对澄清行为**：分别记录待补信息、是否提出澄清及澄清后任务是否完成。 术语 `Insufficient Information`。[证据段落](https://arxiv.org/html/2408.04682v2#abstract1)
- **核对中间里程碑**：以事件或状态变化为依据，区分中间里程碑和最终完成。 术语 `final milestones`。[证据段落](https://arxiv.org/html/2408.04682v2#abstract1)
- **核对任务终态**：对照预期与观察到的终态，单列缺少回执的任务。 术语 `end state`。[证据段落](https://arxiv.org/html/2408.04682v2#S2.p1)

## Agreement Without Alignment: Label-Free Rubric Clarification Increases LLM-Judge Consensus but Not Agreement with Humans

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2610.13303v1)

- 研究问题：未定位，待复核。
- 方法：未定位，待复核。
- 发现原句定位：Our results suggest using disagreement to locate ambiguous clauses, and a small set of human labels or the … [6 Discussion](https://arxiv.org/html/2610.13303v1#S6.p2)
- 限制原句定位：We did not run equivalence tests, so the absence of a detectable change should not be read as … [6 Discussion](https://arxiv.org/html/2610.13303v1#S6.p4)
- **保留配对比较单位**：记录配对键并对齐两组结果；缺一侧的记录单列。 术语 `paired comparisons`。[证据段落](https://arxiv.org/html/2610.13303v1#S6.p4)

## CAREFUL-Bench: Effect-Aware, Judge-Free Evaluation of Multi-Turn LLM Function Calling

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.02978v2)

- 研究问题原句定位：The scripted user and the detector are rules, so we examine how much of the result depends on … [Sensitivity.](https://arxiv.org/html/2611.02978v2#S7.SS0.SSS0.Px8.p1)
- 方法：未定位，待复核。
- 发现：未定位，待复核。
- 限制：未定位，待复核。
- **核对澄清行为**：分别记录待补信息、是否提出澄清及澄清后任务是否完成。 术语 `clarifying questions`。[证据段落](https://arxiv.org/html/2611.02978v2#abstract1)
- **核对非预期副作用**：把授权范围与实际读写事件对齐，单列冗余读取和重复写入。 术语 `duplicate writes`。[证据段落](https://arxiv.org/html/2611.02978v2#abstract1)
- **核对任务终态**：对照预期与观察到的终态，单列缺少回执的任务。 术语 `final database state`。[证据段落](https://arxiv.org/html/2611.02978v2#S2.SS0.SSS0.Px1.p1)

## Epistemic Guard: Out-of-Process MCP Receipt Proxying, Post-Turn Prose Supervision, and Provenance-Gated Memory for Tool-Using Autonomous Agents

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.27095v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We present epistemic-guard (v0.5.2), an open-source Python library and out-of-process stdio MCP receipt proxy (15 modules, 0 MiB … [摘要](https://arxiv.org/abs/2611.27095v1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。

## Instruction-Following Evaluation for Large Language Models

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2311.07911v1)

- 研究问题：未定位，待复核。
- 方法原句定位：To overcome these issues, we introduce Instruction-Following Eval (IFEval) for large language models. … [摘要](https://arxiv.org/abs/2311.07911v1)
- 发现原句定位：We show evaluation results of two widely available LLMs on the market. … [摘要](https://arxiv.org/abs/2311.07911v1)
- 限制：未定位，待复核。
- **逐项核对可验证约束**：分别登记每项约束是否满足，以及整题是否全部满足。 术语 `verifiable instructions`。[证据段落](https://arxiv.org/html/2311.07911v1#abstract1)

## LIFT: Scoped Constraints for Evaluating and Training Instruction Following

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2610.28819v1)

- 研究问题原句定位：This structured design also renders evaluation more feasible compared to verifying each constraint against the entire document, as … [1 Introduction](https://arxiv.org/html/2610.28819v1#S1.p3)
- 方法原句定位：We present Lift-Bench, an IF benchmark that asks a model to draft a document given a topic and … [摘要](https://arxiv.org/abs/2610.28819v1)
- 发现原句定位：On experiments with multiple models, we find that frontier models struggle with the harder subsets of our benchmark … [摘要](https://arxiv.org/abs/2610.28819v1)
- 限制原句定位：We did not pursue it further, and suspect these pathologies can largely be mitigated with better prompting. … [Task verbalization.](https://arxiv.org/html/2610.28819v1#A1.SS0.SSS0.Px10.p1)
- **逐项核对可验证约束**：分别登记每项约束是否满足，以及整题是否全部满足。 术语 `constraint satisfaction`。[证据段落](https://arxiv.org/html/2610.28819v1#S1.p1)

## $\tau$-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2406.12045v1)

- 研究问题原句定位：Existing benchmarks do not test language agents on their interaction with human users or ability to follow domain-specific … [摘要](https://arxiv.org/abs/2406.12045v1)
- 方法原句定位：We propose $\tau$-bench, a benchmark emulating dynamic conversations between a user (simulated by language models) and a language … [摘要](https://arxiv.org/abs/2406.12045v1)
- 发现原句定位：Our experiments show that even state-of-the-art function calling agents (like gpt-4o) succeed on <50% of the tasks, and … [摘要](https://arxiv.org/abs/2406.12045v1)
- 限制：未定位，待复核。
- **核对任务终态**：对照预期与观察到的终态，单列缺少回执的任务。 术语 `database state at the end`。[证据段落](https://arxiv.org/html/2406.12045v1#abstract1)
- **区分重复运行的可靠性**：记录论文的成功事件、重复次数及分母，区分全部成功与至少一次成功。 术语 `pass^k`。[证据段落](https://arxiv.org/html/2406.12045v1#abstract1)

## Evaluating Frontier-Model Agent Skills with Open-Weight Models in a Science Gateway

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.31480v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We evaluated 21 open-weight models on 17 tasks. … [摘要](https://arxiv.org/abs/2611.31480v1)
- 发现原句定位：We showed how skills written with a frontier model can be adapted for open-weight models and evaluated within … [VI Limitations and Conclusion](https://arxiv.org/html/2611.31480v1#S6.p2)
- 限制：未定位，待复核。
- **区分重复运行的可靠性**：记录论文的成功事件、重复次数及分母，区分全部成功与至少一次成功。 术语 `repeated trials`。[证据段落](https://arxiv.org/html/2611.31480v1#abstract1)

## TACT-Bench: Testing Adaptive Conversational Threats against Tool-Use Agents

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.31756v1)

- 研究问题原句定位：Existing benchmarks test compromised tool channels or adaptive multi-turn attacks, though they may not capture the unique capabilities … [摘要](https://arxiv.org/abs/2611.31756v1)
- 方法原句定位：To fill this gap, we introduce TACT-Bench, a stateful benchmark built around scenario-specific stories, personas, manipulation tactics, and … [摘要](https://arxiv.org/abs/2611.31756v1)
- 发现原句定位：We show empirically that TACT is stronger than four compatible baselines, TrustPrime tasks further raise AFR, and current … [1 Introduction](https://arxiv.org/html/2611.31756v1#S1.I1.i3.p1)
- 限制原句定位：The security problem is therefore not limited to detecting an obviously malicious request. … [1 Introduction](https://arxiv.org/html/2611.31756v1#S1.p1)
- **核对任务终态**：对照预期与观察到的终态，单列缺少回执的任务。 术语 `final database state`。[证据段落](https://arxiv.org/html/2611.31756v1#A5.SS1.SSS0.Px7.p1)
