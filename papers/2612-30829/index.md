# Score Learning for Riemannian Diffusion Models via Malliavin Calculus

- Paper: [2612.30829](https://arxiv.org/abs/2612.30829v1)
- Authors: Yusuke Morimoto
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Riemannian diffusion models extend Euclidean diffusion models to manifolds. This allows us to generate samples that respect the geometry and symmetries of the data. These models learn the score, defined as the logarithmic gradient of the marginal density of the forward process. Denoising score matching uses the logarithmic gradient of the transition density as a training target. However, transition densities on manifolds are generally unavailable in closed form, so these targets are difficult to compute. We formulate a Bismut-type score representation on Riemannian manifolds using Malliavin calculus and use it to construct training targets. We give a general algorithm for computing targets for a geodesic random walk (GRW) using automatic differentiation (AutoDiff). Under suitable assumptions, we show that their conditional expectation equals the score of the GRW distribution. Finally, we evaluate the method numerically on the sphere $S^2$, the rotation group $SO(3)$, and the manifold of symmetric positive definite matrices $\mathrm{SPD}(r)$.

## Summary (pipeline, original wording)

_No summary generated._
