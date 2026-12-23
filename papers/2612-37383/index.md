# Self-Authenticating Diffusion Watermarking for Provenance Verification and Tamper Localization

- Paper: [2612.37383](https://arxiv.org/abs/2612.37383v1)
- Authors: Xiaoxi Kong, Jiajie Wu, Qi Chang, Bin Li
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Diffusion watermarks enable robust provenance verification for AI-generated images. However, this desirable robustness can also create attribution ambiguity: a maliciously edited image may remain linked to its original source, causing provenance evidence to be mistaken for evidence of content integrity. A watermark payload is embedded by retaining or swapping pairs of initial latent values, preserving the latent value multiset and empirical marginal distribution. During decoding, inverted latent pairs are aggregated according to their signal margins to recover a provisional payload. Rather than using a separate localization watermark, we reuse the decoded payload to reconstruct an authenticated latent reference for the suspected image. Sign mismatches with this reference provide training-free tampering evidence, while the resulting tampering map suppresses corrupted latent pairs during a second decoding pass. Experiments on diffusion and flow matching generators demonstrate that our method improves watermark recovery with preserving generation quality, and additionally enables accurate tamper localization.

## Summary (pipeline, original wording)

_No summary generated._
