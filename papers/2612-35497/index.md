# GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors

- Paper: [2612.35497](https://arxiv.org/abs/2612.35497v1)
- Authors: Heming Zhu, Jianchun Chen, Daoye Wang, Xu Chen, Alexandros Lattas, Paulo Gotardo, Thabo Beeler, Christian Theobalt, Marc Habermann
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Creating photorealistic animatable avatars with natural clothing dynamics typically requires calibrated multi-view studio capture of the subject performing diverse motions, which severely limits their large-scale deployment.Recent generalizable avatar creation and monocular avatar capture methods reduce this cost, yet recovering detailed motion-dependent clothing deformations remains challenging, especially for loose garments and large movements. We present GenDynA, which learns a dynamic and animatable avatar from a static textured template reconstructed from rest-pose images, without additional subject-specific performance capture. Our key idea is to gather spatially and temporally consistent 4D performances of the target character across diverse motions, entirely from video-generation models. Given a template character in a rest pose, we combine a motion-driven video diffusion model with a view-interpolation video diffusion model to synthesize identity-preserving videos of diverse motions across many viewpoints with synchronized poses. Since the generated videos are not perfectly 3D-consistent, we register the template mesh to the generated performances using correspondence-guided coarse alignment and normal-based surface refinement to recover a spatially and temporally consistent surface. The tracked 4D human sequences then serve as supervision for our neural animatable avatar, which learns highly detailed motion-dependent geometry. Finally, we use a neural deferred renderer to synthesize photorealistic images of the tracked avatar. Experiments show that our method captures highly dynamic clothing, including challenging outfits such as dresses, and outperforms existing single-shot avatar creation baselines.

## Summary (pipeline, original wording)

_No summary generated._
