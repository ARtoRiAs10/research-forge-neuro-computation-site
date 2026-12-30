# TabVeto: Overruling Missing Values That Switch Sides in TabPFN

- Paper: [2612.46917](https://arxiv.org/abs/2612.46917v1)
- Authors: Quanrui Feng
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Tabular foundation models such as TabPFN read blank cells as a signal, because blanks often say something about the label. The signal comes from a recording habit, and habits change across hospitals, years and forms. We show that TabPFN keeps trusting the old habit. On 14 public tables with controlled blanks, its AUROC falls from 95.6 to 41.1, below chance, when the relation between blanks and labels reverses. Common imputation leaves much of the old signal in place, and removing the signal is costly when the habit has not changed. We propose TabVeto, which asks before it acts. A second TabPFN that sees only the filled columns serves as the referee. For two classes, we prove that the slope of one regression line, fitted without labels, equals the AUROC that the blanks alone reach on the test batch, minus one half, if the referee is calibrated and the blanks depend only on the label. TabVeto acts when the slope contradicts the old signal or when missingness is new. It equalizes blank rates across classes and relearns them if two checks pass. On these tables, fixed before we saw their data, TabVeto averages 86.8 AUROC over five degrees of shift, against 82.2 for the strongest baseline and 70.0 for TabPFN. On real blanks from six sources, corrections that are always on lose 1.0 to 1.5 points on average and more than 2 points on up to 10 of 48 pairs. TabVeto avoids most of this harm, losing 0.1 points on average and more than 2 on one pair.

## Summary (pipeline, original wording)

_No summary generated._
