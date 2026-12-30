# GrC-SAM2: Granularity-Driven Sequential Three-Way Decisions for SAM Mask Refinement

- Paper: [2612.46537](https://arxiv.org/abs/2612.46537v1)
- Authors: Qiyang Yu, Yu Fang, Fan Min, Xin Wang, Yan Chen, Xiaoqi Pang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Initial masks from promptable foundation models, such as SAM and SAM2, often contain co-occurring false positives and false negatives despite high overall accuracy. Global re-decoders risk eroding accurate interiors, whereas thresholding static error maps cannot separate decisive local edits from ambiguities that warrant finer inspection. We propose GrC-SAM2 (Granular-Computing for SAM2), a granularity-driven sequential three-way decision framework for prompt-free mask refinement over disjoint spatial granules. Globally conditioned localization first screens region-level omission and false-alarm mass, forming a sparse initial frontier that leaves reliable regions untouched. Active granules then read a shared pre-level state, combining refinement memory with spatial--frequency cues to separate directional pixel errors along complex contours. A granule-induced risk criterion weighs edit risk against workload cost to select Accept, bidirectional Revise, or Defer, with synchronous updates preserving order invariance. Across three benchmarks spanning standard and multi-megapixel images, GrC-SAM2 improves initial masks while protecting accurate interiors from global over-editing. Risk-priced deferral yields significant gains over two-way control on high-resolution scenes, while halting low-return splitting where coarse granules already suffice. These results establish granularity-driven three-way adjudication as a lightweight, prompt-free mechanism for reconciling segmentation fidelity, edit safety, and computational cost.

## Summary (pipeline, original wording)

_No summary generated._
