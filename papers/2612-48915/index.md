# EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses

- Paper: [2612.48915](https://arxiv.org/abs/2612.48915v1)
- Authors: Yan Zhan, Ziteng Feng, Yuxiang Xie, Zhenyu Cui, Mengkai Hou, Wanting Zhang, Tingyuan Zhu, Xin Wang, Yunze Song, Shaobo Liu, Zhijun Gao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.4033
- Topics: Connectomics

## Abstract

When an agent solves a task after an edit to its harness, would it have succeeded anyway? We independently retest 63 apparent fixes on OfficeQA. In 23 cases, all prior attempts had failed. Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new trials per case. We introduce EviMap, a shared memory for optimizing the prompts, tools, and control logic of language agents. EviMap uses task histories to guide edits and assesses overall gains separately from individual fixes. Across three searches per method, EviMap improves mean test accuracy over the Meta-Harness baseline in VERSE by 6.3 percentage points on OfficeQA and 8.6 on BrowseComp-Plus. The two methods perform similarly on AppWorld. Even when the evaluator uses these histories, replacing the proposer's diary with the map and its guidance raises mean OfficeQA accuracy from 62.6% to 64.8%.

## Summary (pipeline, original wording)

- **Problem:** When an agent solves a task after an edit to its harness, would it have succeeded anyway?
- **Method:** We introduce EviMap, a shared memory for optimizing the prompts, tools, and control logic of language agents.
- **Key result:** We independently retest 63 apparent fixes on OfficeQA.
- **Claimed novelty:** Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new trials per case.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In 23 cases, all prior attempts had failed.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48915v1
- **Key numbers:**
  - 63 reported value — We independently retest 63 apparent fixes on OfficeQA. (source: https://arxiv.org/abs/2612.48915v1)
  - 23 reported value — In 23 cases, all prior attempts had failed. (source: https://arxiv.org/abs/2612.48915v1)
  - 31.9 reported value (%) — Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new trials per case. (source: https://arxiv.org/abs/2612.48915v1)
  - 6.3 reported value (percent) — Across three searches per method, EviMap improves mean test accuracy over the Meta-Harness baseline in VERSE by 6.3 percentage points on OfficeQA and 8.6 on BrowseComp-Plus. (source: https://arxiv.org/abs/2612.48915v1)
  - 8.6 reported value — Across three searches per method, EviMap improves mean test accuracy over the Meta-Harness baseline in VERSE by 6.3 percentage points on OfficeQA and 8.6 on BrowseComp-Plus. (source: https://arxiv.org/abs/2612.48915v1)
  - 62.6 reported value (%) — Even when the evaluator uses these histories, replacing the proposer's diary with the map and its guidance raises mean OfficeQA accuracy from 62.6% to 64.8%. (source: https://arxiv.org/abs/2612.48915v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We independently retest 63 apparent fixes on OfficeQA.; We introduce EviMap, a shared memory for optimizing the prompts, tools, and control logic of language agents.; Across three searches per method, EviMap improves mean test accuracy over the Meta-Harness baseline in VERSE by 6.3 percentage points on OfficeQA and 8.6 on BrowseComp-Plus.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
