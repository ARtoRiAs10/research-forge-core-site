# ComplexLU: An Evidence-Assisted Multi-Modal Dataset for Complex Land-Use Segmentation

- Paper: [2612.40959](https://arxiv.org/abs/2612.40959v1)
- Authors: Guanjun Zhou, Jienan Lyu, Keyang Zhang, Yihao Gu, Junfei Gou, Yiwen Hu, Miao Yang, Jiyao Zhao, Weihuan Zheng, Runmin Dong
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Thematic mapping of complex land-use categories is essential for regional planning and sustainable development. However, complex functional regions exhibit diverse spatial configurations and are often characterized by multiple constituent elements, making their identification and delineation challenging using global visual features alone. We introduce ComplexLU, a high-resolution, evidence-assisted multimodal dataset covering 12 foreground functional land-use categories. Each in-domain positive sample is annotated with a region-level semantic mask, localized key-element annotations, and a reasoning description. Based on these annotations, we establish six evaluation protocols covering visual-only segmentation, multi-task segmentation, category-conditioned semantic segmentation, referring-style segmentation, reasoning segmentation, and evidence-assisted referring segmentation. Extensive experiments reveal three key findings. First, under the limited-annotation setting, LLM-based segmentation models generally outperform the evaluated conventional visual segmentation baselines. Second, for functional-region segmentation with explicitly defined target categories, generating explicit reasoning descriptions or intermediate element-mask predictions does not consistently improve final segmentation performance under the evaluated protocols. Third, explicitly supervising local key elements further enhances LLM-based segmentation. Based on this finding, we introduce an element-assisted LLM-based segmentation approach that jointly predicts local element masks and holistic functional-region masks without requiring explicit reasoning-text supervision. This approach improves both segmentation accuracy and cross-region generalization. ComplexLU provides a unified benchmark for developing more accurate and generalizable vision-language models for remote-sensing thematic mapping.

## Summary (pipeline, original wording)

_No summary generated._
