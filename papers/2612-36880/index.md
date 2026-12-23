# Conformal Inference on the Number of Changepoints with Corrupted Observations

- Paper: [2612.36880](https://arxiv.org/abs/2612.36880v1)
- Authors: Seunghun Yu, Meiyi Zhu, Joonhyuk Kang, Osvaldo Simeone
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Detecting changes in the statistical behavior of a system is a core problem in monitoring, where the number of changes is often unknown. The Conformal LOwer bound on Changepoint Count (CLOCC) scheme returns a lower bound on this number with a finite-sample, distribution-free guarantee. Real sequences, however, frequently contain outliers that replace a random fraction of the samples. While the guarantee of CLOCC is preserved under corruption, the bound can fall below the true number of changepoints, since corruption weakens the evidence needed to rule out smaller counts. This paper proposes weighted CLOCC (W-CLOCC), which downweights observations with high classifier uncertainty and is proved to retain the guarantee of CLOCC. Since the fraction of corrupted samples is typically unknown, meta-learning W-CLOCC (MW-CLOCC) further fine-tunes the uncertainty model so that no knowledge of this fraction is needed. Experiments on CIFAR-100 show that both methods substantially increase the probability that the bound equals the true number of changepoints when many samples are corrupted, while maintaining the target coverage.

## Summary (pipeline, original wording)

_No summary generated._
