# How Can We Refine Corrupted Graphs without Erasing Anomalies? Intervention-Guided Co-Refinement under Joint Corruption

- Paper: [2612.34867](https://arxiv.org/abs/2612.34867v1)
- Authors: Xudong Liu, Zhao Qin, Shenghe Zheng, Yiding Fu, Zhaonian Zou
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Graph anomaly detection often relies on discrepancies between nodes and their neighborhoods. When graph structure and node features are both corrupted, joint denoising can reinforce unreliable agreement between the two views and smooth away residuals that reveal anomalies. We propose EchoSafe, a dual-channel framework that refines representations for anomaly detection by separating neighborhood consensus from protected residuals. In each round, EchoSafe tests the evidence for refinement by temporarily removing low-credibility edges and masking the representation dimensions with the largest deviations from the neighborhood consensus. An anti-echo gate prevents fragile agreement from increasing edge credibility, and a residual selector retains node-specific deviations that persist under the interventions. Edge credibility is maintained across rounds, while feature credibility is recomputed in each round. Across six benchmarks, EchoSafe achieves the highest mean AUROC on four under independently generated structure and feature corruption and on five under coupled corruption.

## Summary (pipeline, original wording)

_No summary generated._
