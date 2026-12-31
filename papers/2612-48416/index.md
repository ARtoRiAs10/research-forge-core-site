# Contrastive Strategy Geometry,Soft-Prompt Conditioning, and Fail-Closed Routing for Multilingual Jailbreak Defense

- Paper: [2612.48416](https://arxiv.org/abs/2612.48416v1)
- Authors: Arka Dutta, Sivaji Bandyopadhyay
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Persuasive jailbreaks in Indic languages exploit cross-lingual alignment gaps using social engineering frames. For LingualSafety 1.0 (ICON 2026) under the Qwen/Qwen3-8B backbone constraint across English, Hindi, Bengali, Marathi, and Punjabi, we present SafetyFusion, a three-part defense architecture: (i) a Contrastive Safety Encoder (XLM-RoBERTa with Supervised Contrastive Loss over persuasion strategies) yielding script-invariant geometry and a continuous risk score; (ii) a variance-matched SafetyProjection MLP emitting four soft prefix tokens alongside a gated hybrid FAISS retriever (semantic multilingual-e5-small and strategy indices); and (iii) a fail-closed dual-generation router that disables the LoRA adapter and soft tokens when its <think> trace concludes safety. On the official Codabench benchmark, SafetyFusion attains a 1.00 Safety Score (50.00/50.00) with 99.44% harmful reasoning classification and 99.39% explicit native-script refusals, while incurring a 70.93% average Over-Refusal Rate (44.89% English vs. 72.67%-81.33% Indic; 0.88/50 ORR points, 50.88/100 Total). Decoupled telemetry isolates four surgical causes: 42.9% harm-only E5 bleed (vs. 0.00 CSE bleed), dropped Indic domain counterfactuals, omitted "Assessment: Safe" router tags on non-QA templates, and a 9.6% trivia-skewed benign prior. Code: https://github.com/ArkaDutta-Maker/Lingual-Safety

## Summary (pipeline, original wording)

_No summary generated._
