# AniRefine: Anime Matting as Contour Estimation and Analytic Coverage Rendering

- Paper: [2612.46445](https://arxiv.org/abs/2612.46445v1)
- Authors: Yikang Qiao, Haoyang Luo, Pan Luo, Xiang Gong, Yong Liu, Duan Huang, Ling Zhang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Extracting alpha mattes is a common task in anime production and editing. Existing methods typically estimate alpha directly using large networks, overlooking the distinctive structure of anime mattes. Analysis of ground-truth alpha mattes reveals a cel-coverage law: anime alpha can be largely characterised by a binary silhouette and a narrow coverage transition governed by the signed distance to the contour. This relationship is substantially stronger in anime images than in natural photographs. We propose AniRefine, which estimates contours, renders alpha analytically, accepts alpha estimates from local colours when reconstruction residuals are small, and selectively refines uncertain regions under a coverage budget. On ToonOut, AniRefine achieves Boundary SAD of 0.1414, Boundary IoU of 0.7928, and MAD of 0.00941 with 5.16 million parameters. Boundary SAD changes by only 2% on an independent collection created by artists. These results highlight the value of modelling coverage for efficient anime matting.

## Summary (pipeline, original wording)

_No summary generated._
