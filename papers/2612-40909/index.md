# CardioPEGM: Motion-Aware Masked Pretraining and Phase-Event Gated Memory for Echocardiographic Video Segmentation VIDEO SEGMENTATION

- Paper: [2612.40909](https://arxiv.org/abs/2612.40909v1)
- Authors: Xiyuan Wang, Xinran Chen, Junkai Liu, Hang Yang, Chuan chen, Feng Yin
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Echocardiographic video segmentation is essential for cardiac functional assessment but remains challenging under degraded image quality and limited temporal supervision. Cardiac deformation requires timely adaptation to changing anatomy, whereas speckle noise and boundary dropout can make current observations unreliable. This creates a tension between retaining useful historical information and incorporating new anatomical evidence. We propose CardioPEGM, a framework that couples deformation-sensitive representation learning with event-guided recurrent memory. The Echocardiographic Contrastive Temporal Masked Autoencoder (ECTMAE) pretrains a frame-wise 2D encoder through motion-aware tube masking guided by end-diastolic (ED) and end-systolic (ES) frame differences, masked reconstruction, and forward--reverse temporal contrastive learning. Phase-Event Gated Memory (PEGM) then extracts positive and negative feature-change events from normalized adjacent-frame representations to guide selective memory writing. The spatial distribution of these events reweights the contribution of object-aware features, while their aggregate response regulates the input gate of a stabilized mLSTM matrix memory. Together, these components connect local temporal changes with the spatial contribution and overall strength of memory updates, integrating current evidence with historical representations without requiring dense motion estimation. CardioPEGM achieves 94.76\% Dice and 2.94\,mm HD95 on CAMUS, and 93.48\% Dice and 2.77\,pixel HD95 on EchoNet-Dynamic.

## Summary (pipeline, original wording)

_No summary generated._
