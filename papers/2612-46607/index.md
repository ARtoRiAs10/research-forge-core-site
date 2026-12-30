# TACTdiff: Type-Aware Conditional Temporal Diffusion for Synthetic Clinical Data

- Paper: [2612.46607](https://arxiv.org/abs/2612.46607v1)
- Authors: Nazia Nafis, Raffaele Marchesi, Alvaro Martinez-Perez, Maria-Cruz Villa-Uriol, Venet Osmani
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We introduce TACTdiff, a latent diffusion model that decodes each variable type through a dedicated output head, preserves temporal coherence, and uses group conditioning to generate either full synthetic populations or specific demographic groups. We benchmarked it against five baselines on three clinical cohorts (Sepsis, Hypotension, eICU) and two non-clinical datasets, evaluating fidelity, privacy, downstream utility, fairness and bias mitigation. TACTdiff achieved the lowest Wasserstein distance across all five datasets, with membership-inference attacks at chance. In the Sepsis cohort, a classifier trained solely on TACTdiff's synthetic data predicted mortality nearly as accurately as one trained on real data (AUROC 0.742 vs 0.748). In the Hypotension cohort, where the minority group was disadvantaged, augmenting real training data with TACTdiff's synthetic minority patients increased minority-group AUROC from 0.738 to 0.782 without degrading majority-group performance. In eICU, TACTdiff reproduced the rare mortality rate (1.9% vs 1.8% real), whereas three generative baselines produced less than half of it. Explicitly modelling mixed variable types alongside their temporal trajectories enhances the utility of synthetic clinical data for downstream predictive modelling. Furthermore, reliable conditional generation of targeted subgroups provides a practical foundation for bias mitigation.

## Summary (pipeline, original wording)

_No summary generated._
