# PACE: Probabilistic Atom Coding and Entropy-Aware Selection for Zero-Shot Codebook-Based Video Compression

- Paper: [2612.37478](https://arxiv.org/abs/2612.37478v1)
- Authors: Mattia Mondino, Gabriele Spadaro, Marco Grangetto, Attilio Fiandrotti
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Zero-shot codebook-based video codecs turn a pretrained diffusion model into a codec. At every denoising step, the encoder selects a few noise vectors, called atoms, from a codebook shared with the decoder. Their indices and signs form the bitstream and steer the denoising toward the input video. Existing codecs, such as GVCC, write these indices and signs with fixed-length codes, so every selection costs the same number of bits. They also select the atoms only by their alignment with the residual between the input and its current estimate, without considering their rate. We propose an adaptive entropy code for the atoms, which in turn enables a rate-aware selection. From the denoising process, which it shares with the encoder, the decoder predicts which atoms and signs are likely to be chosen. A binary arithmetic coder then writes the likely choices with fewer bits. Since every atom now has its own rate, the encoder can take it into account in the selection. As in rate-distortion optimization, a Lagrangian criterion trades the alignment of each atom with the residual against its rate. The method requires no training, no extra network evaluation, and no change to the generative model. On UVG and MCL-JCV, it saves 18% and 17% in BD-rate (PSNR) and 22% and 19% (LPIPS) over GVCC with the lexicographic code, and 48-51% over plain GVCC.

## Summary (pipeline, original wording)

_No summary generated._
