# Quantum Algorithms for Risk-Sensitive Bandits: Matching Upper and Lower Bounds for Quantum CVaR Estimation

- Paper: [2612.30689](https://arxiv.org/abs/2612.30689v1)
- Authors: Vidur Jannapureddy, Huan-Hsin Tseng
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multi-armed bandit algorithms decide which option to try next when each choice both yields an outcome and reveals information. Standard methods rank options by average reward, but finance, medicine, and safety-critical control care about lower-tail performance, average performance in the worst $α$ fraction of cases, formalized by the conditional value-at-risk. Quantum algorithms accelerate average-reward bandits, and risk-sensitive bandit theory is well developed classically, but the intersection has been empty. We give the first quantum algorithms for risk-sensitive bandits, with matching lower bounds. Our core primitive estimates conditional value-at-risk using quadratically fewer oracle queries than the analyzed classical sampling baseline, and an amplitude-aware refinement adds a further square-root advantage in the tail level by exploiting the fact that the estimated quantity is intrinsically small deep in the tail. Building on it we obtain best-arm identification that improves quadratically in the arm gap, a coherent variant whose query complexity matches our worst-case lower bound up to logarithmic factors, and regret with no polynomial gap dependence, with high probability and in expectation. Adversary-method lower bounds show the estimator is optimal in both parameters.

## Summary (pipeline, original wording)

_No summary generated._
