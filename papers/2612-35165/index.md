# Calibrated Confidence-Aware Fusion Network (CCAFN) for COVID-19 CT Image Classification

- Paper: [2612.35165](https://arxiv.org/abs/2612.35165v1)
- Authors: Tuba Jameel, Fatima Asif, Ayesha Arshad, Zubia Naeem
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The COVID-19 pandemic has created an urgent need for fast and accurate diagnostic systems. While recent advances in deep learning have enabled effective COVID-19 classification from chest CT scans, individual CNNs may lack global contextualization, confidence calibration, and interpretability. This study builds upon the fuzzy rank-based ensemble proposed by Kundu et al., which combines VGG11, WideResNet50-2, and InceptionV3 using a Gompertz-based fusion function. We identify limitations including the use of a fixed empirical Gompertz constant and limited confidence-aware interpretability. We propose the Calibrated Confidence-Aware Fusion Network (CCAFN), which introduces three main improvements. First, an SE block is integrated into WideResNet50-2 for channel-wise feature recalibration. Second, Temperature Scaling is applied to each backbone to obtain calibrated probability outputs. Third, a Fusion MLP learns adaptive weights from the calibrated probabilities and confidence scores of the three backbones. Grad-CAM is additionally applied to each backbone, with the resulting heatmaps aggregated to provide an overall visualization of influential lung regions. The proposed approach was evaluated on the Harvard Dataverse CT and SARS-CoV-2 CT Scan datasets. CCAFN achieved an accuracy of 94.40% with an average confidence of 0.9155 on Harvard Dataverse and 99.19% with an average confidence of 0.9700 on the SARS-CoV-2 dataset. The results demonstrate that CCAFN provides adaptive fusion, calibrated confidence, and improved interpretability while maintaining competitive COVID-19 classification performance.

## Summary (pipeline, original wording)

_No summary generated._
