# Recovery Misread as Relapse: Benchmarking Temporal Trajectory Blindness in Social Media Mental Health Screening

- Paper: [2612.35202](https://arxiv.org/abs/2612.35202v1)
- Authors: Fiza Pathan, Sudhanshu Kakkar, Azizul Haque, Prajakta Belsare, Moh Khalid Hasan
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Automated social media screening is increasingly explored to identify people needing mental health support. Consider this post: "Last year I was depressed and hopeless, crying every night and pushing everyone away. These days I'm doing much better." Despite several signs of distress, the writer describes improvement. A model relying on such signs may flag this person while missing others still struggling. To our knowledge, there is hardly any dataset in the literature that records whether a narrative moves toward or away from distress, so such errors are rarely measured. We introduce EmoCorpus, 30,192 Reddit posts annotated for seven conditions aligned with the Diagnostic and Statistical Manual of Mental Disorders, recovery stage and narrative direction. We used a large language model to produce the labels, and about one-third were manually reviewed. Then, we propose EmoBeat, a hierarchical transformer that reads up to 960 tokens, supervises tense per region, up-weights present-tense regions and penalizes depression predictions on recovering posts. We then compare two versions of EmoBeat with nine other classifiers, from word-based models to transformers. On improving or recovered posts, every model underperforms relative to its overall results. Models incorrectly identify depression in 12% to 30% of posts without it and miss it in 20% to 38% of posts with it. The proposed EmoBeat shifts this balance toward fewer false alarms, with the lowest false positive rate of all models (12%, against 20% for a standard transformer). Removing either the present-tense weighting or the depression penalty raises it to 17%.

## Summary (pipeline, original wording)

_No summary generated._
