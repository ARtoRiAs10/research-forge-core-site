# PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token Weighting

- Paper: [2612.50731](https://arxiv.org/abs/2612.50731v1)
- Authors: Ruslan Berdichevsky, Oded Ovadia, Elad Ben-Zaken, Roei Zigelman
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Leading language models increasingly use sparse mixture-of-experts (MoE) architectures, which can shift the bottleneck from computation to memory, and expert pruning can relieve it at a potential cost to accuracy or generalization. We introduce PURGE, a reconstruction-driven method for joint expert selection that accounts for native rerouting and gate renormalization. For each layer, PURGE solves a convex relaxation of a streaming quadratic surrogate that is exact for single and paired deletions and needs only two additional expert evaluations per token, then refines the selection with greedy swaps under native rerouting. The reconstruction objective supports functional token weighting, allowing each token's contribution to depend on its role in the response. Guided by our empirical observations, we exploit this flexibility to balance reconstruction across reasoning and answer tokens and to emphasize reasoning-transition positions. Under extreme pruning, PURGE outperforms the evaluated baselines in mean task retention without retraining.

## Summary (pipeline, original wording)

_No summary generated._
