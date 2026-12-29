# Reason, Complete, Verify: A Feedback-Driven Agent for One-to-Many Point Cloud Completion

- Paper: [2612.44773](https://arxiv.org/abs/2612.44773v1)
- Authors: Guangshun Wei, Hong Yan, Long Ma, Yuanfeng Zhou
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A partial point cloud may admit several completions that differ in the shape of a missing part or even in object category. We present Reason, Complete, Verify (RCV), an agent that infers these alternatives from a single scan. For each hypothesis, RCV describes how the missing parts attach to the observed surface and synthesizes an image of the complete object. We fine-tune the sparse structure generator of TRELLIS.2 on point clouds, descriptions, and images. At each attachment site, the generator gives greater weight to the words describing the connection. The agent checks the same connection in the image and the mesh to decide whether to revise the hypothesis, edit the image, or adjust the 3D constraints. It retains verified candidates that differ in the missing region. On Redwood, RCV reduces mean Chamfer distance (CD) and approximate Earth Mover's distance (EMD) by 13.6% and 22.0% relative to SymmCompletion. On 120 ScanNet objects, it ranks first in mean unidirectional CD and second in mean unidirectional Hausdorff distance. On Omni-Comp, RCV achieves the lowest mean CD and EMD under all three missing patterns. Geometric revisions reduce mean CD for 28 of the 30 objects.

## Summary (pipeline, original wording)

_No summary generated._
