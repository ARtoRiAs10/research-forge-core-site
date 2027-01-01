# Forgedit-XL: Selective Cross-Attention Forgetting from Noised Latents for Text-Guided Image Editing

- Paper: [2612.50970](https://arxiv.org/abs/2612.50970v1)
- Authors: Shansi Han, Richard Qi, Chongji Chang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Text-guided image editing requires modifying an input image according to complex textual instructions while faithfully preserving unedited regions and subject identity. In this paper, we present \textbf{Forgedit-XL}, a unified diffusion editing framework built on Stable Diffusion XL (SDXL) that resolves the tension between reconstruction fidelity and editability. Rather than fine-tuning the full denoising backbone or sampling from uninformative Gaussian noise, Forgedit-XL learns lightweight reference cross-attention projections across all cross-attention layers of a frozen SDXL UNet, then applies selective cross-attention forgetting at inference by pruning deep intermediate blocks while retaining asymmetric weights across shallow encoder and decoder layers. During reverse diffusion, trajectories are initialized from a noised latent of the source image to anchor spatial layout and steered via per-token vector interpolation between source and target text embeddings. Comprehensive evaluations on TEdBench demonstrate that Forgedit-XL delivers faithful identity retention, precise prompt adherence across various image editing tasks.

## Summary (pipeline, original wording)

_No summary generated._
