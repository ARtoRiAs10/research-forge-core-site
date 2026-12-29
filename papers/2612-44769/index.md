# Adapting Molecular Foundation Models for Macrocyclic Peptide Affinity Prediction via Robust Proxy Rehearsal

- Paper: [2612.44769](https://arxiv.org/abs/2612.44769v1)
- Authors: Loka Li, Kun Zhang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Adapting a molecular foundation model to macrocyclic peptides should improve peptide affinity prediction without losing the small-molecule accuracy the model already has. We call keeping that accuracy retention. Retention is hard even to measure here, because the model's original affinity corpus is not released: it has to be estimated on a proxy built from public measurements, whose protein-family composition and coverage differ from the true pretraining mixture. We therefore ask which per-family quantity should be controlled when the proxy is imperfect. Minimising the largest absolute family risk is not enough, because the hardest family may be one that adaptation has already improved. Controlling each family's degradation relative to the pretrained model is enough: we show that the largest such degradation is exactly the worst-case retention over all family compositions of the source, and a conditional bound separates the effects of finite sampling, within-family mismatch and missing coverage. We turn this into Robust Proxy Rehearsal (RPR), which rehearses proxy data under reference-relative penalties and adaptively emphasises the families that degrade during adaptation. Instantiated with Boltz-2 and run over three random seeds, RPR improves on uniform replay on both sides of the trade-off, raising the median within-family Spearman correlation from 0.38 to 0.46 on small molecules and from 0.17 to 0.26 on macrocycles, while also improving two external peptide benchmarks; it also halves the largest per-family degradation on held-out small-molecule data, from 0.44 down to 0.23. The code is publicly available at https://github.com/lokali/RPR.

## Summary (pipeline, original wording)

_No summary generated._
