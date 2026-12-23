# Diagnosing Target Preservation for Reliable MLLM-Based Referring Video Object Segmentation

- Paper: [2612.37236](https://arxiv.org/abs/2612.37236v1)
- Authors: Jiyuan Xu, Jiahao Nie, Shuai Chen, Shuting He
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Referring video object segmentation requires identifying a language-specified target and preserving its identity throughout a video. However, mean segmentation accuracy alone provides limited insight into system reliability and the sources of failure. In this work, we investigate target preservation in a multimodal large language model-based pipeline by tracing frame-level proposals, reference masks, and propagated predictions. We find that reference errors often originate before mask generation, even when the target is visible in the selected frame, and that propagation failures can persist despite ground-truth initialization. We propose a modular framework that separates video-level target identification, single-frame reference formation, and video propagation. Support-aware control returns no candidates when visual evidence is insufficient, while conditional recovery revisits these queries with additional observations. Experiments on MeViS demonstrate competitive segmentation accuracy and computational efficiency, while design comparisons reveal trade-offs among output coverage, mask quality, and target-absent recall, highlighting the need to evaluate reliability beyond mean accuracy. Our code is available at JasonStraka/ReliableRVOS.

## Summary (pipeline, original wording)

_No summary generated._
