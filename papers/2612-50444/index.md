# Accurate imputations can yield biased statistical estimates

- Paper: [2612.50444](https://arxiv.org/abs/2612.50444v1)
- Authors: Roy Seo, Minseo Kim, Eun-Sol Kim, for the Alzheimer's Disease Neuroimaging Initiative
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Imputation is often evaluated through pointwise reconstruction error, although scientific inference depends on statistical properties of completed data. We benchmarked seven methods using 116,381 neuropsychological assessment visits across four datasets and 36 missingness settings. ReMasker achieved the lowest mean squared error in 34 settings, whereas a conditional diffusion model achieved the lowest continuous ranked probability score and feature-wise Wasserstein distance in all 36. The methods induced different distortions in diagnostic-group effect sizes and in the proportion of assessment visits with scores below cognitive screening cutoffs. Averaging five diffusion-generated imputations before calculating effect sizes improved pointwise reconstruction but reversed the direction of median effect-size bias relative to averaging effect sizes calculated separately in all 15 diagnostic comparisons at both 50% and 75% missingness. Our findings show that the statistical consequences of generative imputation depend on both the evaluation objective and the order of aggregation and analysis. Benchmarks should assess downstream statistical fidelity alongside reconstruction and distributional fidelity.

## Summary (pipeline, original wording)

_No summary generated._
