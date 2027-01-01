# Beyond Homogeneity: A Classification of Conservation Laws in Neural Networks

- Paper: [2612.50600](https://arxiv.org/abs/2612.50600v1)
- Authors: Alexandru Crăciun, Debarghya Ghoshdastidar, Harish Guruprasad Ramaswamy
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A conservation law is a function of the parameters that remains constant along gradient flow, irrespective of the training data and the loss function. For homogeneous activations, one such law is known for each hidden neuron. We determine when nonconstant conservation laws exist, and whether the neuron laws account for all of them. For fully connected networks of any depth and width with biases and a non-affine real-analytic activation, a nonconstant law exists if and only if the activation is a shifted power or an exponential. In both cases every conservation law is, near a generic parameter, a function of the neuron laws. Without biases only monomials remain, and we count all laws for scalar output. The proof reduces the question to a single neuron. The gradient of a law acts on each hidden neuron through one number, and perturbing the neuron shows that this number vanishes unless the activation is a power or an exponential. The same idea classifies the laws of a recurrent layer, and it shows that deep convolutional networks have no laws for activations such as softplus, GELU, and $\tanh$. We also describe how the laws behave when attention, convolutional, and fully connected blocks are composed, and we bound the drift of the neuron laws when they are not exact. All theorems and propositions of the main text are formalized in Lean 4.

## Summary (pipeline, original wording)

_No summary generated._
