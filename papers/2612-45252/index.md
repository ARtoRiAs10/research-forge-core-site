# Secondtake: 20-fold compression of calcium and voltage imaging, judged against a second recording of the same activity

- Paper: [2612.45252](https://arxiv.org/abs/2612.45252v1)
- Authors: Saifelden Mohamed Ismail
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Calcium and voltage imaging recordings are costly to store, and lossy files can be much smaller but may change which cells an analysis finds. Here we present a benchmark of 48 public recordings from 12 labs and a fair rule, which accepts a decoded movie when Suite2p and CaImAn find it no further from the original than a simulated second recording of the same activity. A lossy store that keeps every pixel value with a coarse step met all ten conditions on 40 held-out recordings at 20 times smaller than raw. The Anscombe codec used in the field met the nine conditions on the analysis at 4.5 times, and the video codec x265 failed five of them at 20 times. A store that keeps only the cells and redraws the noise was 75 times smaller but failed on the cells CaImAn found again. Our lossless codec matched the size of JPEG XL, the best of 8 compressors, and wrote faster than its fastest setting. The result holds for the median recording, not for each one, and most held-out recordings hold few cells.

## Summary (pipeline, original wording)

_No summary generated._
