# PHINN-2: Topology-Conditioned Probabilistic Forecasting of Geomagnetic Storm Recovery in Hourly Dst

- Paper: [2612.45236](https://arxiv.org/abs/2612.45236v1)
- Authors: Jayabrata Bhaduri, Emre Yusuf, Soham Santra
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Probabilistic forecasts of the geomagnetic Dst index are most valuable during intense storms, which are rare and poorly represented in training data. We present PHINN-2, a generative forecaster that conditions a flow-matching network on two summaries of a storm: its severity s (the negated Dst minimum), drawn from a generalized Pareto model fitted to the 1957-2025 storm record, and an event skeleton K, the set of persistent troughs in the 0-dimensional sublevel-set persistence diagram of the storm segment. The flow uses a Student-t base distribution, generalized-Pareto-tailed marginals and a severity-equivariant scaling that lets it reach depths beyond the training record. A verifier redraws paths whose persistence diagram lies far from the requested skeleton in bottleneck distance. Given 85 hours of observed Dst, PHINN-2 issues 1,000-member ensembles for the following 168 hours. We evaluated it on five storms withheld from all fitting, with an exclusion zone of 35 days around each, using models trained and frozen before any held-out forecast was made. Removing the skeleton raised the threshold-weighted CRPS at -100 nT by 0.95 nT (95% block-bootstrap interval 0.21 to 1.88), and the difference had the same sign in all three training seeds; at -250 nT the reduction was 0.13 nT with an interval that included zero. PHINN-2 covered all five observed minima within its 10-90% range and achieved a threshold-weighted CRPS 13.1 nT lower than zero-shot TimesFM 3.0 (95% interval 9.4 to 16.3). The severity model, refitted on 1957-1999 only, was not rejected on the 2000-2025 storms.

## Summary (pipeline, original wording)

_No summary generated._
