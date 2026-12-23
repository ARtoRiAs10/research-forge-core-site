# Procedural Small-Body Generation and Camera-Driven Image Modeling

- Paper: [2612.37317](https://arxiv.org/abs/2612.37317v1)
- Authors: Umberto Mondini, Paolo Panicucci, Oscar Fuentes-Muñoz, Francesco Topputo
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Small-body missions rely on their cameras for both science and navigation. Images may be used to reconstruct the shape of the target, count its boulders, map its albedo, and estimate the position of the spacecraft. Before arrival, however, most characteristics of the target are unknown. Ground-based observations may constrain its spin state, a coarse shape, and its spectral type, but cannot resolve its surface. The unknown characteristics cannot be transferred from visited bodies either, since these differ widely in shape, composition, and surface. Image-processing algorithms must therefore be designed and tested before the surface is known. This work proposes a methodology to generate synthetic images for validating these algorithms. Unlike real images, they come with an exact ground truth, so the errors that would remain unknown in flight can be measured. The methodology starts from the coarse shape model of the target and adds the surface detail it lacks. This detail is consistent with observations of the target and its analogs. The surface is refined down to the finest scale resolved at closest approach, so that the scene contains all the detail the camera can record while remaining light enough to build and render. Images are then rendered with physically based models of the surface reflectance and the camera. The procedural surface can be rebuilt many times, spanning the uncertain parameters. The methodology is applied to the binary asteroid (65803) Didymos and Dimorphos and to (99942) Apophis, as observed by the Hera Milani and RAMSES Farinella CubeSats, respectively.

## Summary (pipeline, original wording)

_No summary generated._
