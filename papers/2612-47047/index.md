# Clew: Using Predicted Flag Effects to Reduce Code Size

- Paper: [2612.47047](https://arxiv.org/abs/2612.47047v1)
- Authors: Reza Sajjadinasab, Xiteng Yao, Sanjay Arora, Ulrich Drepper, Martin Herbordt
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Compiled code is replicated on every machine that executes it, so each byte removed reduces the storage and transfer costs of every copy. To reduce code size, GCC provides -Oz, which applies the same optimization flags to all programs. A separate selection of flags for each program can reduce code size further. Autotuning performs this selection by search, but searching typically requires tens to hundreds of builds. Learned selectors avoid these builds. Trained on other programs, they adopt the highest-ranked flag configuration, but a prediction error can determine which configuration ranks first. We find that individual flag changes from -Oz have nearly additive effects on code size, so Clew, the flag selector we present, can decide on each flag independently and make just those changes predicted to reduce code size. Without any prior builds, Clew produces code 1.03% smaller than -Oz on the first build (geometric mean over 91 C programs). In contrast, all ten learned selectors we evaluate produce larger code than -Oz on average across the same programs. The code and benchmark are available at https://github.com/RS9977/Clew.

## Summary (pipeline, original wording)

_No summary generated._
