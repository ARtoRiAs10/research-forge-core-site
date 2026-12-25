# ARTIST: Acceleration-Regularized Trajectories for Joint Motion Deblurring and One-Step Generative Space-Time Video Super-Resolution

- Paper: [2612.41152](https://arxiv.org/abs/2612.41152v1)
- Authors: Alessio Spagnoletti, Yanhao Li, Pablo Arias, Gabriele Facciolo, Marcelo Pereyra, Andrés Almansa
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Videos recorded at a low frame rate with long exposures are often motion-blurred, temporally aliased and of poor spatial resolution. Recovering a sharp video from such observations is severely ill-posed: it requires jointly deblurring and super-resolving them to a higher frame rate and pixel resolution. We propose ARTIST, the first one-step generative model for joint motion deblurring and space-time video super-resolution. We first analyze the temporal problem with variational models. Total-variation regularization favors objects that jump or vanish between frames. Penalizing the curvature of space-time isosurfaces restores continuous motion, but only when objects move less than their own size between frames, a limit we trace to the discretization of the curvature. Regularizing the acceleration of explicit trajectories removes this limit. We parameterize these trajectories with forward and backward optical flows coupled by a consistency term, yielding a regularizer that needs no training beyond an off-the-shelf optical-flow estimator, outperforms all variational priors by a large margin, and adapts to any exposure and frame-rate factor. Building on this regularizer, ARTIST solves the temporal problem on the low-resolution grid, where the observations constrain the video most, and restores spatial detail with a one-step video diffusion transformer adapted to the task by LoRA fine-tuning. It sets the state of the art for joint $\times4$ and $\times8$ space-time super-resolution, generalizes to temporal factors unseen in training, and converts real blurry videos into sharp 4K footage at four times the original frame rate.

## Summary (pipeline, original wording)

_No summary generated._
