# PHYSCAST: Accurate and Efficient Neural Simulation for Rigid Bodies

- Paper: [2612.41311](https://arxiv.org/abs/2612.41311v1)
- Authors: Dhrubo Saha, Chuanxia Zheng
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Neural simulators have emerged as a promising direction for physical AI, but existing approaches typically predict the motion of dense surface points autoregressively. In this paper, we introduce PHYSCAST: a simple, flexible, and general framework for accurate and efficient neural simulation of rigid bodies. To enforce rigidity, PHYSCAST directly predicts the SE(3) motion of each object, so that all of its surface points move together as a coherent whole. We also predict all future frames simultaneously, without relying on error-prone motion histories. Extensive experiments on four MOVi datasets and two articulated-body datasets demonstrate substantial improvements in terms of both accuracy and efficiency. Notably, PHYSCAST is the first neural rigid body simulator that works effectively on articulated bodies, being 100 times more accurate and 300 times faster. Finally, unlike previous methods, PHYSCAST continues to improve as the training dataset grows, making it a promising step toward foundation models for rigid-body neural simulation.

## Summary (pipeline, original wording)

_No summary generated._
