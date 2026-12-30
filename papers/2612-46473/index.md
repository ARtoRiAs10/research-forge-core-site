# From Training to Formulas: Rethinking Linear Probing

- Paper: [2612.46473](https://arxiv.org/abs/2612.46473v1)
- Authors: Jiahuan Wang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Researchers often train a classifier for every frozen encoder only to keep the ranking. Across 24 encoders and four image classification tasks, ridge regression changes 14.1% of a trained linear probe's predictions yet recovers the same ordered top three on every task. A single solve gives a median 61.6-fold speedup on cached features. To isolate what the solve captures, we compare two shortcuts for the same cross-entropy objective. One Newton step from zero recovers the ordered top three on all four tasks. L-BFGS capped at ten iterations does so on one. Median times per head are 4.73 ms and 39.42 ms, respectively. We then progressively equalize the singular values of the transformed feature--label association. From image margins we derive bounds on encoder ranks throughout this continuous path. On every fixed panel the leader survives the entire path, even as a third-place finish changes hands.

## Summary (pipeline, original wording)

_No summary generated._
