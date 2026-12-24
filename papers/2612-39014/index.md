# Tapering Neural Networks with Temporally Aggregated First-Order Importance

- Paper: [2612.39014](https://arxiv.org/abs/2612.39014v1)
- Authors: Ida Åkerholm, Orcun Goksel
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In gradual pruning, the network architecture is compressed simultaneously while learning the network parameters. Importance scoring of the parameters to prune allows them to be compared, e.g., for ranking to cull a desired parameter set at a given pruning instance. In this paper, we propose Temporal Aggregation of Parameter Effects for Reduction (TAPER), which uses an effective first-order estimation of weight importance on lost network capacity while aggregating importance scores for statistical robustness of gradual pruning decisions to batch variations. TAPER is evaluated favorably against the state of the art in gradual pruning using established metrics on standard image-classification datasets, CIFAR and ImageNet. It performs well both for pruning simpler CNNs such as VGG and ResNet as well as more complex architectures such as ConvNeXt. Since network accuracy metrics compound major effects from training choices with pruning criteria, we also introduce Pruning Impact (PrIm) as a differential metric for assessing pruning criteria better isolated from cumulative training effects.

## Summary (pipeline, original wording)

_No summary generated._
