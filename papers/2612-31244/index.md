# LARVAE: Lightweight Aligned Residual Variational Autoencoders

- Paper: [2612.31244](https://arxiv.org/abs/2612.31244v1)
- Authors: Levon Papikyan, Elliot Lichtman, Awni Altabaa, John Lafferty
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #30 · Score: 0.3594
- Topics: Computational Neuroscience Models

## Abstract

The hidden states of large language models (LLMs) encode rich semantic and stylistic attributes, yet these factors are deeply entangled within a single activation space. We introduce a simple and effective framework for isolating and controlling interpretable attributes of documents such as topic and language by adapting a frozen, pretrained LLM. Our approach builds a variational autoencoder (VAE) using lightweight LoRA adapters attached to a frozen Qwen2.5 backbone, which serves as an encoder and a prefix-conditioned decoder. To disentangle specific attributes, we align the latents to external reference distributions. However, instead of using the full adapted hidden state $h_{\text{LoRA}}$, we align the residual $Δh = h_{\text{LoRA}} - h_{\text{base}}$ of the adapted model relative to the frozen base model. As a case study, we show how the proposed LARVAE architecture separates topical information from language information when trained on English documents, enabling zero-shot cross-lingual topic transfer when presented with four unseen languages. The aligned latent also drives the English-only decoder to write on-topic text in four languages it was never trained on, prompted only by a short cue in the target language.

## Summary (pipeline, original wording)

- **Problem:** However, instead of using the full adapted hidden state $h_{\text{LoRA}}$, we align the residual $Δh = h_{\text{LoRA}} - h_{\text{base}}$ of the adapted model relative to the frozen base model.
- **Method:** We introduce a simple and effective framework for isolating and controlling interpretable attributes of documents such as topic and language by adapting a frozen, pretrained LLM.
- **Key result:** Our approach builds a variational autoencoder (VAE) using lightweight LoRA adapters attached to a frozen Qwen2.5 backbone, which serves as an encoder and a prefix-conditioned decoder.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, instead of using the full adapted hidden state $h_{\text{LoRA}}$, we align the residual $Δh = h_{\text{LoRA}} - h_{\text{base}}$ of the adapted model relative to the frozen base model.
- **Datasets:** none
- **Equations (LaTeX):** $h_{\text{LoRA}}$; $Δh = h_{\text{LoRA}} - h_{\text{base}}$
- **Source:** https://arxiv.org/abs/2612.31244v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce a simple and effective framework for isolating and controlling interpretable attributes of documents such as topic and language by adapting a frozen, pretrained LLM.; To disentangle specific attributes, we align the latents to external reference distributions.; However, instead of using the full adapted hidden state $h_{\text{LoRA}}$, we align the residual $Δh = h_{\text{LoRA}} - h_{\text{base}}$ of the adapted model relative to the frozen base model.; As a case study, we show how the proposed LARVAE architecture separates topical information from language information when trained on English documents, enabling zero-shot cross-lingual topic transfer when presented with; The aligned latent also drives the English-only decoder to write on-topic text in four languages it was never trained on, prompted only by a short cue in the target language.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
