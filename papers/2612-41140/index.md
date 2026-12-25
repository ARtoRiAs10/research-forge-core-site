# Contextualized Hypotheses for Real-Time Online Video Anomaly Detection

- Paper: [2612.41140](https://arxiv.org/abs/2612.41140v1)
- Authors: Riccardo Benevelli, Benedetta Liberatori, Alberto Ancilotto, Elisabetta Farella, Elisa Ricci, Lorenzo Vaquero
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Video Anomaly Detection (VAD) in streaming settings must identify rare, open-ended, and scene-dependent events while operating online and at frame rate. Training-based VAD methods assume fixed distributions and predefined anomaly categories, limiting generalization to unseen events. In contrast, training-free approaches based on Multimodal Large Language Models (MLLMs) are more flexible but often rely on global temporal context or lack real-time throughput. We propose CHAD (Contextualized Hypotheses for Anomaly Detection), a training-free VAD framework supporting online inference, real-time throughput, and scene-adaptive anomaly detection. CHAD detects anomalies by matching frames against a per-video bank of contextualized hypotheses: short textual conjectures describing plausible normal scene continuations and anomalous deviations grounded in them. CHAD separates hypothesis formation from anomaly scoring into two asynchronous branches sharing a Hypothesis Bank. A slow Hypothesis Generator periodically prompts a frozen MLLM on the latest frame to update the Hypothesis Bank with scene-grounded normal and anomalous hypotheses. In parallel, a fast Evidence Matching branch encodes incoming frames with a frozen video encoder and matches them against the Hypothesis Bank to produce frame-level anomaly scores. This design avoids future frames, temporal smoothing, and autoregressive computation in the decision branch. Experiments on UCF-Crime and XD-Violence show that CHAD achieves state-of-the-art performance among online training-free methods while maintaining real-time inference, with an average end-to-end runtime of 13.4 ms per frame on a single RTX 3090. CHAD also remains competitive with offline training-free approaches relying on future context or batch processing.

## Summary (pipeline, original wording)

_No summary generated._
