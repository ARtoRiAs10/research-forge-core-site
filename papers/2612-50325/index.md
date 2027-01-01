# Risk-Regularized Spectral Recycling for Continual Low-Rank Adaptation

- Paper: [2612.50325](https://arxiv.org/abs/2612.50325v1)
- Authors: Zeyang Zhang, Tieliang Gong, Junyan Lu, Jialun Wu, Hong Chen
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Although low-rank adaptation (LoRA) is effective for continual learning, prevailing methods freeze retained output subspaces and decouple compression from adaptation, preventing safe direction reuse across disjoint input supports while permitting historical drift. To resolve this issue, we propose \textbf{R}isk-Regularized \textbf{S}pectral \textbf{R}ecycling (RSR-LoRA), which penalizes input-conditioned functional drift to jointly replace the rank-$R$ adapter via a covariance-weighted quadratic surrogate. Its closed-form global minimizer strictly outperforms output-frozen updates under shared outputs, while a Recursive Covariance Spectral Majorant (RCSM) certifies empirical drift bounds without storing past features. We further derive an exact structured solver with transactional backtracking to maintain a single mergeable adapter efficiently. Extensive experiments across continual learning benchmarks demonstrate that RSR-LoRA achieves superior performance under a fixed adapter capacity.

## Summary (pipeline, original wording)

_No summary generated._
