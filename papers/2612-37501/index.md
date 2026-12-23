# Sequential Data Assimilation using Rolling Diffusion Models with Editable History

- Paper: [2612.37501](https://arxiv.org/abs/2612.37501v1)
- Authors: Weibin Chen, Taos Transue, Bohan Chen, Hong Zhang, Bao Wang, So Takao
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Data assimilation (DA) combines dynamical models with observations to estimate the hidden states of complex systems. Classical methods such as the ensemble Kalman filter struggle under highly non-Gaussian dynamics, while existing diffusion-based approaches are either fixed-window smoothers or bias-prone online filters. We introduce Rolling Diffusion Data Assimilation (RDA), which uses rolling diffusion models for forecasting, and assimilating data sequentially by guiding the denoising process with observations. Additionally, we propose a new rolling diffusion architecture with editable history blocks that can revise past frames as new observations arrive. For an idealized version with exact conditional denoising, our analysis identifies the limiting window posterior and bounds its discrepancy from the full filtering distribution under strong mixing. Across a range of nonlinear dynamical systems, from low-dimensional chaotic dynamics to high-dimensional geophysical settings, RDA matches or outperforms both classical and ML-based filtering methods, especially under sparse and nonlinear observations. Code is available at https://github.com/totony4real/RDA.

## Summary (pipeline, original wording)

_No summary generated._
