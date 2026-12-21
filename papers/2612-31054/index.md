# Streak2Inverse: Measurement-Consistent Zero-Shot Denoising for Dark-Field Computed Tomography

- Paper: [2612.31054](https://arxiv.org/abs/2612.31054v1)
- Authors: Ahmed Kallala, Daniel Frey, Theresa Hiu, Johannes B. Thalhammer, Tina Dorosti, Zijin Huang, Sofia Demianova, Hongyi Gao, Julian McGinnis, Franz Pfeiffer, Daniel Rueckert, Florian Schaff
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

With the development of the first human-scale dark-field computed tomography (DFCT) prototype, clinical translation of functional pulmonary imaging based on small-angle X-ray scattering has become increasingly feasible. However, incomplete sampling in the continuously rotating Talbot$\unicode{x2013}$Lau interferometer causes pronounced streak artifacts in reconstructions. We propose Streak2Inverse, a zero-shot per-scan dark-field signal enhancement framework that extends the Noise2Inverse principle to the measured interferogram domain, enabling artifact suppression without population-level training. By introducing a complex phasor representation, we separately address uncorrelated noise and systematic bias through a two-stage refinement strategy. Interleaved subsets provide input-target pairs for attenuation-guided self-supervised denoising, followed by a phase-updated refinement step to correct Rician bias while explicitly promoting measurement consistency. We evaluate our method on simulated data, achieving a mean improvement of about +7 dB in peak signal-to-noise ratio over standard sliding-window processing, with structural similarity increasing by more than 50%. Furthermore, experiments on ex vivo porcine lung scans demonstrate the applicability of our approach for substantially reducing streak artifacts in real DFCT data. The consistent performance of fitted models transferred to held-out scans with varying streak patterns highlights the potential of Streak2Inverse as a step towards clinical translation of DFCT.

## Summary (pipeline, original wording)

_No summary generated._
