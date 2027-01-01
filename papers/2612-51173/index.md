# Low-count Whole-body PET Denoising with a Residual-scaled Diffusion Bridge (ReSPET)

- Paper: [2612.51173](https://arxiv.org/abs/2612.51173v1)
- Authors: Zibing Wang, Mojtaba Safari, Shansong Wang, Mingzhe Hu, Xiaofeng Yang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Objective: Low-count positron emission tomography (PET) reduces radiation dose or scan time but degrades image quality and quantification. Many diffusion-based denoisers start sampling from pure Gaussian noise and use the low-count image only as a conditioning input. ReSPET is a residual-scaled diffusion bridge for recovering full-count whole-body PET images: sampling starts from the low-count image itself, and the injected noise is scaled by the pixel-wise residual between the low-count and full-count images, a heuristic proxy for spatially varying degradation. Approach: ReSPET learns the conditional distribution of the full-count image given the low-count image, and sampling starts from the low-count image. We used whole-body $^{18}$F-FDG PET scans of 961 patients from the Ultra-low Dose PET (UDPET) challenge, acquired on two total-body scanners (Quadra and uExplorer). Low-count images (five levels, 1%-25% of full count) were generated from the same acquisition. We trained one 2D coronal model per count level, with patient-level splitting and 177 test patients. ReSPET was compared with U-Net, SwinIR, CycleGAN and the generalized Ornstein-Uhlenbeck bridge (GOUB) using patient-level peak signal-to-noise ratio (PSNR), structural similarity index (SSIM) and normalized mean absolute error (NMAE). Main results: ReSPET achieved the best PSNR, SSIM and NMAE at every count level. At 1%, its PSNR and SSIM were 1.72 dB and 0.019 higher than the strongest baseline (SwinIR), and NMAE was about 24% lower. Margins shrank at higher counts; at 25%, the PSNR difference from U-Net (0.02 dB) was not statistically significant. Significance: ReSPET improved fidelity, mainly at very low counts, with few sampling steps. Quantitative accuracy and lesion detectability were not assessed and need further evaluation before clinical use.

## Summary (pipeline, original wording)

_No summary generated._
