# Glass Inside the Patch: Explaining and Reducing False Alarms of a Diffusion-Based Artifact Detector on Prostate Biopsies

- Paper: [2612.46827](https://arxiv.org/abs/2612.46827v1)
- Authors: Konstantinos Moutselos, Ilias Maglogiannis
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

One-class artifact detectors for whole-slide images learn from clean tissue, but they flag normal tissue that looks unfamiliar. We study why a diffusion-based detector trained on resection sections raises false alarms on prostate biopsies, and how to reduce them. Most of each biopsy patch is glass. Analyses of resection sections, synthetic inputs, and two biopsy sets show that glass inside the patch raises the reconstruction error of all its tissue. The effect arises mainly in the variational autoencoder that encodes the patch. The encoder also raises the error at the patch border. Three scoring changes need no retraining. They encode each patch with surrounding context, average shifted grids over patches with the least glass, and score a distance from clean reference tissue conditioned on glass share. Together they raised artifact Dice from 0.216 to 0.258 (difference 0.042, 95% CI 0.003 to 0.086) on 28 blind multicenter sections. Retraining on clean sections mixed with biopsies raised the partial area under the curve on a uropathologist-annotated core needle biopsy set from 0.172 to 0.227 (difference 0.055, 95% CI 0.031 to 0.077), with no loss shown on sections. The cost was a tumor flag rate higher by up to 0.023. The distance score helped on PANDA biopsies but not on the core needle biopsy set. No option found the most artifact and flagged the least tumor. Biopsy artifact detectors should therefore limit the glass in each scored patch, validate their score at each site against pathologists' labels, and report the tumor they flag.

## Summary (pipeline, original wording)

_No summary generated._
