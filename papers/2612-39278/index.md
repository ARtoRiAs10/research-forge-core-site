# Spatial Supervision from Reference Masks for 3D Hippocampal Segmentation under Limited Training Budgets

- Paper: [2612.39278](https://arxiv.org/abs/2612.39278v1)
- Authors: Filippo Focaccia, Luca Bergamin, Fabio Aiolli, Giovanna Maria Dimitri, Andrea Tangherloni
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Hippocampal segmentation supports measurements of structure size and shape, but expert annotations are costly and three-dimensional training can be computationally demanding. We study whether geometry already present in a small set of reference masks can make supervision more effective under limited training budgets. Four auxiliary objectives emphasize boundary membership, signed changes between neighboring predictions, classwise signed distance, and depth-weighted class errors. They require no additional annotations or inference-time geometry. We evaluate fourteen combinations, including the baseline, across four datasets: the hippocampus task of the Medical Segmentation Decathlon (MSD), the Montreal Neurological Institute hippocampal subfield dataset (MNI-HISUB25), scans from the Alzheimer's Disease Neuroimaging Initiative (ADNI), and the Henry Ford Hospital (HFH) hippocampus dataset. On each of the four datasets, we train four architectures from scratch and fine-tune the pretrained medical segmentation model MedSAM3. Each condition uses three partitions and three optimization seeds. On all four datasets, each architecture trained from scratch achieved higher mean validation Dice with at least one constraint combination than with its matched baseline. Compared to their matched baselines, the highest-scoring constraint combinations improved relative mean validation Dice by approximately +1.2% to +22% across models trained from scratch and by +4.6% to +7% across the four MedSAM3 fine-tuning experiments. The full set of comparisons shows that adding a spatial objective can reduce Dice and that higher overlap can recover missed tissue while increasing false positives. The benefit of spatial supervision under limited training budgets depends on the architecture, dataset, and constraint combination.

## Summary (pipeline, original wording)

_No summary generated._
