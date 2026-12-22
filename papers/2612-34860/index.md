# Temporal alignment of Moticon OpenGo sensor insole data in public human motion datasets

- Paper: [2612.34860](https://arxiv.org/abs/2612.34860v1)
- Authors: Yueqian Liu, Yufeng Zheng
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Moticon OpenGo insoles, being portable and relatively affordable, have been used in public human motion datasets across the clinical, biomechanical, and computer vision communities. Temporal alignment is often a prerequisite for downstream analyses. Yet our audit of twelve such datasets found that the temporal alignment released with them was either poor or absent. These issues could be attributed to several factors: assuming left and right insole data are synchronised in OpenGo exports; using only discrete events or limited segments rather than all available data to determine alignment; failing to correct clock drift in long recordings; and handling missing data inappropriately. The audit involved three steps: aligning each insole independently to an available motion reference; training a contrastive left--right synchronisation model using reference-aligned data; and applying the model to synchronise insoles in datasets without a usable continuous reference. To facilitate the reuse of existing datasets that use OpenGo or similar wireless insoles, and to support the preparation of new high-quality datasets, all code and audit results are made publicly available.

## Summary (pipeline, original wording)

_No summary generated._
