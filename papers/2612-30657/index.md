# Agentic Proofreading for Live-Cell Microscopy Tracking

- Paper: [2612.30657](https://arxiv.org/abs/2612.30657v1)
- Authors: Yu Zhou, Justin Sonneck, Hang Yin, Lukas Johanns, Matthias Gunzer, Jianxu Chen
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Live-cell tracking in time-lapse microscopy is an essential task in modern biomedicine for studying cell migration, proliferation, and lineage dynamics. Yet mainstream analysis software still relies predominantly on a two-stage segmentation-then-linking pipeline. In practice, upstream segmentation errors such as merged cells, split fragments, and missed detections directly trigger downstream linking and division failures that even error-aware linking algorithms alone cannot fully resolve. Reliable tracking therefore remains a human-in-the-loop process, in which researchers iteratively retrain segmentation models, manually compare linking algorithms, and correct remaining errors by hand. To help experts reduce the tedious manual proofreading required in live-cell tracking, we introduce a vision-language model (VLM) agent framework that repairs initial tracking outputs by jointly resolving segmentation, linking, and division errors. Our contribution is three-fold. (1) Method: we build an agentic repair harness that equips a VLM with tools to actively inspect cell morphology and motion trajectories and directly correct tracking errors. (2) Benchmark: we construct a multi-collection tracking-repair benchmark to systematically evaluate how current VLMs handle tracking errors across imaging modalities and cell types. (3) Model: we fine-tune a compact open-weight VLM for local deployment that narrows the gap to proprietary frontier models and generalizes to unseen datasets. We hope this work helps close the last mile between automated cell tracking and reliable downstream quantitative interpretation in biomedical studies.

## Summary (pipeline, original wording)

_No summary generated._
