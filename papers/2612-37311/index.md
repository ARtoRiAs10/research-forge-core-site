# Invalid Depth Is Not Missing Depth

- Paper: [2612.37311](https://arxiv.org/abs/2612.37311v1)
- Authors: Yucheng Xiao, Tinghe Zhang, Haojia Xiang, Shilei Chen, Jiaxing Li, Jiaheng Chen
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A missing depth measurement is not a measurement of zero. Common RGB-D pipelines for unseen object instance segmentation encode invalid pixels as XYZ=(0,0,0), placing them at the optical centre. On OCID and OSD, 11-24% of pixels lack depth, whereas the synthetic training data are complete. Controlled interventions within frozen checkpoints show that invalid-depth handling can confound robustness comparisons. In UCN with validity filtering disabled, removing just 0.5% of valid pixels independently reduces Object-F to zero. The same fraction of structured removal costs about one point. We characterize this discrepancy and construct a corruption protocol that samples the shapes and locations of observed missing regions. We then test a training-free intervention, ProxFill, which copies the XYZ triplet of the nearest valid pixel only within a distance threshold. With the radius fixed on a disjoint development split, it improves Object-F and Boundary-F by 2.77 and 6.93 points on native OSD inputs with UCN+, and by 6.04 and 15.11 points with MSMFormer. Permuting the same vectors among the filled pixels largely removes the benefit under corruption. Paired controls separate the effect on predictions from changes to depth-validity filtering. Gains persist when both corruption-generator components exclude the target collections and on a real time-of-flight object test across five inference seeds. These results identify local image-geometry correspondence as a factor in the measured robustness of the evaluated pipelines.

## Summary (pipeline, original wording)

_No summary generated._
