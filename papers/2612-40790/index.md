# PC-LeanQR: Partially Collapsed Lean Gibbs Sampling for High-Dimensional Quantile Regression

- Paper: [2612.40790](https://arxiv.org/abs/2612.40790v1)
- Authors: Jiahao Wu, Shanshan Qin, Archer Gong Zhang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Bayesian quantile regression provides a rigorous probabilistic framework to model quantile-specific predictor effects and quantify their uncertainty. In this article, we propose PC-LeanQR, a computationally efficient Bayesian method for high-dimensional quantile regression. The method integrates a continuous spike-and-slab prior with a partially collapsed thinned Gibbs sampler to achieve both computational scalability and estimation accuracy. The sampler targets a thinned joint posterior that retains the full precision block for active coefficients while permitting conditionally independent updates for inactive ones. Meanwhile, it explores alternative active sets by sequentially updating each inclusion indicator alongside its corresponding coefficient. Under regularity conditions, we establish model selection consistency within the hierarchical Bayesian framework. Extensive simulations demonstrate that PC-LeanQR outperforms both Bayesian and frequentist penalized competitors in parameter estimation and prediction. Furthermore, compared to other MCMC methods, it achieves greater sampling efficiency and produces the narrowest credible intervals. Finally, an application to rat eye TRIM32 data confirms its predictive performance at extreme quantiles and its ability to identify predictors whose importance differs across quantile levels. The \texttt{R} code that implements our method is available on GitHub at \href{https://github.com/jhwu9603-sketch/PC-LeanQR}{\texttt{PC-LeanQR}}.

## Summary (pipeline, original wording)

_No summary generated._
