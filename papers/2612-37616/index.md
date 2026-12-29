# Evidence Grounding Without the Global Caution Shortcut

- Paper: [2612.37616](https://arxiv.org/abs/2612.37616v1)
- Authors: Leiyue Chen, Hailun Xu, Kun Xu, Kanchan Sarkar
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.4008
- Topics: Computational Neuroscience Models

## Abstract

Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions. Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines. We introduce WITNESS, factoring step-0 likelihood to preserve answer learning while replacing the pointwise gate with counterfactual and cross-question pooling at $1\times$ memory. Across three seeds against calibrated CE (plus Seed-42 DPO, GRPO, probes, full-FT, and 14B), WITNESS cuts multi-hop refusals $5$--$9\times$ and lifts low-FPR recall (Daily-Unk TPR@5% $35.3\% \to 50.6\%$; 7:1 MuSiQue $+8.2$ pp), trading $0.7$--$1.2$ pp AUROC ($6.3$--$6.5$ pp TPR@10%) on 1:1 SQuAD 2.0 before tying at 15:1.

## Summary (pipeline, original wording)

- **Problem:** Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions.
- **Method:** We introduce WITNESS, factoring step-0 likelihood to preserve answer learning while replacing the pointwise gate with counterfactual and cross-question pooling at $1\times$ memory.
- **Key result:** Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** SQuAD
- **Equations (LaTeX):** $1\times$; $--$; $and lifts low-FPR recall (Daily-Unk TPR@5%$
- **Source:** https://arxiv.org/abs/2612.37616v1
- **Key numbers:**
  - 7 reported value (B) — Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines. (source: https://arxiv.org/abs/2612.37616v1)
  - 42 reported value — Across three seeds against calibrated CE (plus Seed-42 DPO, GRPO, probes, full-FT, and 14B), WITNESS cuts multi-hop refusals $5$--$9\times$ and lifts low-FPR recall (Daily-Unk TPR@5% $35.3\% \to 50.6\ (source: https://arxiv.org/abs/2612.37616v1)
  - 14 reported value (B) — Across three seeds against calibrated CE (plus Seed-42 DPO, GRPO, probes, full-FT, and 14B), WITNESS cuts multi-hop refusals $5$--$9\times$ and lifts low-FPR recall (Daily-Unk TPR@5% $35.3\% \to 50.6\ (source: https://arxiv.org/abs/2612.37616v1)
  - 5 reported value (%) — Across three seeds against calibrated CE (plus Seed-42 DPO, GRPO, probes, full-FT, and 14B), WITNESS cuts multi-hop refusals $5$--$9\times$ and lifts low-FPR recall (Daily-Unk TPR@5% $35.3\% \to 50.6\ (source: https://arxiv.org/abs/2612.37616v1)
  - 35.3 reported value — Across three seeds against calibrated CE (plus Seed-42 DPO, GRPO, probes, full-FT, and 14B), WITNESS cuts multi-hop refusals $5$--$9\times$ and lifts low-FPR recall (Daily-Unk TPR@5% $35.3\% \to 50.6\ (source: https://arxiv.org/abs/2612.37616v1)
  - 50.6 reported value — Across three seeds against calibrated CE (plus Seed-42 DPO, GRPO, probes, full-FT, and 14B), WITNESS cuts multi-hop refusals $5$--$9\times$ and lifts low-FPR recall (Daily-Unk TPR@5% $35.3\% \to 50.6\ (source: https://arxiv.org/abs/2612.37616v1)

## Buildability

- Method family: lif_hh_simulator
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines.; We introduce WITNESS, factoring step-0 likelihood to preserve answer learning while replacing the pointwise gate with counterfactual and cross-question pooling at $1\times$ memory.
- Inputs: paper abstract and metadata; dataset: SQuAD
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
