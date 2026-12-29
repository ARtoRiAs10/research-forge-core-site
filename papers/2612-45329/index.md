# Low-Data Visual Adaptation with Strong Full Fine-Tuning and Ensembling Baselines

- Paper: [2612.45329](https://arxiv.org/abs/2612.45329v1)
- Authors: Hadi Alsibassi, Nawaf Ahmed, Hassan Ismail
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vision foundation models adapted using parameter-efficient fine-tuning (PEFT) have been reported to outperform conventional full fine-tuning (FFT) baselines on low-data benchmarks such as VTAB-1K. This has been attributed to overfitting caused by tuning all parameters of a model on limited data, a problem thought to be avoided by PEFT's restriction on trainable parameters acting as an implicit regularizer. We revise the VTAB-1K FFT baselines of four published pipelines. Without restricting trainable parameters, our revisions overturn the method rankings in two pipelines and reduce PEFT's advantage from as much as 8.6 points to at most 1.3 points in the other two. Using our revised FFT baselines, we revisit ensembling and report ensembles spanning a range of inference budgets. By ensembling a single revised FFT baseline with small task-specific networks trained from scratch, we achieve a state-of-the-art mean accuracy with at most 2.8{\%} additional inference FLOPs per task. We recommend that future VTAB-1K comparisons use these revised FFT baselines in place of the originals, and offer our ensemble results as a reference point for methods aiming to improve complementarity or reduce inference and training cost.

## Summary (pipeline, original wording)

_No summary generated._
