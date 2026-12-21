# Automatic Die Studies Benchmark

- Paper: [2612.30691](https://arxiv.org/abs/2612.30691v1)
- Authors: Hervé Le Borgne, Héloïse Aumaître, Clément Cornet, Julien Olivier, Romaric Besançon, Thomas Faucher
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #9 · Score: 0.3428
- Topics: Computer Vision, Evaluation & Benchmarks, Systems & Efficiency

## Abstract

In the domain of numismatics and ancient economy, die studies are the best way to understand the mint outputs and therefore the relation of coinage to Politics and History. For large series, it is humanly impossible, thus motivating to do it automatically, in particular with computer vision approaches. Several such approaches exist but each is evaluated on different data, that is most of the time kept private, making hard to compare them. We thus release several sets of coin images, with the corresponding ground truth (manual die studies), and a set of programs to easily estimate the performances of the automatic approaches and analyze their errors. The five datasets are based on two collections which manual die studies have been conducted and constitute the ground truth for the automatic performance estimation. We thus provide five datasets and ground truth to estimate the performance of an automatic approach, that vary in terms of size, difficulty and image resolution. We propose to report five metrics to estimate the performances. Beyond the classical Precision and Recall, we selected three metrics of the Clustering literature which are complementary and avoid some known biases in such a context. We evaluate a baseline approach on these datasets and report the performance, as well as detail on the hardware used to conduct the experiments and the duration of the experiments.

## Summary (pipeline, original wording)

- **Problem:** In the domain of numismatics and ancient economy, die studies are the best way to understand the mint outputs and therefore the relation of coinage to Politics and History.
- **Method:** We propose to report five metrics to estimate the performances.
- **Key result:** We evaluate a baseline approach on these datasets and report the performance, as well as detail on the hardware used to conduct the experiments and the duration of the experiments.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30691v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We thus release several sets of coin images, with the corresponding ground truth (manual die studies), and a set of programs to easily estimate the performances of the automatic approaches and analyze their errors.; We thus provide five datasets and ground truth to estimate the performance of an automatic approach, that vary in terms of size, difficulty and image resolution.; We propose to report five metrics to estimate the performances.; Beyond the classical Precision and Recall, we selected three metrics of the Clustering literature which are complementary and avoid some known biases in such a context.; We evaluate a baseline approach on these datasets and report the performance, as well as detail on the hardware used to conduct the experiments and the duration of the experiments.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
