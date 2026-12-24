# Learning Dynamics Reveal Adversarial Distance and Membership Risk

- Paper: [2612.39494](https://arxiv.org/abs/2612.39494v1)
- Authors: Aprameyo Chakrabartty, Krishnopreya Chakraborty, Arjun Roy, Dhruv Sarkar, Deepak Ravikumar, Kaushik Roy
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.3317
- Topics: EEG/fMRI Analysis

## Abstract

Deep neural networks memorize individual training samples to different degrees, with consequences for both adversarial robustness and privacy. Yet sample-level adversarial distance and membership vulnerability are expensive to measure at scale because they typically require iterative attacks, auxiliary models, or repeated retraining. We show that both quantities are encoded in the learning trajectory itself. We study Cumulative Sample Loss (CSL) and Cumulative Sample Gradient (CSG), which summarize how a sample's loss and input gradient evolve during training and can be collected with negligible overhead. Theoretically, we first establish a direct relation between CSL and CSG. We then derive two-sided bounds on adversarial distance from sample loss and input-gradient statistics and extend these results to trajectory-level quantities. Under stability, generalization, and model-bias assumptions, we yield a formal connection between memorization, adversarial vulnerability, and privacy leakage. These results motivate efficient sample-level vulnerability estimators from training dynamics. Our adversarial-distance proxy improves mislabeled-sample detection and achieves near-perfect duplicate detection on CIFAR-10 and CIFAR-100. For privacy auditing, we introduce CSL-Diff, which identifies samples vulnerable to LiRA, AttackR, and RMIA without auxiliary models at deployment and consistently outperforms prior artifact-based predictors. Together, our results turn learning dynamics into a reusable signal for auditing robustness, privacy, and dataset quality at the cost of standard training.

## Summary (pipeline, original wording)

- **Problem:** We study Cumulative Sample Loss (CSL) and Cumulative Sample Gradient (CSG), which summarize how a sample's loss and input gradient evolve during training and can be collected with negligible overhead.
- **Method:** We show that both quantities are encoded in the learning trajectory itself.
- **Key result:** Our adversarial-distance proxy improves mislabeled-sample detection and achieves near-perfect duplicate detection on CIFAR-10 and CIFAR-100.
- **Claimed novelty:** Theoretically, we first establish a direct relation between CSL and CSG.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Under stability, generalization, and model-bias assumptions, we yield a formal connection between memorization, adversarial vulnerability, and privacy leakage.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** CIFAR-10, CIFAR-100
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39494v1
- **Key numbers:**
  - 10 reported value — Our adversarial-distance proxy improves mislabeled-sample detection and achieves near-perfect duplicate detection on CIFAR-10 and CIFAR-100. (source: https://arxiv.org/abs/2612.39494v1)
  - 100 reported value — Our adversarial-distance proxy improves mislabeled-sample detection and achieves near-perfect duplicate detection on CIFAR-10 and CIFAR-100. (source: https://arxiv.org/abs/2612.39494v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that both quantities are encoded in the learning trajectory itself.; We study Cumulative Sample Loss (CSL) and Cumulative Sample Gradient (CSG), which summarize how a sample's loss and input gradient evolve during training and can be collected with negligible overhead.; Theoretically, we first establish a direct relation between CSL and CSG.; We then derive two-sided bounds on adversarial distance from sample loss and input-gradient statistics and extend these results to trajectory-level quantities.; Under stability, generalization, and model-bias assumptions, we yield a formal connection between memorization, adversarial vulnerability, and privacy leakage.; For privacy auditing, we introduce CSL-Diff, which identifies samples vulnerable to LiRA, AttackR, and RMIA without auxiliary models at deployment and consistently outperforms prior artifact-based predictors.
- Inputs: paper abstract and metadata; dataset: CIFAR-10; dataset: CIFAR-100
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
