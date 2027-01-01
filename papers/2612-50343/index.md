# Decoupling Time and State: Non-Autonomous Semi-Linear Caching for Diffusion and Flow Transformers

- Paper: [2612.50343](https://arxiv.org/abs/2612.50343v1)
- Authors: Wenjie Chen, Yixin Wang, Wenqi Zeng, Li Zhou, Evgeny Burnaev, Jie Sun, Jinqiao Duan, Ting Gao
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Training-free feature caching accelerates diffusion and flow-matching transformers by predicting skipped macro residuals $O_t = \mathcal{F}(I_t, \mathbf{e}_t)$. Because reverse sampling integrates a non-autonomous ODE $\mathrm{d}x/\mathrm{d}t = v(x(t), t)$, finite-difference probes show strong explicit time sensitivity and directional opposition across backbones, confounding raw spatial secants while leaving open-loop extrapolators blind to skipped-step state drift. We propose SemiLinearCache, a zero-calibration, zero-probe predictor per batch row on free inputs $(I_t, \mathbf{e}_t)$. Centered ridge extrapolation $(\bar{O}(t), \bar{I}(t))$ first removes the open-loop trend with exact BF16 constant-anchor reproduction. A recursive rank-1 Good Broyden update then corrects only the closed-loop innovation $δr_{I,t} = I_t - \bar{I}(t)$ without matrix inversion, selectively gated by ridge-projection retention $κ_λ^2(t) \le \cos^2θ$ so $\bar{O}(t)$ incurs zero lag. Adding 1.25 ms per skip and zero extra peak allocated VRAM on FLUX.1-dev, one frozen predictor across five backbones leads all metrics on SD3.5-Large (up to $1.49\times$ iso-quality speedup), wins 18/18 BD-Latency comparisons on FLUX.1-dev and Wan2.1-1.3B, and achieves strong structural fidelity on DiT-XL/2 and SANA-600M, while open-loop extrapolation and direct step reduction remain competitive on smoother or lightweight models.

## Summary (pipeline, original wording)

_No summary generated._
