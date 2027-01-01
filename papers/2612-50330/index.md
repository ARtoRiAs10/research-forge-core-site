# LensGuard: A Python tool for testing automated image evaluators against human judgements

- Paper: [2612.50330](https://arxiv.org/abs/2612.50330v1)
- Authors: Nazmus Ashrafi
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Automated evaluators, from image metrics to LLM judges, score generated and processed images in place of human reviewers, yet their agreement with human judgement varies across tasks. In some studies, researchers use human verdicts to set score thresholds manually, and repeat this work for each study. We developed LensGuard, an open-source, local-first Python tool for testing automated evaluators on images from the task of interest. LensGuard collects blind human accept/reject verdicts or imports existing ones, then fits a threshold for each evaluator on calibration images. It tests each threshold once on held-out images and reports Youden's $J$, a measure of agreement beyond chance, with a 95% confidence interval. The software enforces the order of these steps within each project. Three case studies with held-out sets of 24 to 54 images illustrate this workflow. For the image metric LPIPS, agreement exceeded chance for image quality but could not be distinguished from chance for instruction-guided editing. Researchers can thus choose evaluators based on measured agreement with human verdicts.

## Summary (pipeline, original wording)

_No summary generated._
