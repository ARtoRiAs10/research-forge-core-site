# PearsonImage: Image Representation by Adaptive Generalized Fourier Expansion Splatting

- Paper: [2612.46725](https://arxiv.org/abs/2612.46725v1)
- Authors: Hanhai Zhou, Bing Zeng
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

An image splat's spatial envelope determines more than its footprint. Changing the envelope reweights each term in a local texture expansion and can make previously orthogonal modes highly correlated. We introduce PearsonImage, a form of Generalized Fourier Expansion Splatting that pairs a learned Pearson envelope with a sparse polynomial signal. For Beta, Gaussian, and Student-t profiles, we derive a closed-form Cartesian basis matched to the squared envelope. Within each splat, the rendered modes are orthogonal and have equal energy on the continuous plane. We allocate a fixed parameter budget among splats, spatial modes, and RGB channel groups by predicted error reduction per added scalar. A splat can directly activate an eighth-degree mode with one amplitude, skipping all 36 lower-degree modes, including the constant. Matching the basis improves mean PSNR over fixed Hermite expansions in all four settings by up to 1.79 dB. PearsonImage achieves state-of-the-art mean PSNR for image splatting at all 15 evaluated parameter budgets, surpassing GaussianImage++ by an average of 9.02 dB on Kodak and 8.97 dB on DIV2K.

## Summary (pipeline, original wording)

_No summary generated._
