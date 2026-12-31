# FlashIn: Fast and Accurate Image Inversion for Real-time Image Editing

- Paper: [2612.48538](https://arxiv.org/abs/2612.48538v1)
- Authors: Guangzhi Wang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Given an image and a descriptive prompt, image inversion seeks an initial noise sample that reconstructs the image when denoised. Denoising the same noise with a modified prompt enables text-guided image editing. Many iterative inversion methods require numerous steps, increasing latency and allowing reconstruction errors to accumulate. We propose FlashIn, a learned inversion framework for real- time image editing with few-step generative models. Synthetic images provide known noise targets for training, but a network trained solely on these pairs can lose fine details on real images. FlashIn combines supervision in both noise and latent spaces with adversarial training that encourages reconstructed latents to follow the distribution of real image latents. The network can predict noise in one step or refine its prediction using previous reconstructions. With Flux.1-Schnell and four inversion steps, FlashIn takes 1.05 seconds on average for inversion and editing on a single GPU. On PIE-Bench, it achieves a background PSNR of 31.91 dB and an edited-region CLIP similarity of 23.9.

## Summary (pipeline, original wording)

_No summary generated._
