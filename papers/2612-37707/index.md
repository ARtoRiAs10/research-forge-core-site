# Out of View, Still in Motion: Dynamic Entity Re-entry in Video World Models

- Paper: [2612.37707](https://arxiv.org/abs/2612.37707v1)
- Authors: Yansong Zhu, Shaohao Rui, Xiaofeng Mao, Chaoyang Zhang, Weijie Ma
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent advances in video world models enable realistic and controllable simulation, yet long-horizon dynamic memory remains challenging when evolving entities leave the field of view and later return. Existing memory metrics can assign similar scores to distinct recovery failures. We introduce a phase-aware evaluation protocol that separately measures entity reappearance, identity consistency, and post-re-entry temporal stability. Using this protocol, we find that recovery failures persist even when the complete observation history remains accessible. Controlled experiments show that entity-region-weighted training strengthens identity recovery, while stochastic sampling correction improves temporal matching. Applying these interventions selectively requires entity localization during denoising, when intermediate predictions remain noisy latent representations. Obtaining regions through RGB-based segmentation would require intermediate decoding and additional segmentation calls. These findings motivate ReentryMem, a self-localized framework that identifies entity regions directly from noisy video latents through model-internal text cross-attention. The shared localization mechanism guides entity-weighted flow matching during training and localized overshooting with re-noising during inference, without additional memory modules or architectural modifications. Experiments on two video backbones demonstrate the effectiveness of this approach. On the main evaluation, ReentryMem improves subject consistency from 0.8204 to 0.8378 and temporal consistency match from 0.9154 to 0.9318 over the baseline. Under block-causal attention, temporal consistency match increases from 0.8506 to 0.9116. Qualitative results further illustrate applicability to multiple entities, scene interactions, and changing backgrounds.

## Summary (pipeline, original wording)

_No summary generated._
