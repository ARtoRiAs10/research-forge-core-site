# Low-Power GELU-Induced Dynamic Precision for Feed-Forward Networks in Transformers

- Paper: [2612.50566](https://arxiv.org/abs/2612.50566v1)
- Authors: Kai-Chieh Hsu, Tian-Sheuan Chang
- Published: 2026-12-31 · Venue: 2026 IEEE 8th International Conference on Artificial Intelligence Circuits and Systems (AICAS), Ha Long, Vietnam, 2026, pp. 285-289
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Feed-forward networks (FFNs) consume a massive portion of the computation and memory budget in modern Transformers, yet dynamic mixed-precision techniques tailored to alleviate their overhead remain largely underexplored. Interestingly, the smooth activation functions (e.g., GELU) commonly utilized in FFNs feature low-derivative negative regions that can inherently tolerate larger quantization errors. Exploiting this error attenuation, our dynamic mixed-precision scheme initially evaluates the first FFN linear layer (FFN1) in low precision (INT4), dynamically bypassing high-precision (INT8) computations for partial sums within this error attenuation zone. Furthermore, we extend this mixed-precision approach to the second linear layer (FFN2) by applying low-precision computation to small-magnitude input activations, exploiting the near-zero concentration of GELU outputs. Extensive experiments across GPT-2, Phi-1.5, GPT-J, and Whisper demonstrate the elimination of up to 93% (FFN1) and 68% (FFN2) of high-precision computations with negligible or zero accuracy degradation. Leveraging these hardware optimization techniques, our approach achieves substantial energy efficiency and reduces decoding memory access by up to 40%.

## Summary (pipeline, original wording)

_No summary generated._
