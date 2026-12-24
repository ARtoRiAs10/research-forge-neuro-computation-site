# Timestamp Leakage in Flow-Based Intrusion Detection Datasets: Root Cause, Prevalence, and Impact

- Paper: [2612.39747](https://arxiv.org/abs/2612.39747v1)
- Authors: Kamrul Hasan
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Flow-based intrusion detection datasets are usually cleaned by dropping identifiers and the timestamp column. We show that this does not remove capture time, and measure what the remaining time does to detection results. We define five channels through which time reaches flow features and audit six public releases. The four audited releases from one provider (BCCC) all carry a fault of the NTLFlowLyzer flow meter, also reported in concurrent work: when a flow direction holds a single packet, its inter-arrival-time statistics contain that packet's absolute Unix time. This affects 38-75% of flows. Re-extracting a day of CIC-IDS2017 from packets reproduces the leak, and patching only this fault removes it. On identical splits with leaky and fixed features, the leak distorts results in both directions. At a 1% false-positive rate, XGBoost's detection of unseen attacks rises from 13.7% to 58.6% on one release and falls from 93.7% to 23.6% on another. The sign depends on when the held-out attacks were captured, and one release is almost unaffected, so leaky results cannot be corrected afterwards. On our main testbed, tree ensembles exploit the leak under every input transform we tried, and neural models only under a quantile transform. Fixing the leak does not remove the capture schedule: benign traffic recorded during attacks remains distinguishable in four of the six releases, and detectors exploit this in two. We contribute a leak checker, a reporting checklist and a leak-free unseen-attack baseline for the testbed.

## Summary (pipeline, original wording)

_No summary generated._
