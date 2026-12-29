# Grounding is Not Evidence: Measuring Evidence Support in Grounded Video Question Answering

- Paper: [2612.44986](https://arxiv.org/abs/2612.44986v1)
- Authors: Kyunggyu Lee, Jiyoung Jung
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Video question answering models are increasingly asked to name the moment that supports their answer, yet benchmarks score this by overlap with a human annotation. We show that overlap tells where a model points, not whether its answer is supported there. Across two benchmarks and several grounded video QA models, even predictions with perfect IoP fail to reproduce the full-video response 17-24% of the time when the model is shown only the predicted window. We therefore test temporal evidence support behaviorally by comparing answer retention on the predicted window against a length-matched random window; we call this difference Support Gain. This comparison is meaningful only when the question permits it. We identify three conditions: priors must not suffice, the video must matter, and an arbitrary moment must not do just as well. On NExT-GQA, prior exclusion increases mean Support Gain by only 0.003, whereas requiring evidence specificity raises it from 0.032 to 0.124. These conditions also guide the construction of QVH-ME, a manually verified 763-question benchmark built from annotated temporal segments in QVHighlights. QVH-ME exhibits markedly lower temporal redundancy than NExT-GQA and provides per-question measurability information for future work on temporal evidence support. Dataset, code, and model outputs: https://github.com/KyungGyu-Lee/grounding-is-not-evidence

## Summary (pipeline, original wording)

_No summary generated._
