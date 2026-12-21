# Trajectory-Aware Universal Adversarial Attack against Query-Based Multi-Object Tracking

- Paper: [2612.30853](https://arxiv.org/abs/2612.30853v1)
- Authors: Yifan Hu, Ziqi Zhou, Lulu Xue, Yufei Song, Junbi Zhang, Minghui Li, Shengshan Hu, Leo Yu Zhang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Query-based multi-object tracking (MOT) integrates object detection and trajectory association into a unified framework. Its query propagation mechanism improves temporal modeling but also introduces new robustness risks. MOT processes long videos and therefore requires perturbations that transfer across videos. However, existing attacks lack a unified framework to exploit transferable vulnerabilities in the coupling between perception and propagation. To address this gap, we propose AdvMOT, a universal adversarial attack for query-based MOT that generates highly transferable adversarial examples. AdvMOT first introduces a perception prototype optimization strategy. It aggregates consistent perception information from semantics-preserving augmented frames and constructs a stable prototype as the optimization reference. This strategy reduces dependence on input-specific query states and improves adversarial transferability. AdvMOT then applies a perception degradation attack to jointly disrupt scene context and object appearance features, thereby weakening tracker perception. AdvMOT also introduces a trajectory propagation deviation attack that corrupts the query states maintained by track queries and disrupts cross-frame identity consistency. Experiments on four query-based trackers and three datasets demonstrate the stable and significant attack effectiveness of AdvMOT. On average, AdvMOT reduces $\mathrm{HOTA}$ and $\mathrm{IDF1}$ by $69.40\%$ and $75.33\%$, respectively. Physical-world validation experiments demonstrate the transferability of AdvMOT.

## Summary (pipeline, original wording)

_No summary generated._
