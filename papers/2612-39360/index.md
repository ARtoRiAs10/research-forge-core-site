# Inthanon OCR: Thai Document and Handwriting Recognition with a 0.85B-Parameter Model

- Paper: [2612.39360](https://arxiv.org/abs/2612.39360v1)
- Authors: Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon, Phatthanasak Kraiduang, Kritpawit Soongswang, Narabodee Rodjananant, Phasin Petluechai, Saksorn Ruangtanusak
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We describe Inthanon OCR, a vision-language model with 853M parameters that reads Thai documents, Thai handwriting and marked regions of a page. It is the open parser OvisOCR3, fine-tuned on public, synthetic and private school data and then trained with three small rounds of reinforcement learning. On ThaiOCRBench, with small images enlarged for all systems, it scores 69.02, against 49.85 for OvisOCR3 and 63.00 for Typhoon OCR 2 2B, which has 2.6 times as many parameters. The lead over Typhoon is 6.03 points (95% confidence interval 4.74 to 7.29), or 4.84 (3.62 to 6.05) when the HTML tables of both have the same line layout. About half of the 6.03 points comes from two key information tasks for which we wrote training questions in the style of the benchmark. In page parsing we find no clear gain over the base model. On the Thai pages of MDPBench Inthanon OCR scores 86.5 and OvisOCR3 85.9, and on the Thai pages of SEA-DocBench the errors are 0.086 and 0.083; neither difference is significant. On OmniDocBench it scores 95.54, below the 96.04 of OvisOCR3, and on olmOCR-bench 83.2, below OvisOCR3 (83.8) and Typhoon (84.8). It is ahead of Typhoon on MDPBench, OmniDocBench and SEA-DocBench, but on the Thai pages of MDPBench alone that lead is not significant. The final model missed one of the limits we had set on our own test pages. We kept it as an exception, decided before we knew its public scores. We report what helped and what did harm in training, including a reward that taught the model to write tables where there are none. ThaiOCRBench guided the whole development, so its scores are development results and not results on an unseen test.

## Summary (pipeline, original wording)

_No summary generated._
