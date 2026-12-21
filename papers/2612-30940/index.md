# Simple Baselines for Action Recognition Under Visual Detail Loss: Training, Capacity, and Fusion

- Paper: [2612.30940](https://arxiv.org/abs/2612.30940v1)
- Authors: Md Ashik Khan, Sawrav Das, Jungpil Shin, Abu Saleh Musa Miah
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Action recognition models evaluated on clean video may fail when downsampling, blur, or compression removes visual detail. Architectures proposed to address this are usually also trained on different data, so their reported robustness cannot be credited to the architecture alone. This study holds the training distribution fixed and asks what remains. Frozen ResNet-50, CLIP, Temporal Shift Module (TSM), and VideoMAE features are first compared on UCF101, HMDB51, and Tiny-VIRAT-v2 across nine quality conditions. No representation wins everywhere: CLIP overtakes VideoMAE under severe pixelation despite scoring lower on clean video, so clean accuracy does not predict degraded accuracy. Seven classification heads are then evaluated under a common mixed-quality protocol, including parameter-matched baselines and targeted ablations of the quality token and consistency loss. The largest observed increase accompanies mixed-quality supervision: VideoMAE reaches 44.94% on UCF101 Pixel32, compared with 8.04% for the raw-trained adapter, and a parameter-matched head reaches 51.36%. Concatenating CLIP and VideoMAE features in a two-layer multilayer perceptron (MLP) reaches 64.63%, while Q-DRIFT, a parameter-matched quality-conditioned transformer, reaches 61.12%. Removing its quality token or its consistency loss produces no consistent reduction. On Tiny-VIRAT-v2 the fusion advantage disappears altogether, with the same MLP reaching 44.74% macro-F1 against 44.47% for the parameter-matched VideoMAE head. Architectural gains under visual degradation should therefore be established against parameter-matched baselines trained under the same protocol.

## Summary (pipeline, original wording)

_No summary generated._
