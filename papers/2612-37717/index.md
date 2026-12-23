# Bandera: A Cascaded Multimodal Full-Duplex System with Audio-Visual Turn-Taking

- Paper: [2612.37717](https://arxiv.org/abs/2612.37717v1)
- Authors: Zeyuan Yang, Jiaben Chen, Yuncong Yang, Haoyu Zhen
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

During a shared activity, an AI assistant may need to interrupt its own explanation, speak up after a prolonged silence, or remain quiet despite changes in the surrounding scene. Making these decisions requires understanding both the user's intent and the evolving visual context. We present Bandera, a cascaded multimodal full-duplex system that decouples reasoning from real-time turn-taking. A vision-language model interprets user requests and specifies what visual events to monitor, while a separate turn-taking model continuously processes audio and video to determine when to speak, wait, or interrupt. External ASR and TTS modules handle spoken interaction, allowing us to upgrade each component independently. This design enables existing vision-language models to participate in full-duplex interaction without additional training of the underlying reasoning model. On AV-DuplexBench, Bandera achieves an overall interaction score of 70.4 with Qwen3.8-27B, outperforming GPT-Realtime-2.1 by 17.7 points. Through controlled experiments, we investigate how visual guidance, temporal context, and dialogue history affect interaction decisions. Our results demonstrate the potential of modular architectures for real-time multimodal interaction and highlight the remaining challenges in determining when an assistant should intervene.

## Summary (pipeline, original wording)

_No summary generated._
