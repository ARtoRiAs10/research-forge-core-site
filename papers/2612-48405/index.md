# Tensor Compression and Mixture-of-Paths Sampling for Density Ratio Estimation under Weak Overlap

- Paper: [2612.48405](https://arxiv.org/abs/2612.48405v1)
- Authors: Wei Chen, Eshant English, Yubing Wu, Junmei Yang, Delu Zeng
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Under weak overlap, a classifier can separate two populations accurately while missing orders of magnitude in their density ratio. At a fixed query, the log density can change at different rates along paths between the populations, yet the total change is the same. TeMP-DRE compresses each observation with a tensor train that preserves channel means, mixes paths at each intermediate time and learns the increments between adjacent mixtures. One affine head predicts their sum. We derive a sharp worst-case guarantee for the endpoint curvature retained by uniform path sampling and equal interval weights. At two strengths of CIFAR-10 confidence selection, TeMP-DRE reduces target log-ratio mean squared error by 34.5% and 41.8% relative to telescoping estimation. On held-out UCI EEG recordings, compressing the spectra reduces balanced log loss by 24% for the same estimator.

## Summary (pipeline, original wording)

_No summary generated._
