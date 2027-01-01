---
_hidden: false
title: "TAFG-MAN: Timestep-Adaptive Frequency-Gated Latent Diffusion for Efficient and High-Quality Low-Dose CT Image Denoising"
authors:
  - Fang, Tangtangfang
  - Jiao, Yang
  - He, Xiangjian
  - Hu, Jingxi
  - Yang, Jiaqi
authors_orcid:
  - 0009-0007-5882-1265
  - null
  - 0000-0001-8962-540X
  - 0000-0003-4564-710X
  - null
year: 2026
doi: https://doi.org/10.48550/arxiv.2603.20868
openalex_id: W7140215034
venue: arXiv
abstract_screenshot: tafg-man-timestep-adaptive-frequency-gated-latent-diffusion-for-efficient-and-hi.png
keywords:
  - low-dose CT
  - CT image denoising
  - latent diffusion models
  - detail preservation
  - noise reduction
  - quality-efficiency trade-off
  - cross-attention
---

Low-dose computed tomography (LDCT) reduces radiation exposure but also introduces substantial noise and structural degradation, making it difficult to suppress noise without erasing subtle anatomical details. In this paper, we present TAFG-MAN, a latent diffusion framework for efficient and high-quality LDCT image denoising. The framework combines a perceptually optimized autoencoder, conditional latent diffusion restoration in a compact latent space, and a lightweight Timestep-Adaptive Frequency-Gated (TAFG) conditioning design. TAFG decomposes condition features into low- and high-frequency components, predicts timestep-adaptive gates from the current denoising feature and timestep embedding, and progressively releases high-frequency guidance in later denoising stages before cross-attention. In this way, the model relies more on stable structural guidance at early reverse steps and introduces fine details more cautiously as denoising proceeds, improving the balance between noise suppression and detail preservation. Experiments show that TAFG-MAN achieves a favorable quality-efficiency trade-off against representative baselines. Compared with its base variant without TAFG, it further improves detail preservation and perceptual quality while maintaining essentially the same inference cost, and ablation results confirm the effectiveness of the proposed conditioning mechanism.
