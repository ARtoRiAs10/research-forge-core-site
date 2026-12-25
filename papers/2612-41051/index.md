# Mamba-oil: A Compact State-Space Network with Physical Priors for Oil Spill Segmentation in SAR Imagery

- Paper: [2612.41051](https://arxiv.org/abs/2612.41051v1)
- Authors: Artem Vrenev, Artem Malyshko, Anton Kanev
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Oil spill detection in synthetic aperture radar (SAR) imagery is hindered by a long-tailed class distribution and the systematic confusion of oil slicks with look-alike phenomena. Convolutional networks have limited receptive fields, whereas transformer- and state-space model (SSM)-based methods gain global context at the cost of large parameter budgets. We propose Mamba-oil, a hybrid network that augments a compact visual state-space (VSS) encoder with three priors: a local-variance input channel, a Haar low-frequency bottleneck branch, and prototype-based attention for the oil class. An asymmetric ConvSSM decoder with boundary-aware fusion and attention-gated skip connections restores spatial detail. The network is trained from scratch with a phase-scheduled composite loss designed to improve intersection over union (IoU). On the five-class Oil Spill Detection (M4D) benchmark, Mamba-oil achieves a mean intersection over union (mIoU) of 0.7251 and a look-alike IoU of 0.6123, outperforming the SSM-based OSDMamba by 2.26 and 13.66 percentage points, respectively, with 2.5 times fewer parameters (43.3 M vs. 110 M). Ablation studies quantify the contribution of each component. On the binary Deep-SAR Oil Spill (SOS) benchmark, it is the best of the methods compared under a common protocol on Sentinel-1 and ranks third on PALSAR. Explicit physical priors thus offer an efficient alternative to scaling model capacity.

## Summary (pipeline, original wording)

_No summary generated._
