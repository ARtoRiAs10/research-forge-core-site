# DS-TFCNet: style-invariant temporal reasoning under domain shift

- Paper: [2612.48380](https://arxiv.org/abs/2612.48380v1)
- Authors: Jose E. Lorenzo, Juan F. Quintero, Pedro R. Felix, Enrique D. Gallardo
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Video temporal reasoning models are commonly evaluated on static-unbiased benchmarks such as CATER and Diving48, where background and object cues are controlled within each dataset. However, controlling static bias inside a single visual domain does not guarantee robustness to appearance and style distribution shifts at test time. In this paper, we investigate the generalization and robustness of Temporal Fully Connected Networks (TFCNets) under visual domain shifts. First, we introduce a content-preserving robustness benchmark suite, CATER-Style and Diving48-Style, constructed by transforming the testing splits of CATER and Diving48 into diverse visual domains using TeleStyle V2. Leveraging TeleStyle V2's support for all four content-style regimes---Realistic-and-Realistic (RnR), Realistic-and-Stylized (RnS), Stylized-and-Realistic (SnR), and Stylized-and-Stylized (SnS)---we stress-test both real-world action reasoning (Diving48) and synthetic object permanence (CATER, including sim-to-real SnR shifts) while keeping ground-truth temporal dynamics intact. Second, we propose DS-TFCNet (Domain-Shift TFCNet), which preserves TFCNet's efficient global temporal receptive field while decoupling temporal reasoning from domain-specific appearance statistics via a Style-Normalized TFC (SN-TFC) operation, clip-consistent feature-style perturbation (MixStyle), and dual-level spatial and temporal-relation domain alignment.

## Summary (pipeline, original wording)

_No summary generated._
