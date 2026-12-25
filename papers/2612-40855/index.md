# Beyond the Blue: Learning a Shared Underwater Prior for Semantic Segmentation

- Paper: [2612.40855](https://arxiv.org/abs/2612.40855v1)
- Authors: Yibo Zhang, Haiquan Wang, Hanyang Xia, Jingwen Zhao, Fan Zhou
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Color casts and reduced local contrast in underwater images obscure object boundaries, making accurate semantic segmentation challenging. In encoder-decoder networks, subtle color and contrast cues may diminish during downsampling, limiting their availability across decoder scales. We propose AquaPrior, which learns a shared, full-resolution underwater prior from global color statistics and local contrast using only segmentation masks for supervision. Computed once from the input image, the prior guides local depthwise filtering and entropy-routed self-attention across four decoder stages to refine spatial details and aggregate global context. On SUIM, adding AquaPrior improves the mean intersection over union (mIoU) and boundary F1 (BF1) of H$^2$SA-Net by 5.04 and 7.14 percentage points, respectively, and improves BF1 by 3.88 points on semantic masks derived from USIS10K. Across four backbones -- including UWT-Net (64.92% mIoU at 62 FPS with 0.66% extra parameters) and an ImageNet-pretrained ResNet-50 U-Net (66.67% mIoU) -- AquaPrior consistently improves both region and boundary accuracy.

## Summary (pipeline, original wording)

_No summary generated._
