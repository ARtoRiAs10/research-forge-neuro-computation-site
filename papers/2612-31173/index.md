# Same Explanations, Opposite Effects: How Data Construction Shapes WebPRM Judgment

- Paper: [2612.31173](https://arxiv.org/abs/2612.31173v1)
- Authors: Dingyang Lin, Chenglong Wang, Yingfeng Luo, Tong Xiao, Jingbo Zhu
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.3597
- Topics: Brain-Computer Interfaces

## Abstract

Web process reward models (WebPRMs) can use candidate actions and their rationales to decide what a web agent should do next. If preferred and rejected actions receive explanations generated under different conditions, rationale wording can reveal the training label. Holding the actions, labels and available explanations fixed, we show that changing how rationale sources are paired with labels changes whether identical test explanations help or hinder judgment. WebContrast tests this effect on 500 pages from 130 websites, each with two goals requiring opposite choices. PreAct reconstructs both candidates' training rationales from the same pre-execution information without seeing the label. In the two-seed comparison, replacing the original training rationales with PreAct rationales increases the accuracy gain from adding fixed test explanations by 5.60 percentage points on Qwen3-8B and 18.75 on Llama-3.1-8B-Instruct. PreAct also completes more closed-loop WebShop tasks with actor rationales, although evaluation with the original Collection rationales favors the original-data models.

## Summary (pipeline, original wording)

- **Problem:** Web process reward models (WebPRMs) can use candidate actions and their rationales to decide what a web agent should do next.
- **Method:** Holding the actions, labels and available explanations fixed, we show that changing how rationale sources are paired with labels changes whether identical test explanations help or hinder judgment.
- **Key result:** WebContrast tests this effect on 500 pages from 130 websites, each with two goals requiring opposite choices.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31173v1
- **Key numbers:**
  - 500 reported value — WebContrast tests this effect on 500 pages from 130 websites, each with two goals requiring opposite choices. (source: https://arxiv.org/abs/2612.31173v1)
  - 130 reported value — WebContrast tests this effect on 500 pages from 130 websites, each with two goals requiring opposite choices. (source: https://arxiv.org/abs/2612.31173v1)
  - 5.6 reported value (percent) — In the two-seed comparison, replacing the original training rationales with PreAct rationales increases the accuracy gain from adding fixed test explanations by 5.60 percentage points on Qwen3-8B and  (source: https://arxiv.org/abs/2612.31173v1)
  - 8 reported value (B) — In the two-seed comparison, replacing the original training rationales with PreAct rationales increases the accuracy gain from adding fixed test explanations by 5.60 percentage points on Qwen3-8B and  (source: https://arxiv.org/abs/2612.31173v1)
  - 18.75 reported value — In the two-seed comparison, replacing the original training rationales with PreAct rationales increases the accuracy gain from adding fixed test explanations by 5.60 percentage points on Qwen3-8B and  (source: https://arxiv.org/abs/2612.31173v1)
  - 3.1 reported value — In the two-seed comparison, replacing the original training rationales with PreAct rationales increases the accuracy gain from adding fixed test explanations by 5.60 percentage points on Qwen3-8B and  (source: https://arxiv.org/abs/2612.31173v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Web process reward models (WebPRMs) can use candidate actions and their rationales to decide what a web agent should do next.; Holding the actions, labels and available explanations fixed, we show that changing how rationale sources are paired with labels changes whether identical test explanations help or hinder judgment.; In the two-seed comparison, replacing the original training rationales with PreAct rationales increases the accuracy gain from adding fixed test explanations by 5.60 percentage points on Qwen3-8B and 18.75 on Llama-3.1-8
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
