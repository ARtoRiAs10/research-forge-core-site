# Gromov-Wasserstein Geometric Flow for Whole Slide Image Prognosis Prediction

- Paper: [2612.40915](https://arxiv.org/abs/2612.40915v1)
- Authors: Qiming He, Jialin Fan, Xitong Ling, Minxi Ouyang, Mingxi Fu, Yizhi Wang, Xinyan Zhao, Xinrui Chen, Lianghui Zhu, Tian Guan, Yonghong He
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multiple instance learning (MIL) is used for whole-slide image (WSI)-based prognosis prediction, aggregating patch-level morphology into patient-level outcomes. Existing methods rely on feature-based attention or similarity-based aggregation, overlooking intrinsic metric geometry and higher-order relations among morphological patterns. Recent optimal transport (OT) based methods have introduced distribution-constrained patch-to-token transport, but do not match patient-specific geometry to a shared population-level reference, leaving outcome-associated morphological variation across patients insufficiently characterized. To address this, we propose GlowSurv, a Gromov--Wasserstein geometric flow framework for WSI prognosis prediction. GlowSurv relates patient-specific morphological configurations to a shared reference geometry, enabling structural information transfer across patients. Patient--Population Geometric Coupling (PPGC) aggregates patches across multiple WSIs into patient-specific prototypes while learning shared population-level reference geometry. Building on PPGC, Gromov--Wasserstein Stochastic Transport (GWST) combines GW relational transport with feature-based entropic OT through a convex mixture to establish the geometry-aware endpoint coupling for a Schrödinger-Bridge-based transport process; its transport endpoints supervise Geometric Schrödinger Flow Matching (GeoSFM) to learn a patient-conditioned continuous geometric flow toward the shared reference. Experiments across multiple cohorts with different endpoints demonstrate that GlowSurv outperforms state-of-the-art methods, highlighting the effectiveness of population-referenced geometric modeling for WSI prognosis prediction.

## Summary (pipeline, original wording)

_No summary generated._
