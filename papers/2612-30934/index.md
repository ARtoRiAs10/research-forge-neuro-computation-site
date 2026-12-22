# GLOO: Hyperparameter-Free Regularization via Geometric Leave-One-Out and Layer-Wise Renormalization Group

- Paper: [2612.30934](https://arxiv.org/abs/2612.30934v1)
- Authors: Petr Taborsky, Lars Kai Hansen, Morten Mørup
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.3111
- Topics: EEG/fMRI Analysis

## Abstract

Tuning regularization hyperparameters in supervised learning remains computationally costly, whether through grid search, Bayesian optimization, or other hyperparameter optimization techniques. We introduce Geometric Leave-One-Out (GLOO), which replaces this tuning with a closed-form, scale-free noise-to-signal projection ratio derived from the information geometry of leave-one-out prediction. Specifically, no validation split, probabilistic weight prior, or additional optimization of the regularization strength is required. Consequently, training uses all data and is regularization hyperparameter-free. For deep networks, Renormalization-Group GLOO (RG-GLOO) uses input-to-output coarse-graining to account for compositional dependencies between layers and applies adaptive layer-wise weight decay at each optimizer step. Our theory also sheds light on AdamW's success: second-moment rescaling aligns regularization scales across layers, explaining why a single global regularizer can suffice even for deep architectures. We apply GLOO to find AdamW's weight decay coefficient in closed form updated adaptively during the training. Evaluations span 30 public regression and classification benchmarks, vision networks, and billion-parameter Llama finetuning. On CIFAR-10 ResNet-18, GLOO leads the measured compute-loss Pareto front, achieving lower mean test loss than validation-selected 19-point grid search at $9.5$-fold lower compute. Even when matched against a test-oracle global weight-decay grid, layer-wise RG-GLOO achieves lower test loss and higher accuracy on both Vision Transformer architectures and, without dropout, lowers Llama loss and perplexity below dropout-regularized baselines. We believe GLOO provides a versatile and efficient framework for supervised learning in modern settings circumventing the need to specify regularization hyper-parameters.

## Summary (pipeline, original wording)

- **Problem:** Tuning regularization hyperparameters in supervised learning remains computationally costly, whether through grid search, Bayesian optimization, or other hyperparameter optimization techniques.
- **Method:** We introduce Geometric Leave-One-Out (GLOO), which replaces this tuning with a closed-form, scale-free noise-to-signal projection ratio derived from the information geometry of leave-one-out prediction.
- **Key result:** Evaluations span 30 public regression and classification benchmarks, vision networks, and billion-parameter Llama finetuning.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We believe GLOO provides a versatile and efficient framework for supervised learning in modern settings circumventing the need to specify regularization hyper-parameters.
- **Limitations:** Tuning regularization hyperparameters in supervised learning remains computationally costly, whether through grid search, Bayesian optimization, or other hyperparameter optimization techniques.
- **Datasets:** CIFAR-10
- **Equations (LaTeX):** $9.5$
- **Source:** https://arxiv.org/abs/2612.30934v1
- **Key numbers:**
  - 30 reported value — Evaluations span 30 public regression and classification benchmarks, vision networks, and billion-parameter Llama finetuning. (source: https://arxiv.org/abs/2612.30934v1)
  - 10 reported value — On CIFAR-10 ResNet-18, GLOO leads the measured compute-loss Pareto front, achieving lower mean test loss than validation-selected 19-point grid search at $9.5$-fold lower compute. (source: https://arxiv.org/abs/2612.30934v1)
  - 18 reported value — On CIFAR-10 ResNet-18, GLOO leads the measured compute-loss Pareto front, achieving lower mean test loss than validation-selected 19-point grid search at $9.5$-fold lower compute. (source: https://arxiv.org/abs/2612.30934v1)
  - 19 reported value — On CIFAR-10 ResNet-18, GLOO leads the measured compute-loss Pareto front, achieving lower mean test loss than validation-selected 19-point grid search at $9.5$-fold lower compute. (source: https://arxiv.org/abs/2612.30934v1)
  - 9.5 reported value — On CIFAR-10 ResNet-18, GLOO leads the measured compute-loss Pareto front, achieving lower mean test loss than validation-selected 19-point grid search at $9.5$-fold lower compute. (source: https://arxiv.org/abs/2612.30934v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, optimization, benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We introduce Geometric Leave-One-Out (GLOO), which replaces this tuning with a closed-form, scale-free noise-to-signal projection ratio derived from the information geometry of leave-one-out prediction.; For deep networks, Renormalization-Group GLOO (RG-GLOO) uses input-to-output coarse-graining to account for compositional dependencies between layers and applies adaptive layer-wise weight decay at each optimizer step.; We apply GLOO to find AdamW's weight decay coefficient in closed form updated adaptively during the training.; We believe GLOO provides a versatile and efficient framework for supervised learning in modern settings circumventing the need to specify regularization hyper-parameters.
- Inputs: paper abstract and metadata; dataset: CIFAR-10
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
