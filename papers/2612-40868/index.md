# Cross-Class Interference in Streaming Open-Vocabulary Aerial Detection

- Paper: [2612.40868](https://arxiv.org/abs/2612.40868v1)
- Authors: Xizhe Zhang, Fan Shi, Mianzhao Wang, Jiangpeng Zheng, Xu Cheng, Shengyong Chen
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Updating a subset of query templates in a streaming open-vocabulary detector can suppress unchanged classes via two coupled mechanisms. Outer unit-sphere normalization rescales updated templates' projections onto a background subspace, causing signed background-score drift whose false positives crowd out unchanged classes across per-level top-$K_\ell$ and final top-300 filters. On OpenRSD streams, our closed-form unit-norm update (Exact) locks background projections while holding the orthogonal direction fixed, raising unchanged-class recall by +4.5 pp on DOTA-v1.0 and +1.6 pp on DIOR-R with zero reverse losses. Reserving 10% of final slots recovers 92% (DOTA) and 66% (DIOR-R) of lost targets yet leaves 54-87 extra background false positives per unit. Removing the final cap still leaves 83 DIOR-R misses (82 at per-level filtering): raising per-level capacity alone recovers 77/82, versus 0/82 for the internal post-NMS limit. Across budgets, vocabularies, OWLv2, and LVIS, these results establish when static inference, slot reservation, or projection locking is preferable.

## Summary (pipeline, original wording)

_No summary generated._
