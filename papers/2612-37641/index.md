# Unified Adversarial Discovery of Discrete and Continuous Symmetries

- Paper: [2612.37641](https://arxiv.org/abs/2612.37641v1)
- Authors: Nikhil Khatri, Jules Desai, Vincent Wang-Maścianica, Stefan Zohren
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Knowing the symmetries of data enables the creation of machine learning models with stronger inductive biases, better sample efficiency, and improved generalisation. But often, little is known about them a priori (their group structure and whether they are continuous or discrete). Such symmetries must, therefore, be discovered from data directly. Existing discovery methods, adversarial or generative, require the symmetry regime to be specified in advance, or require some user-provided hypothesis group. We introduce a single adversarial framework that discovers the Lie algebra generators of both discrete and continuous symmetries without any priors on the regime. Our method parameterises generator coefficients with a learned soft quantiser, where step size and sharpness can adapt smoothly between the discrete and continuous cases. We show that a purely adversarial objective cannot distinguish the true symmetry group from any of its subgroups. We resolve this with a discriminator-gated push term that moves training away from the identity, switching off once a symmetry is accepted. Our method recovers cyclic and continuous rotation groups and the Lorentz group, on point clouds, particle physics data and rotated images, and produces invariant classifiers on rotated MNIST that outperform existing symmetry discovery methods.

## Summary (pipeline, original wording)

_No summary generated._
