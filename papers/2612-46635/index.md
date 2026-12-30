# TempusRADAR: Exploiting Multi-View Complementarity by Inferring Target-Forecast Geometry for Time Series Forecasting

- Paper: [2612.46635](https://arxiv.org/abs/2612.46635v1)
- Authors: Lin Zhang, Qing Li, Jingmei Zhao, Rui Cheng
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multivariate time series in web-scale systems exhibit diverse temporal patterns, motivating the use of complementary structural views for forecasting. However, existing methods typically aggregate view-specific forecasts through predefined rules, such as selection, convex weighting, or residual correction, each favoring particular target-forecast configurations. In multi-view forecasting, the target may lie near, between, or beyond these forecasts, so a prescribed aggregation behavior can limit how multi-view diversity translates into forecasting gains. We characterize target-forecast geometry to formalize these diverse configurations and propose TempusRADAR, a framework that explicitly infers this geometry for adaptive aggregation of multi-view forecasts. TempusRADAR preserves position-aligned macro and dynamic responses as heterogeneous evidence to estimate a conditional target distribution. Geometry-guided supervision directs probability mass toward the target's relative region, and the final forecast is obtained through an expectation-based readout. Experiments across seven benchmarks demonstrate strong forecasting performance, while ablations and controlled analyses validate the proposed framework's effectiveness in exploiting multi-view complementarity.

## Summary (pipeline, original wording)

_No summary generated._
