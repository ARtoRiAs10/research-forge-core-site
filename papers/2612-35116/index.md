# The Noise Blind Spot in Detecting Targeted Transfer Attacks on Vision-Language Models

- Paper: [2612.35116](https://arxiv.org/abs/2612.35116v1)
- Authors: Bryan E. Tuck, Soamar Homsi, Rakesh M. Verma
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A detector of attacks on a vision-language model (VLM) must flag the attack, not every perturbed image: legitimate uploads are often noisy or compressed. Detectors reading a VLM's states or encoder features separate adversarial from clean images near-perfectly. We show that this clean-versus-adversarial test rewards detecting a perturbation, whether or not it is an attack: on four VLMs and four targeted transfer attacks, pixel statistics that never run the VLM match that separation. Three controls separate the two: random noise, common corruptions and the attack's own perturbation, sign flipped, which keeps its magnitudes and layout, reverses its direction and attacks nothing. Across nine detectors, the three controls expose a noise blind spot. At clean thresholds, every detector that catches attacks flags on average over half of the noise; pixel statistics rank random noise above the attacks and sit at or below chance on the sign-flipped perturbation, while state-reading detectors rank attacks above both. We introduce TELL, a probe of decoder states that best separates attacks from both noise controls and explains the blind spot: attacks and noise displace hidden states along shared directions, which a clean-trained probe learns; removing those directions removes TELL's detections and noise flags together. Reversing an attack's sign does not reverse that displacement. As a training negative, the sign-flipped perturbation, which random-noise negatives leave flagged, trains the probe against that response: at the same clean threshold, TELL's false positives on unseen noise fall from 53% to 15%, for four points of true positive rate; the gain transfers, for seven to eleven points. We recommend evaluating detectors against sign-flipped perturbations, random noise and corruptions alongside clean images.

## Summary (pipeline, original wording)

_No summary generated._
