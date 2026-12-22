# Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers

- Paper: [2612.31191](https://arxiv.org/abs/2612.31191v1)
- Authors: Ruihua Luo, Yuan Guo, Jiaxuan Li, Yilong Chen, Jiani Wu, Jie Xu
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3722
- Topics: Computational Neuroscience Models

## Abstract

Agents' Last Exam (ALE) evaluates AI agents on realistic, expert-level workflows with verifiable outcomes, but its reliance on experts for task construction limits scalability. We propose Paper2ALE, an AI agent system that automatically generates verifiable, long-horizon scientific tasks from research papers, code, and data. Paper2ALE adopts a multi-step, multi-shot approach to reproduce experiments, using execution logs to diagnose failures and verified intermediate results to repair and retry failed steps. It then constructs task-specific verifiers that assess numerical accuracy and protocol compliance based on reproduction evidence. Across 24 workflows from nine papers in numerical methods and optimization, 18 Paper2ALE tasks pass expert review directly (compared with 13 for independent best-of-three synthesis), with four additional tasks passing after minor edits. With one rollout per task, the best of five frontier agent systems passes only 10 of the 22 tasks, revealing three key scientific failure modes, namely protocol violations, upstream error propagation, and inconsistencies between reasoning and execution.

## Summary (pipeline, original wording)

- **Problem:** Agents' Last Exam (ALE) evaluates AI agents on realistic, expert-level workflows with verifiable outcomes, but its reliance on experts for task construction limits scalability.
- **Method:** We propose Paper2ALE, an AI agent system that automatically generates verifiable, long-horizon scientific tasks from research papers, code, and data.
- **Key result:** We propose Paper2ALE, an AI agent system that automatically generates verifiable, long-horizon scientific tasks from research papers, code, and data.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Paper2ALE adopts a multi-step, multi-shot approach to reproduce experiments, using execution logs to diagnose failures and verified intermediate results to repair and retry failed steps.; With one rollout per task, the best of five frontier agent systems passes only 10 of the 22 tasks, revealing three key scientific failure modes, namely protocol violations, upstream error propagation, and inconsistencies between reasoning and execution.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31191v1
- **Key numbers:**
  - 24 reported value — Across 24 workflows from nine papers in numerical methods and optimization, 18 Paper2ALE tasks pass expert review directly (compared with 13 for independent best-of-three synthesis), with four additio (source: https://arxiv.org/abs/2612.31191v1)
  - 18 reported value — Across 24 workflows from nine papers in numerical methods and optimization, 18 Paper2ALE tasks pass expert review directly (compared with 13 for independent best-of-three synthesis), with four additio (source: https://arxiv.org/abs/2612.31191v1)
  - 13 reported value — Across 24 workflows from nine papers in numerical methods and optimization, 18 Paper2ALE tasks pass expert review directly (compared with 13 for independent best-of-three synthesis), with four additio (source: https://arxiv.org/abs/2612.31191v1)
  - 10 reported value — With one rollout per task, the best of five frontier agent systems passes only 10 of the 22 tasks, revealing three key scientific failure modes, namely protocol violations, upstream error propagation, (source: https://arxiv.org/abs/2612.31191v1)
  - 22 reported value — With one rollout per task, the best of five frontier agent systems passes only 10 of the 22 tasks, revealing three key scientific failure modes, namely protocol violations, upstream error propagation, (source: https://arxiv.org/abs/2612.31191v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: optimization, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose Paper2ALE, an AI agent system that automatically generates verifiable, long-horizon scientific tasks from research papers, code, and data.; Paper2ALE adopts a multi-step, multi-shot approach to reproduce experiments, using execution logs to diagnose failures and verified intermediate results to repair and retry failed steps.; It then constructs task-specific verifiers that assess numerical accuracy and protocol compliance based on reproduction evidence.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
