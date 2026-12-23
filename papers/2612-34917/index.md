# Laminar Latent Diffusion

- Paper: [2612.34917](https://arxiv.org/abs/2612.34917v1)
- Authors: Ivan Oseledets
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3641
- Topics: Generative Models, Computer Vision, Efficient LLMs, Systems & Efficiency

## Abstract

Mapping discrete sequences and sensory inputs into a smooth, learnable continuous latent space remains challenging: over-regularized embeddings collapse to noise, whereas unconstrained Gaussian-channel autoencoders exhibit cryptographic Gaussianity---matching a Gaussian marginal while hiding structure in high-frequency codes invisible to any denoiser. We introduce Laminar Latent Diffusion (LLD), a parameter-free variational framework grounded in an exact identity linking mutual information, denoising error, and stochastic change of measure. Jointly training an encoder-decoder with a continuous predictor cancels the channel capacity term identically and penalizes only what the predictor fails to denoise. With zero $β$-KL weights or anti-collapse heuristics, this single objective eliminates collapse and cryptographic encoding, straightening trajectories into smooth, laminar flows over a well-conditioned, linearly steerable manifold. Starting diffusion at a small positive log-SNR $s_{\min} > 0$ further yields variational power control: without normalization layers or hard power constraints, the encoder learns zero-mean latents whose power adapts to each task's entropy. At web scale on OpenWebText, few-step distilled LLD achieves strong perplexity and diversity at $25\times$ higher single-GPU throughput than autoregressive models and $5.7\times$ higher than full-sequence discrete diffusion; its frozen autoencoder also transfers zero-shot to an unseen web corpus. Across block size $B$ and modalities, the same exact ELBO unifies continuous-state autoregressive reasoning ($B=1$), block-causal diffusion ($1 < B < L$), bidirectional diffusion ($B=L$), joint text-image generation, and a preliminary AFHQ-128 experiment ($4.4\times$ lower FID than an equal-budget pixel DiT from scratch).

## Summary (pipeline, original wording)

- **Problem:** Mapping discrete sequences and sensory inputs into a smooth, learnable continuous latent space remains challenging: over-regularized embeddings collapse to noise, whereas unconstrained Gaussian-channel autoencoders exhibit cryptographic Gaussianity---matching a Gaussian marginal while hiding structure in high-frequency codes invisible to any denoiser.
- **Method:** We introduce Laminar Latent Diffusion (LLD), a parameter-free variational framework grounded in an exact identity linking mutual information, denoising error, and stochastic change of measure.
- **Key result:** Starting diffusion at a small positive log-SNR $s_{\min} > 0$ further yields variational power control: without normalization layers or hard power constraints, the encoder learns zero-mean latents whose power adapts to each task's entropy.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Mapping discrete sequences and sensory inputs into a smooth, learnable continuous latent space remains challenging: over-regularized embeddings collapse to noise, whereas unconstrained Gaussian-channel autoencoders exhibit cryptographic Gaussianity---matching a Gaussian marginal while hiding structure in high-frequency codes invisible to any denoiser.; Jointly training an encoder-decoder with a continuous predictor cancels the channel capacity term identically and penalizes only what the predictor fails to denoise.
- **Datasets:** OpenWebText
- **Equations (LaTeX):** $s_{\min} > 0$; $25\times$; $5.7\times$
- **Source:** https://arxiv.org/abs/2612.34917v1
- **Key numbers:**
  - 25 reported value — At web scale on OpenWebText, few-step distilled LLD achieves strong perplexity and diversity at $25\times$ higher single-GPU throughput than autoregressive models and $5.7\times$ higher than full-sequ (source: https://arxiv.org/abs/2612.34917v1)
  - 5.7 reported value — At web scale on OpenWebText, few-step distilled LLD achieves strong perplexity and diversity at $25\times$ higher single-GPU throughput than autoregressive models and $5.7\times$ higher than full-sequ (source: https://arxiv.org/abs/2612.34917v1)
  - 128 reported value — Across block size $B$ and modalities, the same exact ELBO unifies continuous-state autoregressive reasoning ($B=1$), block-causal diffusion ($1 < B < L$), bidirectional diffusion ($B=L$), joint text-i (source: https://arxiv.org/abs/2612.34917v1)
  - 4.4 reported value — Across block size $B$ and modalities, the same exact ELBO unifies continuous-state autoregressive reasoning ($B=1$), block-causal diffusion ($1 < B < L$), bidirectional diffusion ($B=L$), joint text-i (source: https://arxiv.org/abs/2612.34917v1)

## Buildability

- Method family: diffusion_sampler
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We introduce Laminar Latent Diffusion (LLD), a parameter-free variational framework grounded in an exact identity linking mutual information, denoising error, and stochastic change of measure.; At web scale on OpenWebText, few-step distilled LLD achieves strong perplexity and diversity at $25\times$ higher single-GPU throughput than autoregressive models and $5.7\times$ higher than full-sequence discrete diffus
- Inputs: paper abstract and metadata; dataset: OpenWebText
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
