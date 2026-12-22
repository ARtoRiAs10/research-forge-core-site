# When Accuracy Misleads: Distribution Sensitivity and Metric Reliability in Training-Free Fact Verification

- Paper: [2612.35199](https://arxiv.org/abs/2612.35199v1)
- Authors: Van-Truong Le, Huy Tien Nguyen, Tung Le
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Training-free fact verification with frozen large language models (LLMs) is commonly evaluated using aggregate classification accuracy. However, class imbalance can reward prediction-prior shifts toward majority classes rather than genuine multi-class discrimination. We conduct an evaluation-robustness audit on AVeriTeC using paired claim-level predictions from seven prompting configurations and five-seed replications for selected configurations. Our analyses include class-balanced subsampling, controlled label distribution shifts, metric ranking reversal, claim-level prediction transitions, and error-overlap analysis. The apparent accuracy advantage of contrastive error prompting over neutral demonstrations attenuates under balanced subsampling. Across five exemplar seeds, its advantage decreases from 11.49 percentage points (pp) under the natural class distribution to 0.75 pp under uniform class priors and reverses to -1.73 pp under indeterminate-heavy priors. Raw accuracy exhibits weak and statistically inconclusive rank correlation with balanced accuracy across seven prompting configurations (Spearman rho = 0.250, p = 0.589). Header-only framing ranks first in 67.8% of paired bootstrap draws under balanced accuracy in the primary single-seed evaluation. These findings highlight the importance of distribution-aware evaluation protocols and class-balanced metrics when assessing training-free fact verification.

## Summary (pipeline, original wording)

_No summary generated._
