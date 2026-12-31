# Principled generative data assimilation through interacting particle sampling

- Paper: [2612.48399](https://arxiv.org/abs/2612.48399v1)
- Authors: Zhuo-Ran Liu, Baris Turan, Wolfgang Nowak, Heng Xiao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Predicting complex systems requires assimilating observations into physical simulations. However, with sparse observations, a single state estimate conceals its uncertainty. Such uncertainty is quantified in Bayesian data assimilation using a physical prior. In generative data assimilation, this prior comes from a pretrained diffusion model. Unfortunately, existing methods for conditioning such models often capture the posterior mean but not the full distribution; consequently, principled data assimilation that samples the full posterior remains elusive. To overcome this difficulty, we propose the generative interacting particle sampler (GenIPS), inspired by ensemble-variational assimilation. GenIPS first draws each particle towards observations via a Kalman update informed by the model's denoising uncertainty. These particles then interact through a shared ensemble covariance guiding Langevin sampling of the posterior. Across benchmarks, turbulence, weather and groundwater, GenIPS matches or surpasses competing methods in accuracy, with better-calibrated uncertainty overall. Such calibrated uncertainty can bring generative data assimilation closer to operational forecasting.

## Summary (pipeline, original wording)

_No summary generated._
