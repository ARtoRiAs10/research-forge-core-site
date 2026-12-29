# Contrastive Motif Co-membership Regularized Symmetric Nonnegative Matrix Factorization for Community Detection

- Paper: [2612.44957](https://arxiv.org/abs/2612.44957v1)
- Authors: Zhiyang Zhang, Wanghui Xiao, Zhigang Liu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Most community detectors that exploit network motifs begin by projecting higher-order structures onto pairwise matrices. The projection makes the computation manageable, but it hides the event that matters: whether all nodes of a motif select one community together. We address this event with contrastive motif co-membership regularized symmetric nonnegative matrix factorization (C-MCRSNMF). A motif of arbitrary order is summarized by a continuous co-membership score, which coincides with the all-in-one indicator for hard assignments and remains bounded for soft ones. Rather than projecting a motif onto pairs, the model rewards joint community agreement on observed instances and penalizes identical agreement on structurally matched non-instances. The contrast is combined with adjacency reconstruction, graph smoothness and a data-adaptive community-size penalty inside a rowsimplex feasible region. We derive the full gradient and solve the model by projected gradient with coefficient calibration and backtracking. Experiments on six benchmark networks show that C-MCRSNMF delivers the best mean NMI and AC on five of them, with average improvements of 4.47 and 4.91 percentage points over the strongest baselines.

## Summary (pipeline, original wording)

_No summary generated._
