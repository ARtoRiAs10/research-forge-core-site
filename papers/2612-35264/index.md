# Pairwise-Guided Image Stylization with Dual-Path Pairwise Guidance

- Paper: [2612.35264](https://arxiv.org/abs/2612.35264v1)
- Authors: Bingjie Gao, Shuochen Chang, Qingyang Liu, Shuai Yang, Fengjun Guo, Li Niu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3659
- Topics: Computer Vision, Language Models, Reinforcement Learning, Generative Models

## Abstract

Exemplar-based style transfer is commonly formulated as a triplet, in which a single reference image must specify the target style while inevitably entangling it with reference content. We present PairStyle, a style-specialized quadruplet framework that instead learns the transformation from a before-after exemplar pair and applies it to a new input image. Built on a pretrained multi-image editing Diffusion Transformer, PairStyle introduces Dual-Path Pair Conditioning: token-level cross-attention transfers fine-grained local style changes, while global style modulation controls holistic color, illumination, and atmosphere. Both paths jointly condition on the ordered exemplar pair and the input image, enabling transformation-aware generation with a fixed, content-agnostic text instruction. We further construct approximately 68K transformation-consistent quadruplets for style change and makeup transfer through video-based and keyword-driven editing with automated alignment and consistency verification. Experiments against triplet style-transfer methods, specialized makeup-transfer methods, and general quadruplet editors demonstrate that PairStyle achieves a strong balance between transformation fidelity and content preservation on both style change and makeup transfer. It also generalizes effectively to the public ImgEdit style-change benchmark without additional fine-tuning. Ablation studies validate the effectiveness of quadruplet supervision and the complementary contributions of the two conditioning paths. Data and code are released at https://github.com/bcmi/Style-Transfer-PairStyle.

## Summary (pipeline, original wording)

- **Problem:** Exemplar-based style transfer is commonly formulated as a triplet, in which a single reference image must specify the target style while inevitably entangling it with reference content.
- **Method:** We present PairStyle, a style-specialized quadruplet framework that instead learns the transformation from a before-after exemplar pair and applies it to a new input image.
- **Key result:** We further construct approximately 68K transformation-consistent quadruplets for style change and makeup transfer through video-based and keyword-driven editing with automated alignment and consistency verification.
- **Claimed novelty:** We present PairStyle, a style-specialized quadruplet framework that instead learns the transformation from a before-after exemplar pair and applies it to a new input image.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35264v1
- **Key numbers:**
  - 68 reported value (K) — We further construct approximately 68K transformation-consistent quadruplets for style change and makeup transfer through video-based and keyword-driven editing with automated alignment and consistenc (source: https://arxiv.org/abs/2612.35264v1)

## Buildability

- Method family: attention
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present PairStyle, a style-specialized quadruplet framework that instead learns the transformation from a before-after exemplar pair and applies it to a new input image.; We further construct approximately 68K transformation-consistent quadruplets for style change and makeup transfer through video-based and keyword-driven editing with automated alignment and consistency verification.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
