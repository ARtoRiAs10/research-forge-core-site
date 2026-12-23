# CoRE: Training-Free Failure Detection for Zero-Shot Vision-Language Models

- Paper: [2612.36964](https://arxiv.org/abs/2612.36964v1)
- Authors: Minjeong Kim, Sungyong Baik
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

When vision-language models (VLMs) are deployed in safety-critical applications, only correctly classified predictions can be safely acted upon. However, existing research has largely addressed prediction reliability through two separate problems, where out-of-distribution (OOD) detection determines whether an input falls outside the predefined label space, whereas misclassification detection identifies incorrectly classified in-distribution (ID) inputs. A failure-detection framework is therefore required to distinguish correctly classified ID inputs from both misclassified ID and OOD inputs. We propose CoRE (Collapse via Removal-induced Entropy), a training-free post-hoc score for failure detection with frozen CLIP models. CoRE exploits the observation that removing the top-1 class and renormalizing the remaining predictive distribution induces a larger entropy change for correctly classified inputs than for misclassified ID or OOD inputs, and computes this change over only the top-k candidate classes to suppress dilution from the long tail of low-ranked classes in large label spaces. The candidate set size is estimated offline from a subset of labeled ID training data and kept fixed during inference. As a post-hoc method requiring a single forward pass and no model training, CoRE achieves highly competitive failure detection performance on ImageNet-1k across both standard and OpenOOD benchmarks, reducing the average FPR95 by 6.12 and improving the average AUROC by 1.27 over the strongest baseline on the standard benchmark with ViT-B/16 at a temperature of 1.

## Summary (pipeline, original wording)

_No summary generated._
