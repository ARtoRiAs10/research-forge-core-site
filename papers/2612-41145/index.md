# H&E Meets IHC: A Registered Breast Cancer Dataset and Correspondence-Guided Multi-Stain Learning

- Paper: [2612.41145](https://arxiv.org/abs/2612.41145v1)
- Authors: Mehran Hosseinzadeh, Hannes Armbruster, Johanna Kübler, Valay Bundele, Ivonne Aidee Montes Mojarro, Isabell Götting, Sven Ramroth-Mattern, Andreas Hartkopf, Tilman Schotte, Falko Fend, Annette Staebler, Hendrik P. A. Lensch
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In routine breast cancer diagnostics, pathologists assess a tumor not only on the hematoxylin and eosin (H&E) slide but also on immunohistochemistry (IHC) stains. These include Ki-67, a marker measuring proliferation, and p53, a surrogate marker for TP53 mutational status, which is under evaluation as a potentially impactful diagnostic factor. Yet, most deep learning models predict slide-level outcomes from H&E alone, even when IHC slides were part of their pretraining, partly because no public data pair registered H&E and IHC images with slide-level labels. We introduce TRIAD-BC, a public dataset of 253 breast cancer specimens from 155 patients with registered H&E, Ki-67 and p53 slides, labeled for mitotic score, nuclear grade, TP53 mutation status and PR status. We further propose CoMuS, a Correspondence-guided Multi-Stain pipeline. It pretrains a JEPA-based multi-stain patch encoder on unlabeled data using registration-based local objectives, and, at inference, its multiple instance learning (MIL) model lets every H&E patch attend to its registered IHC neighborhoods. On the held-out test split, CoMuS ranks first on all four tasks, with a mean macro F1 score of 76.9 against 72.1 for the strongest of nine models covering H&E foundation models, multi-stain pretraining and multi-stain MIL.

## Summary (pipeline, original wording)

_No summary generated._
