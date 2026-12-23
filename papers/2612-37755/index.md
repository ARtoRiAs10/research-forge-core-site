# ConvNets Beat Transformers in Parameter-Matched Looped Vision Models

- Paper: [2612.37755](https://arxiv.org/abs/2612.37755v1)
- Authors: Chaohao Yang, Jin Hong Moon, Anand Bhattad
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Do looped vision models need self-attention? No. One of the longstanding limitations of convolution is its local receptive field. While global self-attention allows distant parts of an image to interact in a single layer, a conventional ConvNet typically requires many layers to do the same. Looping offers a simple solution. By repeatedly applying the same local filters, the receptive field grows with every pass, with no additional layers or parameters. We introduce Looped ConvNeXt, a ConvNeXt V2 backbone in which we choose, stage by stage, how many distinct blocks to learn and how often to apply them. At comparable parameter counts, Looped ConvNeXt outperforms the strongest ViT we evaluate on ImageNet-1K at every pass count from one to six. At roughly 10 GFLOPs per image, our 12M-parameter model achieves 81.53% top-1 accuracy, compared with 79.50% for the looped ViT. Under DINO self-supervision, our 3.39M-parameter backbone achieves higher $k$-NN accuracy (67.72% vs. 66.66%) with 38% fewer inference FLOPs. For class-conditional ImageNet generation at $256 \times 256$, our 104M-parameter ConvNeXt outperforms a parameter-matched looped SiT both without classifier-free guidance (18.93 vs. 24.97) and with guidance (3.80 vs. 4.67).

## Summary (pipeline, original wording)

_No summary generated._
