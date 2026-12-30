# Neural Network Programming Across Architectures and Modalities

- Paper: [2612.46933](https://arxiv.org/abs/2612.46933v1)
- Authors: Mohan Liu
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A trained neural network contains many high-level functions that are difficult for humans to implement through conventional programming. A general mechanism for people to understand, extract, and invoke these functions directly has long been lacking. We propose a method for programming neural networks that uses techniques including unsupervised concept discovery and unpaired semantic alignment to help people understand a network's internal computations, construct new programs, and extend what the network can do. In robotics, a model trained only on individual skills used this method to perform two composite tasks unseen during training with a 94% success rate and no parameter updates. We discovered and invoked high-level functions within a world model, including one that determines whether a gripper is holding an object. When scenes changed, we used auxiliary visual observations to modify internal propositions, raising task success on LIBERO-Plus from 45.69% to 77.32%. In physical dynamics, simply combining a high-level function with binary search gave the model a new ability to compute the minimum force required to tip an object over. We also obtained promising results in audio, financial time series, and other domains. Building on these findings, we implemented NFunc, a neural network programming system that provides a common programming interface and runtime for describing, encapsulating, invoking, and composing neural functions. People can independently extract, invoke, and combine high-level functions within neural networks to give them capabilities beyond their training objectives. This opens a line of research into how AI capabilities can grow beyond increases in model scale.

## Summary (pipeline, original wording)

_No summary generated._
