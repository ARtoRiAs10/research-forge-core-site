# Training Variability as a Threat to Conclusion Validity: A Variance-Aware Evaluation Methodology Illustrated on the CPC18 Choice Prediction Benchmark

- Paper: [2612.38976](https://arxiv.org/abs/2612.38976v1)
- Authors: Enrique Heredia-Aguado, Alejandro Rujano, David Valiente, Arturo Gil, Luis Payá
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Training variability threatens the validity of single-run evaluation, model comparison and ablation conclusions. This study applies a variance-aware evaluation protocol, validated in previous work on computer-vision benchmarks, to the Choice Prediction Competition 2018. Six model families, including four neural networks, are evaluated with N = 800 shared-seed trials each, and a factorial design separates initialization, data-order and interaction variance. As in the previous study, a single-run six-model leaderboard is misranked 83% of the time, mostly within two nearly tied pairs, and a one-pass greedy search on the ablation grids reaches the best cell in 16 to 43% of searches. Beyond the previous study, data order carries 4 to 45% of the seed variance, depending on the model, and the sampling of the test problems contributes more uncertainty than the seed in all six models. A poor initialization can create heavy tails and hardware sensitivity with an almost unchanged median, and the proposed checks flag them. The threshold reached by the best 10% of trials (the 10th percentile of the error, P10, or the 90th for a higher-is-better metric) describes a realistic best result, accounts for the dispersion, unlike the mean, depends less than the best run on the number of trials, and generally moves across machines less than its sampling noise. It can be estimated from few trials, choosing the distribution family by where the metric lies within its bounds. Models are better ranked, ablations decided and replications compared on the distribution of results than on a single run.

## Summary (pipeline, original wording)

_No summary generated._
