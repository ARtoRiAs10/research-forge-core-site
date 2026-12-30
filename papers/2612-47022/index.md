# SnapBack: Sharp Object Boundaries without Retraining the Depth Model

- Paper: [2612.47022](https://arxiv.org/abs/2612.47022v1)
- Authors: Donghun Ryu, Seokhyun Kim, Minhyeok Lee
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Predicted depth maps are often blurred at object boundaries, especially at the low resolution common in multi-view models and robotics. In 3D, the pixels there float between an object and its background. Designing a model for sharp boundaries helps only that model, and existing refiners mainly address single-image models. We observe that a blurred map often still contains the depths of both surfaces, while the image shows the boundary. What remains is to decide to which surface each pixel belongs, and this decision is the same for every depth model. We propose SnapBack, a network that learns this decision. From an image and its depth map, it produces a sharper, higher-resolution map without retraining the model. SnapBack sharpens the depth of single-image, multi-view and video models, including unseen ones. It places more boundary pixels on the correct surface and on average outperforms recent refiners. A multi-view model with SnapBack is sharper and on average more accurate on low-resolution video than a model designed for sharp video depth, at less than half the size.

## Summary (pipeline, original wording)

_No summary generated._
