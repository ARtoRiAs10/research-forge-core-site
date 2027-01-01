# Revisiting spherical SIFT

- Paper: [2612.50864](https://arxiv.org/abs/2612.50864v1)
- Authors: Kei Ishikawa
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Matching points between $360^\circ$ panoramas is the first step of 3D reconstruction from them. The convenient way is to run ordinary SIFT on the panorama, but near its top and bottom, where the image is stretched, almost all matches are lost once the camera tilts. Conventional spherical adaptations of SIFT are designed to avoid this, though we find experimentally that an established one still loses most of these matches. To address this gap, we conduct an ablation study and pinpoint the three steps that cause the loss: where the image is sampled, against which directions gradients are measured, and how the orientation of a keypoint is chosen. We then modify these steps following one geometric principle: describe each keypoint in its local tangent frame instead of global panorama coordinates. Our experiments demonstrate that spherical SIFT with the three modifications matches keypoints near the top and bottom of panoramic images almost as reliably as in the rest of the image, even when the camera is tilted. Thus, our work identifies three modifications that make the idea of spherical SIFT work across the whole panorama.

## Summary (pipeline, original wording)

_No summary generated._
