# Auditing the Evaluation of Sign Language Production with Known-Content Controls

- Paper: [2612.41070](https://arxiv.org/abs/2612.41070v1)
- Authors: Anton Pelykh, Ozge Mercanoglu Sincan, Richard Bowden
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Sign language is a dense temporal signal which carries meaning through the coordinated movement of hands, face and body. This makes the performance of sign language production (SLP) models difficult to evaluate. In the literature, it is typically measured in two ways: a distance between the generated motion and a reference sequence, and the ability of a sign language translation model to recover the intended sentence from the generated motion, known as back-translation. Both numbers are reported and compared as absolute scores, yet neither is anchored, as nothing in the protocol tells the reader which values indicate learnt signing and which indicate none. We audit what these numbers can and cannot tell us about a model's ability to sign. Using negative, graded and positive controls, signals whose linguistic content is known by construction, we measure what the current protocol awards to each, and find that the gains reported by recent approaches are difficult to interpret. We investigate two state-of-the-art SLP models and show that competitive scores can come from outputs that do not necessarily carry the intended content. We propose a protocol that reports every score next to the scores of these controls and measures content with a shared translation model, turning quantitative evaluation into more concrete evidence of what an SLP model has actually learnt.

## Summary (pipeline, original wording)

_No summary generated._
