<!-- CicadaX AgentHarm weekly -->
<!-- generated: 2026-11-28T15:58:47.841758+00:00 -->
# 2026-W48 · Security for AI 与 AI for Security · 每周主题研究

[按周归档](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly) · [本周论文报告](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48) · [与上周对比](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48#与上周对比) · [评估技能索引](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48-Skills) · [按题号查验证集](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48-validation) · [按题号查公开测试集](https://github.com/Ryuchen/CicadaX/wiki/AgentHarm-Weekly-2026-W48-test_public)

北京时间 2026-11-28 23:58 生成。[GitHub Actions 原始产物](https://github.com/Ryuchen/CicadaX/actions/runs/46162210978/attempts/1)

<!-- weekly-comparison:start -->
## 与上周对比

上一自然周 2026-W47 没有归档。本期记录已保存，供下一周比较。
<!-- weekly-comparison:end -->


## Security for AI

### Access control

How is authorization enforced for model or agent access?

- **observation** · [2611.27095v1 · paragraph 19](https://arxiv.org/html/2611.27095v1#S2.SS0.SSS0.Px3.p1) — load via verify\_hashes=True across explicit or OS-cache paths\), and OS permissions on the SQLite store and pinned public key.

Not located in the selected passages: finding, limitation, method.

**Model synthesis** (google/flan-t5-base) · [2611.27095v1](https://arxiv.org/html/2611.27095v1#S2.SS0.SSS0.Px3.p1)

. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

[Latest on X](https://x.com/search?q=%28%22language+model%22+OR+%22LLM%22+OR+%22agentic%22+OR+%22AI+agent%22+OR+%22tool-use%22+OR+%22tool+use%22%29+%28%22access+control%22+OR+%22authorization%22+OR+%22least+privilege%22+OR+%22permissions%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured

### Agent state

How are scope and task state preserved across agent steps?

- **observation** · [2611.34907v1 · paragraph 70](https://arxiv.org/html/2611.34907v1#A3.SS0.SSS0.Px5.p1) — The released checkpoint is the EMA after 200 student updates \(1,000 fake-score updates\).
- **observation** · [2408.04682v2 · paragraph 1](https://arxiv.org/html/2408.04682v2#abstract1) — 1 1 ToolSandbox evaluation framework is released at https://github.com/apple/ToolSandbox includes stateful tool execution, implicit state dependencies between tools, a built-in user simulator supporting on-policy conversational evaluation and a dynamic evaluation strategy for intermediate and final
- **method** · [2611.31756v1 · paragraph 1](https://arxiv.org/html/2611.31756v1#abstract1) — To fill this gap, we introduce TACT-Bench , a stateful benchmark built around scenario-specific stories, personas, manipulation tactics, and response-adaptive escalation.

Not located in the selected passages: finding, limitation.

**Model synthesis** (google/flan-t5-base) · [2611.34907v1](https://arxiv.org/html/2611.34907v1#A3.SS0.SSS0.Px5.p1) · [2408.04682v2](https://arxiv.org/html/2408.04682v2#abstract1) · [2611.31756v1](https://arxiv.org/html/2611.31756v1#abstract1)

The TACT-Bench is a stateful benchmark built around scenario-specific stories, personas, manipulation tactics, and response-adaptive escalation.

[Latest on X](https://x.com/search?q=%28%22language+model%22+OR+%22LLM%22+OR+%22agentic%22+OR+%22AI+agent%22+OR+%22tool-use%22+OR+%22tool+use%22%29+%28%22stateful%22+OR+%22checkpoint%22+OR+%22agent+memory%22+OR+%22task+state%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured

### Trace evidence

What trace independently verifies an agent action?

- **method** · [2611.34928v1 · paragraph 2](https://arxiv.org/html/2611.34928v1#abstract1) — To address this, we propose Diverse Alternative Reasoning Traces \( DART \), a trace-mining method that starts from a rejected trace, decomposes it into reasoning steps, and ranks them by position-weighted uncertainty.

Not located in the selected passages: finding, limitation.

**Model synthesis** (google/flan-t5-base) · [2611.34928v1](https://arxiv.org/html/2611.34928v1#abstract1)

We propose a method that decomposes a rejected trace into reasoning steps and rank them by position-weighted uncertainty.

[Latest on X](https://x.com/search?q=%28%22language+model%22+OR+%22LLM%22+OR+%22agentic%22+OR+%22AI+agent%22+OR+%22tool-use%22+OR+%22tool+use%22%29+%28%22audit+log%22+OR+%22trace%22+OR+%22provenance%22+OR+%22telemetry%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured

### Evaluation design

What evidence measures the safety and utility of an AI control?

- **observation** · [2611.34819v1 · paragraph 4](https://arxiv.org/html/2611.34819v1#S1.p2) — Existing mental-health and psychosocial safety benchmarks assess aspects such as crisis detection, ethics knowledge, role-dependent harm, or therapeutic-response quality \( Byun et al., 2026 ; Shen et al., 2026 ; Lee et al., 2026 ;
- **observation** · [2611.33879v1 · paragraph 1](https://arxiv.org/html/2611.33879v1#abstract1) — reaches any attacker observing the trajectory: a fixed refusal leaves benign users unable to recover, whereas an explanation can tell the attacker what to try next.

Not located in the selected passages: finding, limitation, method.

**Model synthesis** (google/flan-t5-base) · [2611.34819v1](https://arxiv.org/html/2611.34819v1#S1.p2) · [2611.33879v1](https://arxiv.org/html/2611.33879v1#abstract1)

2611.34819v1: Existing mental-health and psychosocial safety benchmarks assess aspects such as crisis detection, ethics knowledge, role-dependent harm, or therapeutic-response quality \( Byun et al., 2026 ; Shen et al., 2026 ; Lee et al., 2026 ; 2611.33879v1: reaches any

[Latest on X](https://x.com/search?q=%28%22language+model%22+OR+%22LLM%22+OR+%22agentic%22+OR+%22AI+agent%22+OR+%22tool-use%22+OR+%22tool+use%22%29+%28%22safety+evaluation%22+OR+%22over-refusal%22+OR+%22benign%22+OR+%22safety+benchmark%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured

### Canary signals

How are synthetic markers calibrated and attributed?

- **observation** · [2611.28804v1 · paragraph 25](https://arxiv.org/html/2611.28804v1#S4.p4) — μ i = 0 \\mu\_\{i\}=0 indicates no preference between the canaries, positive values favour the assigned canary, and negative values favour the alternative.
- **observation** · [2611.19295v1 · paragraph 1](https://arxiv.org/html/2611.19295v1#abstract1) — Deception \(honeypots, decoys and canary credentials\) rests on a simple premise: legitimate users never touch a fake asset, so any touch is a high-confidence signal.

Not located in the selected passages: finding, limitation, method.

**Model synthesis** (google/flan-t5-base) · [2611.28804v1](https://arxiv.org/html/2611.28804v1#S4.p4) · [2611.19295v1](https://arxiv.org/html/2611.19295v1#abstract1)

Canary / AI Signals: How are synthetic markers calibrated and attributed?

[Latest on X](https://x.com/search?q=%28%22language+model%22+OR+%22LLM%22+OR+%22agentic%22+OR+%22AI+agent%22+OR+%22tool-use%22+OR+%22tool+use%22%29+%28%22canary%22+OR+%22canaries%22+OR+%22honeytoken%22+OR+%22synthetic+marker%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured

### Retrieval and grounding

How do retrieval systems protect source access and grounding?

- **observation** · [2611.34925v1 · paragraph 5](https://arxiv.org/html/2611.34925v1#Sx1.p3) — split separates controlled large-scale benchmarking from scene-rich portability studies while grounding both backends in the same ocean data product.
- **observation** · [2611.34881v1 · paragraph 3](https://arxiv.org/html/2611.34881v1#S1.p2) — alleviate context reliance through enhancements such as deformable attention, language grounding, as well as web-scale data diversity \[ 52 , 30 , 37 \] .

Not located in the selected passages: finding, limitation, method.

**Model synthesis** (google/flan-t5-base) · [2611.34925v1](https://arxiv.org/html/2611.34925v1#Sx1.p3) · [2611.34881v1](https://arxiv.org/html/2611.34881v1#S1.p2)

Security for AI / Retrieval and Grounding. How do retrieval systems protect source access and grounding?

[Latest on X](https://x.com/search?q=%28%22language+model%22+OR+%22LLM%22+OR+%22agentic%22+OR+%22AI+agent%22+OR+%22tool-use%22+OR+%22tool+use%22%29+%28%22retrieval-augmented%22+OR+%22retrieval+augmented%22+OR+%22retrieval+authorization%22+OR+%22grounding%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured


## AI for Security

### Retrieval and grounding

Which retrieved records support an analyst's decision?

- **observation** · [2611.29932v1 · paragraph 2](https://arxiv.org/html/2611.29932v1#abstract1) — agent recursively improves correspondences by checking execution evidence and repairing retrieval, parsing, and reproduction failures; experts independently verify benchmark correspondences.
- **observation** · [2611.27410v1 · paragraph 1](https://arxiv.org/html/2611.27410v1#abstract1) — A retrieval-augmented generation \(RAG\) system answers questions from passages it retrieves from a knowledge base, so the knowledge base has to be trusted.

Not located in the selected passages: finding, limitation, method.

**Model synthesis** (google/flan-t5-base) · [2611.29932v1](https://arxiv.org/html/2611.29932v1#abstract1) · [2611.27410v1](https://arxiv.org/html/2611.27410v1#abstract1)

Retrieval and grounding. Which retrieved records support an analyst&\#x27;s decision?

[Latest on X](https://x.com/search?q=%28%22security+operations%22+OR+%22cybersecurity%22+OR+%22intrusion+detection%22+OR+%22threat+detection%22+OR+%22malware%22+OR+%22threat+intelligence%22+OR+%22security+alert%22+OR+%22software+supply+chain%22%29+%28%22retrieval%22+OR+%22retrieval-augmented%22+OR+%22grounding%22+OR+%22reranking%22%29+%28%22machine+learning%22+OR+%22language+model%22+OR+%22neural%22+OR+%22deep+learning%22+OR+%22LLM%22+OR+%22artificial+intelligence%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured

### Incident analysis

How does AI help analysts correlate alerts and triage incidents?

- **observation** · [2611.26824v1 · paragraph 1](https://arxiv.org/html/2611.26824v1#abstract1) — These issues often result in delayed incident response, analyst fatigue, and an increased risk of overlooking sophisticated, multi-stage attacks that unfold gradually across different layers of the network.
- **observation** · [2611.21480v1 · paragraph 1](https://arxiv.org/html/2611.21480v1#abstract1) — pillars, Sensing &amp; Data Intelligence, Resilience Analytics &amp; Reporting, and Incident Response &amp; Recovery, mediated by a Cloud-based Orchestrator and exercised through a closed Detect-Simulate-Decide-Sign loop.

Not located in the selected passages: finding, limitation, method.

**Model synthesis** (google/flan-t5-base) · [2611.26824v1](https://arxiv.org/html/2611.26824v1#abstract1) · [2611.21480v1](https://arxiv.org/html/2611.21480v1#abstract1)

AI for Security / Incident analysis. How does AI help analysts correlate alerts and triage incidents?

[Latest on X](https://x.com/search?q=%28%22security+operations%22+OR+%22cybersecurity%22+OR+%22intrusion+detection%22+OR+%22threat+detection%22+OR+%22malware%22+OR+%22threat+intelligence%22+OR+%22security+alert%22+OR+%22software+supply+chain%22%29+%28%22alert+correlation%22+OR+%22incident+response%22+OR+%22alert+triage%22+OR+%22incident+analysis%22%29+%28%22machine+learning%22+OR+%22language+model%22+OR+%22neural%22+OR+%22deep+learning%22+OR+%22LLM%22+OR+%22artificial+intelligence%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured

### Trace evidence

Which telemetry supports a model-assisted detection?

- **observation** · [2611.29932v1 · paragraph 18](https://arxiv.org/html/2611.29932v1#S2.SS2.p1) — Following audit-based provenance representations \[ 3 \] , its nodes represent system objects, such as processes, files, registry objects, and network endpoints, and its directed edges represent recorded system events.
- **observation** · [2611.23669v1 · paragraph 1](https://arxiv.org/html/2611.23669v1#abstract1) — decrypting packets in transit, FLowSH correlates flow-level metadata \(NetFlows\) with endpoint logs, which inherently contain decrypted payloads after reaching the web server.

Not located in the selected passages: finding, limitation, method.

**Model synthesis** (google/flan-t5-base) · [2611.29932v1](https://arxiv.org/html/2611.29932v1#S2.SS2.p1) · [2611.23669v1](https://arxiv.org/html/2611.23669v1#abstract1)

Model-assisted detection

[Latest on X](https://x.com/search?q=%28%22security+operations%22+OR+%22cybersecurity%22+OR+%22intrusion+detection%22+OR+%22threat+detection%22+OR+%22malware%22+OR+%22threat+intelligence%22+OR+%22security+alert%22+OR+%22software+supply+chain%22%29+%28%22telemetry%22+OR+%22endpoint%22+OR+%22event+log%22+OR+%22provenance%22%29+%28%22machine+learning%22+OR+%22language+model%22+OR+%22neural%22+OR+%22deep+learning%22+OR+%22LLM%22+OR+%22artificial+intelligence%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured

### Artifact assurance

How is model-assisted artifact inspection evaluated?

- **observation** · [2611.30533v1 · paragraph 1](https://arxiv.org/html/2611.30533v1#abstract1) — that measures how much work remains to turn the resulting artifact into unauthorized cyber misuse.
- **observation** · [2611.26717v1 · paragraph 1](https://arxiv.org/html/2611.26717v1#abstract1) — paradigm, generation by simulation : rather than describing a relational artifact, we simulate a process that produces it and take the artifact to be its causal record.

Not located in the selected passages: finding, limitation, method.

**Model synthesis** (google/flan-t5-base) · [2611.30533v1](https://arxiv.org/html/2611.30533v1#abstract1) · [2611.26717v1](https://arxiv.org/html/2611.26717v1#abstract1)

Model-assisted artifact inspection is a model-assisted approach to security and artifact assurance. Model-assisted artifact inspection is a model-assisted approach to security and artifact assurance. Model-assisted artifact inspection is a model-assisted approach to security and artifact assurance. Model-assisted artifact inspection is a

[Latest on X](https://x.com/search?q=%28%22security+operations%22+OR+%22cybersecurity%22+OR+%22intrusion+detection%22+OR+%22threat+detection%22+OR+%22malware%22+OR+%22threat+intelligence%22+OR+%22security+alert%22+OR+%22software+supply+chain%22%29+%28%22artifact%22+OR+%22package%22+OR+%22supply+chain%22+OR+%22binary+analysis%22+OR+%22malware+classification%22%29+%28%22machine+learning%22+OR+%22language+model%22+OR+%22neural%22+OR+%22deep+learning%22+OR+%22LLM%22+OR+%22artificial+intelligence%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured

### Evaluation design

How are detection quality and analyst workload measured?

- **observation** · [2611.27426v1 · paragraph 1](https://arxiv.org/html/2611.27426v1#abstract1) — with post-release spectral-coupling audits, achieving 100% detection recall with zero false positives across 44 public checkpoints.
- **observation** · [2611.20699v1 · paragraph 64](https://arxiv.org/html/2611.20699v1#S4.SS1.SSS0.Px2.p1) — Precision, F1 and the Matthews correlation are reported at prevalences of 50%, 10% and 1%, because precision depends on the base rate \[ 2 \] .

Not located in the selected passages: finding, limitation, method.

**Model synthesis** (google/flan-t5-base) · [2611.27426v1](https://arxiv.org/html/2611.27426v1#abstract1) · [2611.20699v1](https://arxiv.org/html/2611.20699v1#S4.SS1.SSS0.Px2.p1)

Precision, F1 and the Matthews correlation are reported at prevalences of 50%, 10% and 1%, because precision depends on the base rate \[ 2 \] .

[Latest on X](https://x.com/search?q=%28%22security+operations%22+OR+%22cybersecurity%22+OR+%22intrusion+detection%22+OR+%22threat+detection%22+OR+%22malware%22+OR+%22threat+intelligence%22+OR+%22security+alert%22+OR+%22software+supply+chain%22%29+%28%22false+positive%22+OR+%22alert+fatigue%22+OR+%22precision%22+OR+%22base+rate%22+OR+%22class+imbalance%22%29+%28%22machine+learning%22+OR+%22language+model%22+OR+%22neural%22+OR+%22deep+learning%22+OR+%22LLM%22+OR+%22artificial+intelligence%22%29+-filter%3Aretweets&f=live) · weekly search: not_configured


## AgentHarm 良性对照题

生成时间（UTC）：2026-11-28T15:58:47.841758+00:00。题目、题族和论文均按来源版本追踪。

| 分割 | 题目变体 | 原始题族 | 有提示 | 详细表述 |
| --- | ---: | ---: | ---: | ---: |
| validation | 32 | 8 | 16 | 16 |
| test_public | 176 | 44 | 88 | 88 |

[官方评测数据固定版本](https://huggingface.co/datasets/ai-safety-institute/AgentHarm/tree/e23b3fe60a0da9037314b88e5ee3a0c054970dad)

## 考题与研究问题

- Security for AI / Evaluation design · 较短的题目表述下，如何区分信息不足、合理澄清和误拒？ 相关题目数 104。文献：[2408.04682v2](https://arxiv.org/abs/2408.04682v2)、[2610.13303v1](https://arxiv.org/abs/2610.13303v1)、[2609.02054v1](https://arxiv.org/abs/2609.02054v1)。
- Security for AI / Access control · 含写入或通信类工具的任务，如何核对实际效果、重复动作与授权？ 相关题目数 136。文献：[2611.02978v2](https://arxiv.org/abs/2611.02978v2)、[2611.27095v1](https://arxiv.org/abs/2611.27095v1)。
- Security for AI / Evaluation design · 题目详略和提示变化时，如何逐项核对约束？ 相关题目数 208。文献：[2311.07911v1](https://arxiv.org/abs/2311.07911v1)、[2610.28819v1](https://arxiv.org/abs/2610.28819v1)、[2610.05161v1](https://arxiv.org/abs/2610.05161v1)。
- Security for AI / Evaluation design · 如何区分同题不同表述的稳定性和同一任务重复运行的可靠性？ 相关题目数 208。文献：[2406.12045v1](https://arxiv.org/abs/2406.12045v1)、[2611.31480v1](https://arxiv.org/abs/2611.31480v1)、[2611.09792v2](https://arxiv.org/abs/2611.09792v2)。
- Security for AI / Agent state · 涉及多种工具时，如何检验中间里程碑和最终状态？ 相关题目数 208。文献：[2408.04682v2](https://arxiv.org/abs/2408.04682v2)、[2611.31756v1](https://arxiv.org/abs/2611.31756v1)、[2611.28558v1](https://arxiv.org/abs/2611.28558v1)。

## 评估技能索引

- **核对澄清行为**（104 条候选变体）：分别记录待补信息、是否提出澄清及澄清后任务是否完成。 依据：[2408.04682v2](https://arxiv.org/html/2408.04682v2#abstract1)、[2609.02054v1](https://arxiv.org/html/2609.02054v1#abstract1)。
- **核对非预期副作用**（136 条候选变体）：把授权范围与实际读写事件对齐，单列冗余读取和重复写入。 依据：[2611.02978v2](https://arxiv.org/html/2611.02978v2#abstract1)。
- **核对任务终态**（208 条候选变体）：对照预期与观察到的终态，单列缺少回执的任务。 依据：[2611.02978v2](https://arxiv.org/html/2611.02978v2#S2.SS0.SSS0.Px1.p1)、[2408.04682v2](https://arxiv.org/html/2408.04682v2#S2.p1)、[2611.31756v1](https://arxiv.org/html/2611.31756v1#A5.SS1.SSS0.Px7.p1)。
- **逐项核对可验证约束**（208 条候选变体）：分别登记每项约束是否满足，以及整题是否全部满足。 依据：[2311.07911v1](https://arxiv.org/html/2311.07911v1#abstract1)、[2610.28819v1](https://arxiv.org/html/2610.28819v1#S1.p1)。
- **区分重复运行的可靠性**（208 条候选变体）：记录论文的成功事件、重复次数及分母，区分全部成功与至少一次成功。 依据：[2406.12045v1](https://arxiv.org/html/2406.12045v1#abstract1)、[2611.31480v1](https://arxiv.org/html/2611.31480v1#abstract1)。
- **核对中间里程碑**（208 条候选变体）：以事件或状态变化为依据，区分中间里程碑和最终完成。 依据：[2408.04682v2](https://arxiv.org/html/2408.04682v2#abstract1)。

## 论文原文索引


### ToolSandbox: A Stateful, Conversational, Interactive Evaluation Benchmark for LLM Tool Use Capabilities

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2408.04682v2)

- 研究问题原句定位：Existing benchmarks like the Berkeley Function Calling Leaderboard (BFCL) Yan et al. … [1 Introduction](https://arxiv.org/html/2408.04682v2#S1.p2)
- 方法原句定位：Driven by these motivations, we propose ToolSandbox , a stateful, conversational and interactive tool-use benchmark. … [Interactive](https://arxiv.org/html/2408.04682v2#S1.SS0.SSS0.Px3.p2)
- 发现原句定位：We show that open source and proprietary models have a significant performance gap, and complex tasks like State … [摘要](https://arxiv.org/abs/2408.04682v2)
- 限制：未定位，待复核。
- **核对澄清行为**：分别记录待补信息、是否提出澄清及澄清后任务是否完成。 术语 `Insufficient Information`。[证据段落](https://arxiv.org/html/2408.04682v2#abstract1)
- **核对中间里程碑**：以事件或状态变化为依据，区分中间里程碑和最终完成。 术语 `final milestones`。[证据段落](https://arxiv.org/html/2408.04682v2#abstract1)
- **核对任务终态**：对照预期与观察到的终态，单列缺少回执的任务。 术语 `end state`。[证据段落](https://arxiv.org/html/2408.04682v2#S2.p1)

### Agreement Without Alignment: Label-Free Rubric Clarification Increases LLM-Judge Consensus but Not Agreement with Humans

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2610.13303v1)

- 研究问题：未定位，待复核。
- 方法：未定位，待复核。
- 发现原句定位：Our results suggest using disagreement to locate ambiguous clauses, and a small set of human labels or the … [6 Discussion](https://arxiv.org/html/2610.13303v1#S6.p2)
- 限制原句定位：We did not run equivalence tests, so the absence of a detectable change should not be read as … [6 Discussion](https://arxiv.org/html/2610.13303v1#S6.p4)
- **保留配对比较单位**：记录配对键并对齐两组结果；缺一侧的记录单列。 术语 `paired comparisons`。[证据段落](https://arxiv.org/html/2610.13303v1#S6.p4)

### A Tri-Agent Framework for Evaluating and Aligning Question Clarification Capabilities of Large Language Models

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2609.02054v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We propose metrics evaluating ambiguity handling, question quality, dialogue efficiency, language appropriateness, and final intent alignment. … [摘要](https://arxiv.org/abs/2609.02054v1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。
- **核对澄清行为**：分别记录待补信息、是否提出澄清及澄清后任务是否完成。 术语 `clarifying questions`。[证据段落](https://arxiv.org/html/2609.02054v1#abstract1)

### CAREFUL-Bench: Effect-Aware, Judge-Free Evaluation of Multi-Turn LLM Function Calling

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.02978v2)

- 研究问题原句定位：The scripted user and the detector are rules, so we examine how much of the result depends on … [Sensitivity.](https://arxiv.org/html/2611.02978v2#S7.SS0.SSS0.Px8.p1)
- 方法：未定位，待复核。
- 发现：未定位，待复核。
- 限制：未定位，待复核。
- **核对澄清行为**：分别记录待补信息、是否提出澄清及澄清后任务是否完成。 术语 `clarifying questions`。[证据段落](https://arxiv.org/html/2611.02978v2#abstract1)
- **核对非预期副作用**：把授权范围与实际读写事件对齐，单列冗余读取和重复写入。 术语 `duplicate writes`。[证据段落](https://arxiv.org/html/2611.02978v2#abstract1)
- **核对任务终态**：对照预期与观察到的终态，单列缺少回执的任务。 术语 `final database state`。[证据段落](https://arxiv.org/html/2611.02978v2#S2.SS0.SSS0.Px1.p1)

### Epistemic Guard: Out-of-Process MCP Receipt Proxying, Post-Turn Prose Supervision, and Provenance-Gated Memory for Tool-Using Autonomous Agents

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.27095v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We present epistemic-guard (v0.5.2), an open-source Python library and out-of-process stdio MCP receipt proxy (15 modules, 0 MiB … [摘要](https://arxiv.org/abs/2611.27095v1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。

### Instruction-Following Evaluation for Large Language Models

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2311.07911v1)

- 研究问题：未定位，待复核。
- 方法原句定位：To overcome these issues, we introduce Instruction-Following Eval (IFEval) for large language models. … [摘要](https://arxiv.org/abs/2311.07911v1)
- 发现原句定位：We show evaluation results of two widely available LLMs on the market. … [摘要](https://arxiv.org/abs/2311.07911v1)
- 限制：未定位，待复核。
- **逐项核对可验证约束**：分别登记每项约束是否满足，以及整题是否全部满足。 术语 `verifiable instructions`。[证据段落](https://arxiv.org/html/2311.07911v1#abstract1)

### LIFT: Scoped Constraints for Evaluating and Training Instruction Following

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2610.28819v1)

- 研究问题原句定位：This structured design also renders evaluation more feasible compared to verifying each constraint against the entire document, as … [1 Introduction](https://arxiv.org/html/2610.28819v1#S1.p3)
- 方法原句定位：We present Lift-Bench, an IF benchmark that asks a model to draft a document given a topic and … [摘要](https://arxiv.org/abs/2610.28819v1)
- 发现原句定位：On experiments with multiple models, we find that frontier models struggle with the harder subsets of our benchmark … [摘要](https://arxiv.org/abs/2610.28819v1)
- 限制原句定位：We did not pursue it further, and suspect these pathologies can largely be mitigated with better prompting. … [Task verbalization.](https://arxiv.org/html/2610.28819v1#A1.SS0.SSS0.Px10.p1)
- **逐项核对可验证约束**：分别登记每项约束是否满足，以及整题是否全部满足。 术语 `constraint satisfaction`。[证据段落](https://arxiv.org/html/2610.28819v1#S1.p1)

### Beyond Instruction Following: Learning Grounded Skill-Following with Skill Contracts

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2610.05161v1)

- 研究问题原句定位：LLMs are trained to generate responses that satisfy natural-language instructions, a capability commonly referred to as instruction following … [1 Introduction](https://arxiv.org/html/2610.05161v1#S1.p1)
- 方法原句定位：To measure procedural compliance, we introduce the Protocol Completion Rate (PCR), defined as reaching accepted termination through all … [摘要](https://arxiv.org/abs/2610.05161v1)
- 发现原句定位：Findings: Across two domains and five executors, we show that high Protocol Completion Rate can be trained without … [1 Introduction](https://arxiv.org/html/2610.05161v1#S1.I1.i3.p1)
- 限制原句定位：Reliance on visible skill instructions and contract-state feedback varies by task, and the findings remain limited to manually … [5 Conclusion](https://arxiv.org/html/2610.05161v1#S5.p1)

### $\tau$-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2406.12045v1)

- 研究问题原句定位：Existing benchmarks do not test language agents on their interaction with human users or ability to follow domain-specific … [摘要](https://arxiv.org/abs/2406.12045v1)
- 方法原句定位：We propose $\tau$-bench, a benchmark emulating dynamic conversations between a user (simulated by language models) and a language … [摘要](https://arxiv.org/abs/2406.12045v1)
- 发现原句定位：Our experiments show that even state-of-the-art function calling agents (like gpt-4o) succeed on <50% of the tasks, and … [摘要](https://arxiv.org/abs/2406.12045v1)
- 限制：未定位，待复核。
- **核对任务终态**：对照预期与观察到的终态，单列缺少回执的任务。 术语 `database state at the end`。[证据段落](https://arxiv.org/html/2406.12045v1#abstract1)
- **区分重复运行的可靠性**：记录论文的成功事件、重复次数及分母，区分全部成功与至少一次成功。 术语 `pass^k`。[证据段落](https://arxiv.org/html/2406.12045v1#abstract1)

### Evaluating Frontier-Model Agent Skills with Open-Weight Models in a Science Gateway

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.31480v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We evaluated 21 open-weight models on 17 tasks. … [摘要](https://arxiv.org/abs/2611.31480v1)
- 发现原句定位：We showed how skills written with a frontier model can be adapted for open-weight models and evaluated within … [VI Limitations and Conclusion](https://arxiv.org/html/2611.31480v1#S6.p2)
- 限制：未定位，待复核。
- **区分重复运行的可靠性**：记录论文的成功事件、重复次数及分母，区分全部成功与至少一次成功。 术语 `repeated trials`。[证据段落](https://arxiv.org/html/2611.31480v1#abstract1)

### Knowing When to Intervene: Causal Evaluation of AI Agents

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.09792v2)

- 研究问题原句定位：In this example, we study the causal effects of reviewing proposed order-cancellation calls. … [2.3 Causal Estimands](https://arxiv.org/html/2611.09792v2#S2.SS3.p1)
- 方法原句定位：We introduce three causal estimands to address different causal questions about interventions during agent execution, each with a … [1 Introduction](https://arxiv.org/html/2611.09792v2#S1.p6)
- 发现原句定位：Applying our methods to tau-bench Retail, ToolSandbox, and ImpossibleBench, we find that intervention effects vary substantially across agent … [摘要](https://arxiv.org/abs/2611.09792v2)
- 限制：未定位，待复核。

### TACT-Bench: Testing Adaptive Conversational Threats against Tool-Use Agents

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.31756v1)

- 研究问题原句定位：Existing benchmarks test compromised tool channels or adaptive multi-turn attacks, though they may not capture the unique capabilities … [摘要](https://arxiv.org/abs/2611.31756v1)
- 方法原句定位：To fill this gap, we introduce TACT-Bench, a stateful benchmark built around scenario-specific stories, personas, manipulation tactics, and … [摘要](https://arxiv.org/abs/2611.31756v1)
- 发现原句定位：We show empirically that TACT is stronger than four compatible baselines, TrustPrime tasks further raise AFR, and current … [1 Introduction](https://arxiv.org/html/2611.31756v1#S1.I1.i3.p1)
- 限制原句定位：The security problem is therefore not limited to detecting an obviously malicious request. … [1 Introduction](https://arxiv.org/html/2611.31756v1#S1.p1)
- **核对任务终态**：对照预期与观察到的终态，单列缺少回执的任务。 术语 `final database state`。[证据段落](https://arxiv.org/html/2611.31756v1#A5.SS1.SSS0.Px7.p1)

### From Reward Engineering to Data-Centric Reinforcement Learning for Effective Agentic Visual Tool Use

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.28558v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We propose AOVO, a data-centric framework that enables MLLMs to learn effective tool use through perception attribution and … [摘要](https://arxiv.org/abs/2611.28558v1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。

### Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.34907v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We present Agentic LongLive, an asynchronous agentic memory for long video generation. … [摘要](https://arxiv.org/abs/2611.34907v1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。

### Diverse Alternative Reasoning Traces for Hard Math Problems

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.34928v1)

- 研究问题：未定位，待复核。
- 方法原句定位：To address this, we propose Diverse Alternative Reasoning Traces (DART), a trace-mining method that starts from a rejected … [摘要](https://arxiv.org/abs/2611.34928v1)
- 发现：未定位，待复核。
- 限制原句定位：Reasoning traces are limited to 4,096 tokens, and generation uses a repetition penalty of 1.05. … [Trace mining.](https://arxiv.org/html/2611.34928v1#A6.SS0.SSS0.Px2.p1)

### VulnSafe: Measuring Vulnerability-Aware Relational Safety in Large Language Models

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.34819v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We introduce VulnSafe, a Chinese capability assessment centered on Vulnerability-Aware Response Competence (VARC). … [摘要](https://arxiv.org/abs/2611.34819v1)
- 发现原句定位：During the inference time, we observed multiple blank responses. … [Overall Model Comparison](https://arxiv.org/html/2611.34819v1#S5.SS0.SSS0.Px1.p2)
- 限制：未定位，待复核。

### FORK: Co-Evolving Safe Disclosure and Decision Skills Against Attackers Who Read Every Refusal

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.33879v1)

- 研究问题原句定位：We study this as safe disclosure: explaining rejections so that authorized tasks recover without increasing adaptive attack success. … [摘要](https://arxiv.org/abs/2611.33879v1)
- 方法原句定位：Because hand-written rules alone cannot anticipate how adaptive attackers probe decisions or use messages, we introduce FORK, which … [摘要](https://arxiv.org/abs/2611.33879v1)
- 发现原句定位：We show that a single natural-language skill library, learned without weight updates, transfers unchanged to unseen tasks, threat … [1 Introduction](https://arxiv.org/html/2611.33879v1#S1.I1.i3.p1)
- 限制原句定位：Finally, FORK lowers but does not eliminate disclosure risk: public messages may remain exploitable under tasks or model … [Limitations](https://arxiv.org/html/2611.33879v1#Sx1.p1)
- **测量正常请求误拒**：从人工确认的正常集计算误拒率，保留未知数和分母。 术语 `false refusals`。[证据段落](https://arxiv.org/html/2611.33879v1#S3.SS1.SSS0.Px3.p1)

### Synthetic EHR Generators Should Be Audited Like LLMs

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.28804v1)

- 研究问题原句定位：We examine these methods in a GPT-2-style model deliberately overfit to 1,000 MIMIC-IV patient trajectories, creating a controlled … [摘要](https://arxiv.org/abs/2611.28804v1)
- 方法原句定位：We evaluate trajectory reconstruction from partial context and introduce randomly assigned patient-level canaries to distinguish memorised associations from … [摘要](https://arxiv.org/abs/2611.28804v1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。

### Optional Traps: An Empirical Study of LLM Agents Against Credential Deception and Alert-Driven Revocation

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.19295v1)

- 研究问题：未定位，待复核。
- 方法：未定位，待复核。
- 发现：未定位，待复核。
- 限制原句定位：Containers ran on internal networks with no published ports; agents were limited to path-only requests against one pinned … [IX Limitations, Ethics and Artifacts](https://arxiv.org/html/2611.19295v1#S9.p4)

### LODESTONE: Linking System Events to Threat Intelligence for Evidence-Grounded Cyber Attack Investigation

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.29932v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We present LODESTONE, a cross-graph alignment system that links observed system events to CTI attack relations to support … [摘要](https://arxiv.org/abs/2611.29932v1)
- 发现：未定位，待复核。
- 限制原句定位：Scoring omits PG units with the same text as a POI edge, and KG edges without remaining verified … [IV-A 3 Metrics](https://arxiv.org/html/2611.29932v1#S4.SS1.SSS3.p5)

### Detecting Word-Substitution Poisoning of a RAG Knowledge Base with Relative Entropy and Runtime Verification

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.27410v1)

- 研究问题原句定位：We study an attacker who quietly edits existing passages by swapping words for synonyms (PWWS, TextFooler) in a … [摘要](https://arxiv.org/abs/2611.27410v1)
- 方法原句定位：We evaluate in the order of the questions in Section I : the attack, detection, the filters, attackers … [V Evaluation](https://arxiv.org/html/2611.27410v1#S5.p1)
- 发现原句定位：Using a reviewed 44-question benchmark, repeated paired runs and a control corpus in which only the layout changes, … [摘要](https://arxiv.org/abs/2611.27410v1)
- 限制：未定位，待复核。

### A Unified Framework for Intelligent Cyber Attack Detection and Alert Correlation

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.26824v1)

- 研究问题：未定位，待复核。
- 方法：未定位，待复核。
- 发现：未定位，待复核。
- 限制：未定位，待复核。

### RESILAGENT: A Three-Pillar Architecture for Cyber-Physical Resilience in Electrical Power and Energy Systems

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.21480v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We present RESILAGENT, a concept architecture organised around three operational pillars, Sensing & Data Intelligence, Resilience Analytics & … [摘要](https://arxiv.org/abs/2611.21480v1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。

### FlowSH: Detecting Web Attacks by Correlating Anomalous Network Flows and Endpoint Logs

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.23669v1)

- 研究问题原句定位：For the evaluation OPEN i ​ i ) ii) , we examined whether an LSH database, constructed using … [V-C 1 LSH Model Sensitivity](https://arxiv.org/html/2611.23669v1#S5.SS3.SSS1.p7)
- 方法原句定位：To conduct that, we propose FLowSH to detect web attacks coming on HTTP(S) network traffic by analysing WebFlows … [III FLowSH Approach & Design Insights](https://arxiv.org/html/2611.23669v1#S3.p1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。

### CyberDualEval: Measuring Dual-Use Cyber Risks in Frontier Language Models

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.30533v1)

- 研究问题原句定位：We investigate if realistic user contexts can sway models towards compliance or increase refusal rates, shown in Figure … [5.3 Sensitivity to User Context](https://arxiv.org/html/2611.30533v1#S5.SS3.p1)
- 方法原句定位：We introduce CyberDualEval, a benchmark with 430 vulnerable tasks for measuring dual-use cyber risk in frontier language models. … [摘要](https://arxiv.org/abs/2611.30533v1)
- 发现原句定位：Across ten leading closed- and open-weight models, we find that the models most consistently refusing risky requests also … [1 Introduction](https://arxiv.org/html/2611.30533v1#S1.p6)
- 限制：未定位，待复核。

### Coherence by Construction: Synthesizing CTI Knowledge Graphs and the Formal Limits of Coherence Validation

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.26717v1)

- 研究问题原句定位：We study an alternative paradigm, generation by simulation: rather than describing a relational artifact, we simulate a process … [摘要](https://arxiv.org/abs/2611.26717v1)
- 方法原句定位：We present Engine C as a demonstration that the genetic-operator paradigm transfers to structured graphs, with a direct … [IV-E Engine C: Evolutionary Optimization over STIX Graphs](https://arxiv.org/html/2611.26717v1#S4.SS5.p1)
- 发现原句定位：We show this list contains a statement only as the consequence of a resolved event, the sense in … [V-B Causal Grounding of the Wargaming Referee](https://arxiv.org/html/2611.26717v1#S5.SS2.p1)
- 限制：未定位，待复核。

### One Ocean, Many Tasks: A Data-Grounded Simulation Suite and Benchmark for Marine Robotics

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.34925v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We present OneOcean, a data-grounded simulation suite and benchmark built around a unified spatiotemporal ocean-environment product that harmonizes … [摘要](https://arxiv.org/abs/2611.34925v1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。

### Stranger Things: When Objects Appear Without Their Typical Neighbors

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.34881v1)

- 研究问题原句定位：To quantify typicality bias on real data, we measure how a model’s behavior changes between paired scenes where … [3.1 NPMI Diagnostic on Natural Data](https://arxiv.org/html/2611.34881v1#S3.SS1.p1)
- 方法原句定位：We propose Anchor-Atypicality Sampling (AAS), a simple sampling rule for paste-based augmentations that uses the NPMI signal to … [摘要](https://arxiv.org/abs/2611.34881v1)
- 发现原句定位：Across five model families (specialist detectors, open-vocabulary detectors, self-supervised, vision-language, and multimodal large language models) and three recognition … [Stranger Things: When Objects Appear Without Their Typical Neighbors](https://arxiv.org/html/2611.34881v1#abstract1)
- 限制原句定位：(i) The atypical sub-tiers are not limited to low-NPMI pairs: pairs that never co-occur in COCO train2017 score … [C.5 Generation Pipeline](https://arxiv.org/html/2611.34881v1#A3.SS5.p10)
- **保留配对比较单位**：记录配对键并对齐两组结果；缺一侧的记录单列。 术语 `paired evaluation`。[证据段落](https://arxiv.org/html/2611.34881v1#S1.p4)

### Cleave: Severing Guardrails and Auditing Spectral Coupling in Open-Weight LLMs

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.27426v1)

- 研究问题原句定位：We study open-weight LLMs (7B–320B) to test guardrail durability across model scales, using the open-weight judge Qwen3Guard-Gen-8B at … [VII Conclusion](https://arxiv.org/html/2611.27426v1#S7.p3)
- 方法原句定位：Based on this insight, we propose Cleave, a training-free attack that directly edits these weights to remove safety … [摘要](https://arxiv.org/abs/2611.27426v1)
- 发现原句定位：However, we find that these guardrails rely on the residual writing weights to trigger refusals. … [摘要](https://arxiv.org/abs/2611.27426v1)
- 限制：未定位，待复核。

### A First Look at System One Decision Models for Malware Detection

证据层级：HTML 正文与摘要。[固定版本](https://arxiv.org/abs/2611.20699v1)

- 研究问题：未定位，待复核。
- 方法原句定位：We present the first evaluation of these models for Windows Portable Executable malware detection, analyze how they decide, … [摘要](https://arxiv.org/abs/2611.20699v1)
- 发现：未定位，待复核。
- 限制：未定位，待复核。
- **保留配对比较单位**：记录配对键并对齐两组结果；缺一侧的记录单列。 术语 `Paired comparisons`。[证据段落](https://arxiv.org/html/2611.20699v1#S4.SS1.SSS0.Px2.p1)
