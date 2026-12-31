# Image Generation Is Not Pixel Reconstruction

- Paper: [2612.49053](https://arxiv.org/abs/2612.49053v1)
- Authors: Kam Woh Ng, Zhong Ken Hew, Chee Seng Chan
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Most latent image generators model representations learned for pixel reconstruction, preserving image-specific fine details. Yet image generation is not pixel reconstruction, as many realizations of these details remain plausible once global scene structure is established. Leaving fine details unspecified allows a generative prior to operate on a coarser representation, reducing the number of tokens processed at each sampling step. How much spatial structure should a prior supply for a stochastic decoder to render diverse, scene-consistent images in one forward pass? Guided by the principle generate the scene, then render the details, we introduce GiR (Generative image Rendering), which leverages a single frozen visual encoder in two complementary roles. Its global token and average-pooled final features define a compact scene state modeled by an independently trained State Prior via Flow Matching. Its unpooled intermediate features supervise a one-pass stochastic Generative Renderer through a feature-space Energy Score, encouraging diverse realizations from a single reference photograph per state. On ImageNet-256, finer spatial grids improve rendering FID on encoded states, yet a coarse 4 * 4 grid achieves the best end-to-end generation FID among the grids tested. This finding suggests that a generative prior can benefit from leaving fine details to the renderer. With this compact representation, GiR-B achieves 2.31 FID using approximately one-fifth the FLOPs of an SD-VAE decoding pass alone. With the State Prior frozen, four epochs of renderer fine-tuning yield 2.02 FID on ImageNet-512. Project page: https://kamwoh.github.io/gir

## Summary (pipeline, original wording)

_No summary generated._
