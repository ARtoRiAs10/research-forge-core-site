# Agreement Is Not Enough: Model-Refined Segmentation Benchmarks Can Favor the Refiner's Family

- Paper: [2612.50800](https://arxiv.org/abs/2612.50800v1)
- Authors: Lian Duan, Shuchen Dong, Jingwei Duan
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Foundation models increasingly refine the labels of vision benchmarks. Because the refined labels agree better with careful human annotation, changes in model rankings are interpreted as corrections. We show that this inference can fail: a benchmark can move closer to careful annotation and still favor the family of the model that refined it. COCO has been repaired twice, by annotators (Sama-COCO) and with SAM (COCO-ReM), and both repairs bring its masks closer to the independently drawn masks of LVIS. Only the human repair also brings the model rankings closer. The repair with SAM eliminates all 12 ranking reversals of the original labels relative to LVIS but introduces 13 others, all in favor of SAM's relatives. With identical predictions, these models trail COCO-trained detectors by 2.8 AP on average under LVIS but lead by 1.7 AP under COCO-ReM. Pixels that the refined masks leave out, mostly in holes, at occluders and along object outlines, account for 92% of this shift. When another model refines the same labels, its own relatives gain the most. Networks without SAM weights acquire the advantage by training on SAM-refined masks, and less than half of their gain under COCO-ReM remains under LVIS. A benchmark rewards models that share its annotation convention, and refining its labels with a model can transfer this advantage from one family to another rather than remove it. Refined benchmarks should therefore name their tool, and comparisons that involve its relatives should be confirmed on independent labels.

## Summary (pipeline, original wording)

_No summary generated._
