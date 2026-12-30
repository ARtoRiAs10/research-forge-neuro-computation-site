# Beyond Visual Diagnosis: A Knowledge-Grounded Multimodal Framework for Multi-Crop Disease Diagnosis and Advisory

- Paper: [10-64898-2026-12-17-775039](https://www.biorxiv.org/content/10.64898/2026.12.17.775039v1)
- Authors: Draz, H. U., Pervaiz, T., Aljohani, A.
- Published: 2026-12-27 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Crop diseases cause major yield losses, and smallholder farmers in South Asia rarely get a timely diagnosis. Most existing AI tools only recognize a disease from an image. They cover a few crops and give limited guidance on what the farmer should do next. This paper presents a knowledge-grounded multimodal framework for multi-crop plant disease diagnosis. A single-class YOLO26s detector finds the diseased region, an imbalance-aware ViT-Base model classifies it, and a knowledge base supplies matching agronomic guidance. A language model then turns this evidence into an answer in English or Urdu. The classifier was trained on 123,588 images covering 91 disease classes across 14 crops, using capped inverse-frequency class weights and focal loss. It reached 95.10% test accuracy and 92.64% macro-F1. The detector was trained on 14 merged crop datasets and obtained a mAP@50 score of 69.12% on the held-out images. The knowledge base contains a collection of 291 entries on crop diseases. The hybrid retrieval method using dense E5 embeddings with BM25 and cross-encoder reranking obtained a Hit@10 of 0.985 and a Hit@1 of 0.824. The results indicate that the detection, classification, retrieval, and English and Urdu response generation processes can be unified into a single system. The framework provides a practical ground for disease advisory in South Asian agriculture.

## Summary (pipeline, original wording)

_No summary generated._
