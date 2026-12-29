# Opinion as Prior: Supervised VA Prediction for DimASQP

- Paper: [2612.45164](https://arxiv.org/abs/2612.45164v1)
- Authors: Yaoshuo Wu, Haiqin Yang, Zhong Ming
- Published: 2026-12-28 · Venue: Neural Information Processing (ICONIP 2026), Communications in Computer and Information Science 3198 (2027), pp. 554-568
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Aspect-based sentiment analysis increasingly represents sentiment as continuous Valence-Arousal (VA) values rather than discrete polarity. In Dimensional Aspect Sentiment Quad Prediction (DimASQP), this raises the evaluation bar: the official Continuous F1 metric discounts every correctly extracted quadruplet by its VA error. Existing token-pair matrix extractors predict VA at token positions, which is misaligned with quadruplet-level evaluation and lets the opinion expression influence VA only implicitly. In this paper, we propose opinion-prior supervision, an auxiliary objective that trains a VA prior computed from the opinion span directly against the gold labels, and instantiate it as the Opinion-Guided VA head, which adds a gated aspect-opinion residual to this prior. A controlled ablation attributes the gain to the supervision signal rather than to the prior-residual decomposition. With the extraction architecture held fixed, we compare the VA heads on the quadruplets that all three match. The Opinion-Guided head reduces Euclidean VA error relative to the token-level baseline by 3.4% on Restaurant and 7.5% on Laptop, with gains concentrated on short opinion expressions.

## Summary (pipeline, original wording)

_No summary generated._
