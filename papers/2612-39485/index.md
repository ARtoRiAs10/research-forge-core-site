# Upside-Down Craters and Inverted Mountains: A Light-from-Above Prior in Monocular Depth Foundation Models

- Paper: [2612.39485](https://arxiv.org/abs/2612.39485v1)
- Authors: Mehran Tarif, Fatemeh Moradi, Mohammadhossein Homaei, Davide Quaglia
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A crater lit from one side looks like a dome lit from the other. Humans resolve this ambiguity by assuming that light comes from above. We show that many monocular depth foundation models behave as if they made the same assumption, and that this has a practical cost. Maps and orthophotos are shown north up, so at northern latitudes the Sun is near the bottom of the image, and some of these models turn ridges into valleys. We use orbital images of Mars and the Moon and aerial images of Earth, where terrain models give the true relief. Each terrain tile is shown to a model in 12 orientations, and we count how often the sign of the predicted relief flips when the light moves from the top of the image to the bottom. The main tests were specified in advance, on sites chosen by written rules before any result was seen. On six new Mars sites, 17 of 21 models show a light-from-above prior. Of those 17, 14 show it again on six lunar sites and 12 on six Swiss sites in colour. Both meet the pre-specified 70%; the Moon falls below it under a Bonferroni correction and Earth under its pre-specified Holm correction. When we render the true terrain and move only the light, all 21 models show the prior on Mars. Turning the terrain under a fixed light also changes predictions, but about equally in both directions. In a post-hoc analysis, a plain 180-degree rotation raises accuracy on the Swiss tiles for 20 of 21 models, by up to 33 points. We release the planetary tiles, the code and all per-image results.

## Summary (pipeline, original wording)

_No summary generated._
