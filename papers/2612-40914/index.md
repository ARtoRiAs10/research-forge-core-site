# AGyS: A Two-Stage Method for Ancient Glyph Instance Search

- Paper: [2612.40914](https://arxiv.org/abs/2612.40914v1)
- Authors: Haiwen Xie, Lan Lin
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

To assess another scholar's proposed interpretation of a character on a bamboo or wooden slip (jiandu), readers need to examine the cited glyph in context. Given only a crop from an article, how can readers quickly find the source scan in a large digital archive and locate the glyph on it? We call this task glyph instance search. Our method, Ancient Glyph Search (AGyS), keeps low-confidence detections when indexing scans to avoid losing the source. Using crops from multiple detectors, we train a Transformer encoder to match different views of one instance and distinguish it from other instances of the same character. AGyS ranks candidates by cosine similarity between query and candidate embeddings. On DeepJiandu, AGyS achieves a Top-1 hit rate of 98.06% and a Top-5 hit rate of 98.88%. To make this search method widely available to paleographers, we developed Jiandu Reader, a desktop application based on AGyS. We plan to distribute it free of charge to the academic community. For the AGyS code, see https://github.com/H-xie/AGyS.

## Summary (pipeline, original wording)

_No summary generated._
