# The Impact of Performance Variability on Neural Network Evaluation and its Implications for Model Design

- Paper: [2612.38964](https://arxiv.org/abs/2612.38964v1)
- Authors: Enrique Heredia-Aguado, Alejandro Rujano, Mónica Ballesta, David Valiente, Arturo Gil
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Randomness in neural network training, arising from initialization, data shuffling and stochastic optimization, leads to considerable variability in performance across runs. This study quantifies what that variability costs when design decisions rest on single runs. Drawing on measurement theory, it treats model evaluation as a process subject to uncertainty, where characterizing the distribution of outcomes is as important as reporting point estimates. More than 12,000 training runs are analyzed, in image classification (MNIST) and object detection with YOLOv8 (KAIST and LLVIP multispectral datasets), with Monte Carlo and Bootstrap simulations, analyses of variance and reliability analyses. Results show that: (1) sequential ablation studies based on single runs missed the best configuration in 33% to 56% of the simulated cases, depending on the starting point; (2) the consistency of each seed across conditions is near zero, so sharing seeds between conditions hardly makes their comparison more precise; (3) overlapping performance distributions can lead to model misranking with probabilities of up to 31% in the examples shown; and (4) when the same seeds are re-trained on different GPU architectures and software stacks, distribution-level statistics such as the 90th percentile are reproduced within 0.07 accuracy points, whereas single runs are not. These findings support experimental protocols that reduce threats to conclusion validity: repeated runs, controlled variables, statistical characterization and transparent reporting of variance. The 90th percentile of repeated runs, which does not grow with their number, is proposed as the reference for comparisons, together with practical guidelines and a reporting checklist.

## Summary (pipeline, original wording)

_No summary generated._
