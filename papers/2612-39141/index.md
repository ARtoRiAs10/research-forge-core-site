# TECU-Net: Target-Time Event Conditioning and Color Unmixing for Intra-Exposure Image Reconstruction

- Paper: [2612.39141](https://arxiv.org/abs/2612.39141v1)
- Authors: Xingzhen Song, Chun Xie, Qingyu Wang, Kaihang Zhang, Masato Tsukada
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Event-based intra-exposure image reconstruction aims to recover sharp RGB images at arbitrary times within the exposure interval from a single motion-blurred RGB image and its corresponding event stream. Existing methods use temporal information from events to model motion during exposure, but aggregating event features across time can obscure the spatial displacements between each temporal bin and the target time. Color mixing can also persist near motion boundaries in the reconstructed frames. To address these issues, we propose the Target-Time Event Conditioning and Unmixing Network (TECU-Net), which incorporates target-time event conditioning and motion-guided color unmixing. TECU-Net aligns event features from each temporal bin to the target time and encodes the corresponding sampling offsets. Together, the aligned features and encoded offsets form a motion context that captures both the scene structure at the target time and how it moves throughout the exposure. This context guides spatial and local frequency-domain processing to address spatially varying motion blur. The color unmixing module uses the same motion context to adaptively sample colors from the blurred image and recombine them using signed weights to suppress unwanted color contributions. With 2.465 M parameters, TECU-Net achieves RGB PSNRs of 33.26 dB on GoPro and 35.18 dB on HighREV. Our code repository is available at https://github.com/shigureyoumei/TECU-Net.

## Summary (pipeline, original wording)

_No summary generated._
