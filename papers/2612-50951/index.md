# Few-Shot Causal Effect Estimation for New Continuous Treatments via Foundation Model Embeddings

- Paper: [2612.50951](https://arxiv.org/abs/2612.50951v1)
- Authors: Sophie M. Woodward, James C. Kitch, Mauricio Tec, Francesca Dominici, Claudio Battiloro
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Estimating exposure-response functions (ERFs) for continuous treatments is a central problem in causal inference. Existing methods are typically developed for a fixed treatment type and do not address few-shot settings, where a new, sparsely observed treatment is of interest. In many such settings, structured but complex multimodal attributes of the new treatment, such as text descriptions of environmental exposures or graph-structured representations of chemical properties, may be available. Pretrained foundation models, including large language and vision models, can now encode these attributes as embeddings, i.e., as low-dimensional vectors in which treatments with similar properties plausibly lie close together. Here, we study ERF estimation for a new, sparsely observed continuous treatment by borrowing information from multiple datasets involving other treatments, confounders, and outcomes. Viewing each treatment type as a task, we propose a transfer framework that combines task-specific outcome models using weights based on embeddings of treatment attributes. Our method is lightweight, interpretable, and compatible with distributed or privacy-constrained settings. A theoretical analysis characterizes how task similarity, sample size, and covariate shift determine when borrowing across tasks is beneficial. Finally, experiments on synthetic and real-world data demonstrate the effectiveness of our framework for estimating ERFs of new treatments in few-shot settings.

## Summary (pipeline, original wording)

_No summary generated._
