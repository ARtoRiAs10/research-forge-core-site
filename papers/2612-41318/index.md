# A Progressively Compensated Linear Indexer for Sparse Attention

- Paper: [2612.41318](https://arxiv.org/abs/2612.41318v1)
- Authors: Gramsci Li, Heng Xu, Lele Yang, Zhu Meng, Fei Su, Zhicheng Zhao
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A few index heads can identify which keys deserve full scoring even when those heads cannot reliably select the final attention set. We exploit this difference in the Progressively Compensated Linear Indexer (PCLI). A linear scan uses activation rates from completed query blocks. The variant PCLI$^\dagger$ restores nonlinear responses on successively smaller pools, prioritizing heads whose residuals varied most across keys in the preceding block. On 24 held-out LongBench v2 contexts with GLM-5.3, PCLI$^\dagger$ lowers mean relative attention output error from 0.162% to 0.035% at the same estimated scoring budget as direct reranking. Freezing the first head order gives 0.036% error. These results suggest that a small subset of heads can guide pruning even when final selection still requires all heads.

## Summary (pipeline, original wording)

_No summary generated._
