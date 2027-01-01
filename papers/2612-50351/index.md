# Preserving decisions when shortening rating scales in language evaluation benchmarks

- Paper: [2612.50351](https://arxiv.org/abs/2612.50351v1)
- Authors: Bin Wen, Xinyu Li
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A benchmark can retain a separate annotation from every judge and still lose the distinctions that users need. We examine this problem when a five-point rating scale is shortened to four categories for release. Using fixed language model judgments, we compare all four adjacent merges and evaluate the selected mapping on held-out sources. Seven models rated 277 research ideas in the Research Idea Novelty Judgment Benchmark. Four models rated 800 SummEval summaries on four dimensions. Merging scores 3 and 4 maximized exact agreement in every training fold, raising agreement on held-out sources by 30.31 and 20.43 percentage points, respectively. For a user selecting ratings of at least 4, this merge concealed 91.44% and 62.29% of disagreements across the threshold. A decoder given only the released category reconstructed 21.87% and 29.27% of individual decisions incorrectly. Within SummEval, the share of conflicts concealed ranged from 40.43% for fluency to 93.30% for coherence. Protecting the threshold before choosing a merge preserved every decision while still increasing agreement in both resources. We provide a reproducible audit of all 16 contiguous partitions and a worked example of how to document which decisions a release supports.

## Summary (pipeline, original wording)

_No summary generated._
