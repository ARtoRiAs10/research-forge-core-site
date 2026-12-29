# SemChartGS: Semantic Chart-Conditioned Reconstruction of Textured Mesh Assets from Gaussian Splatting

- Paper: [2612.44729](https://arxiv.org/abs/2612.44729v1)
- Authors: Junyi Zhang, Yuanchuan Wang, Qichao Wang, Min Zhang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Gaussian Splatting enables high-quality novel-view synthesis, but its unconnected primitives lack the face connectivity, UV coordinates, and texture maps required by standard mesh assets. Existing Gaussian-to-mesh methods recover increasingly accurate surfaces but do not jointly address compact, regular tessellation, UV parameterization, and explicit textures. This limitation stems from handling geometry, topology, UVs, and appearance separately, without a shared structure linking Gaussian evidence to mesh faces and texture domains. We therefore present SemChartGS, which reconstructs UV-textured mesh assets from calibrated multi-view images using a trained Gaussian Splatting representation. Our key insight is to organize Gaussian geometry and semantic features into semantically guided surface charts shared by mesh refinement and UV parameterization. Building on this shared representation, our chart-conditioned mesh refinement jointly optimizes geometry and topology under multi-view and chart-local supervision, while the final same-chart regions define coherent UV domains for Gaussian color transfer and texture refinement. Experiments across multiple datasets show that SemChartGS achieves competitive surface accuracy while using the fewest vertices and attaining the lowest mean triangle aspect ratio. It also produces $64\times$ fewer UV islands than the next-best baseline. The exported assets enable effective texture editing and robust surface simulation.

## Summary (pipeline, original wording)

_No summary generated._
