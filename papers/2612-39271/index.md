# A New Definition of True Negatives in Multiclass Classification

- Paper: [2612.39271](https://arxiv.org/abs/2612.39271v1)
- Authors: Spencer Angus Thomas
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In classification tasks, a true negative (TN) is defined as an instance correctly identified as not pertaining to the target class. This conventional definition is sufficient for binary cases, though when extending to multiclass problems is unreliable and inflates TN-based performance scores. We demonstrate with a range of classification models and datasets that non-TN based metrics decrease with increasing number of classes, while TN-based performance metrics remain near constant due to increasing proportion of TNs relative to the other components of the confusion matrix. TN-base metrics reward instances correctly identified as not the target class, regardless of if they are correctly assigned or not. We present new definitions for true negatives in multiclass classification problems: TN$^α$ the number of instances correctly not pertaining to the target class, that are assigned to the correct target class; and TN$^β$ the number of instances correctly not pertaining to the target class, that are not assigned to the correct target class. This decouples true negatives in the multiclass case as TN = TN$^α$ + TN$^β$. We propose the use of TN$^α$ in TN-based metrics as more reliable performance indicators for classification models, demonstrating across a range of models and datasets. Finally, we highlight additional potential issues due to the fixed proportion of elements in the confusion matrix for true positives as other terms scale with the number of classes, which may also lead to unreliable metrics for multiclass classification.

## Summary (pipeline, original wording)

_No summary generated._
