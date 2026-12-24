# BevGAN: Generative Fisheye Cross-View Transformers

- Paper: [2612.39462](https://arxiv.org/abs/2612.39462v1)
- Authors: Rania Benaissa, Antonyo Musabini, Rachid Benmokhtar, Manikandan Bakthavatchalam, Xavier Perrotton
- Published: 2026-12-23 · Venue: 17th International Conference on Agents and Artificial Intelligence (ICAART 2025), Feb 2025, Porto, Portugal, pp. 153-163
- Citations: 2 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Current parking assistance and monitoring systems synthesize Bird Eye View (BEV) images to improve drivers visibility. These BEV images are created using a popular perspective transform called Inverse Perspective Mapping (IPM), which projects pixels of surround-view images captured by onboard fisheye cameras onto a flat plane. However, IPM faces challenges in accurately representing objects with varying heights and seamlessly stitching together the projected surround-views due to its reliance on rigid geometric transformations. To address these limitations, we present BevGAN, a novel geometry-guided Conditional Generative Adversarial Networks (cGANs) model that combines multi-scale discriminators along with a transformers-based generator that leverages fisheye cameras calibration and attention-mechanisms to implicitly model geometrical transformations between the views. Experimental results demonstrate that BevGAN outperforms IPM and state-of-the-art cross-view image generation methods in terms of image fidelity and quality. Compared to IPM, we report an improvement of +6.2db on PSNR and +170% on MS-SSIM when evaluated on a synthetic dataset depicting both parking and driving scenarios. Furthermore, the generalization ability of BevGAN on real-world fisheye images is also demonstrated through zero-shot inference.

## Summary (pipeline, original wording)

_No summary generated._
