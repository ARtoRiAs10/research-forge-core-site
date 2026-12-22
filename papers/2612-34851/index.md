# ANCHOR: Adaptive Non-parametric Continual Hyperspherical Open-set Recognition for Home-Robot Object Recognition

- Paper: [2612.34851](https://arxiv.org/abs/2612.34851v1)
- Authors: Rishav Kumar, Darshita Jain, Anima Majumder
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Continual open-set domain adaptation requires a system to adapt across a domain shift, reject unknown objects, and learn new classes without forgetting. The standard approach of aligning target features to the source pulls unknown objects into the known region and compromises the open-set boundary; updating the network online further causes catastrophic forgetting of earlier classes. On the COSDA-HR benchmark, even a carefully tuned gradient-trained pipeline reaches only $17\%$ known-class accuracy once $90\%$ of unknowns must be rejected. We propose ANCHOR to resolve both conflicts without updating the network: on a frozen backbone, it decouples classification and open-set rejection into separate feature spaces, classifying in a domain-aligned space to bridge the domain gap while scoring rejection in the raw feature space so the source-calibrated boundary is never corrupted by alignment. Evaluated on COSDA-HR with a DINOv2-B backbone, ANCHOR reaches an H-Score of $63.58$, outperforming all baselines, and is the only method to achieve positive backward transfer, doing so across both self-supervised transformer and supervised CNN backbones. On a constructed CORe50 protocol it again leads on H-Score, with positive backward transfer on the same backbone. The framework requires no backpropagation on the target stream.

## Summary (pipeline, original wording)

_No summary generated._
