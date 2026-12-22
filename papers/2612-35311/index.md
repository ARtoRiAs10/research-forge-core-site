# TOFU: Tokens or Fragments of UTF-8? Inspecting Tokenizer Vocabularies at the Byte Level

- Paper: [2612.35311](https://arxiv.org/abs/2612.35311v1)
- Authors: Junhong Liang, Ethan Pan, Yizhan Huang, Sanhanat Sivapiromrat, Fajri Koto, Ej Zhou
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Byte-level tokenizers can encode any string, but they store only some characters as whole tokens and spell the rest with fragments of their UTF-8 bytes. Which characters are stored whole is a property of the vocabulary that existing tools, built around segmenting a given text, do not show. We present TOFU, an open-source browser tool that lays out each Unicode block by its UTF-8 byte structure and shows, for every character, whether a tokenizer stores it whole and, if not, how it is split. Applying it to eight widely used tokenizers, we find that coverage follows language priorities more than vocabulary size, and that it separates vocabularies that add to the extra bytes UTF-8 gives to non-Latin scripts from those that absorb them. The byte view also shows that Unicode order decides which Han characters share a byte prefix, and reordering the block gives small gains for small byte-level language models.

## Summary (pipeline, original wording)

_No summary generated._
