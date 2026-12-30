# Where does learning beat classical solvers on long-range interactions? An equal-accuracy frontier across seven cases

- Paper: [2612.46479](https://arxiv.org/abs/2612.46479v1)
- Authors: Denis Gueyffier
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Learned models of partial differential equations are often reported to be much faster than classical solvers, but against weak baselines. We ask where, at equal accuracy, a learned model of long-range interactions beats a classical solver that we first strengthened. We compare them over seven two-dimensional cases in radiative transfer, Helmholtz problems, multiple scattering and flows around groups of cylinders, at errors of 1 to 20%; all are timed on one CPU core under protocols frozen before measurement. Where the classical solver can reuse its kernel, through transmission tables, a factorization or T-matrices, learned models are at best 2.6 times faster, and often slower. Where it must recompute a nonlinear flow for each new configuration, a learned model of groups of cylinders at Re = 40, trained on labels from a steady body-fitted finite-element solver, is about 700 times faster than this solver at equal accuracy. It repays its labels and training after about 3,600 queries. Strengthening our own baselines divided three earlier speed-ups by 5.1 to about 70. Among attention models of kernel operators, a hierarchical attention shaped by the operator is the most accurate at equal cost in our tests, though no faster than the classical solver with the same structure; the kernel's decay law in its scores divides its error on a linear operator by 1.96, whereas a wake law degrades interacting wakes. The resulting rule predicted the cost of two unseen cases, not the learned accuracy: at Re = 100, models trained on 200 groups missed our 10% target. Trained on 1,600 groups labelled by an unsteady body-fitted solver, and started from a learned steady base, the network errs by 7.7% on fresh groups and is about 5,000 to 6,000 times faster than this solver at equal accuracy. Without the base, it errs by 8.3% and is about 8,000 to 10,000 times faster.

## Summary (pipeline, original wording)

_No summary generated._
