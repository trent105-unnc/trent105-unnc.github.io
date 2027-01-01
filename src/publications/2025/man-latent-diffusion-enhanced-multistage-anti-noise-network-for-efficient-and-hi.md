---
_hidden: false
title: "MAN: Latent Diffusion Enhanced Multistage Anti-Noise Network for Efficient and High-Quality Low-Dose CT Image Denoising"
authors:
  - Fang, Tangtangfang
  - Hu, Jingxi
  - He, Xiangjian
  - Yang, Jiaqi
authors_orcid:
  - 0009-0007-5882-1265
  - 0000-0003-4564-710X
  - 0000-0001-8962-540X
  - 0009-0005-6271-9365
year: 2025
doi: https://doi.org/10.48550/arxiv.2509.23603
openalex_id: W4415332560
venue: arXiv
abstract_screenshot: man-latent-diffusion-enhanced-multistage-anti-noise-network-for-efficient-and-hi.png
keywords:
  - low-dose CT
  - image denoising
  - diffusion models
  - latent space
  - inference efficiency
  - medical image reconstruction
---

While diffusion models have set a new benchmark for quality in Low-Dose Computed Tomography (LDCT) denoising, their clinical adoption is critically hindered by extreme computational costs, with inference times often exceeding thousands of seconds per scan. To overcome this barrier, we introduce MAN, a Latent Diffusion Enhanced Multistage Anti-Noise Network for Efficient and High-Quality Low-Dose CT Image Denoising task. Our method operates in a compressed latent space via a perceptually-optimized autoencoder, enabling an attention-based conditional U-Net to perform the fast, deterministic conditional denoising diffusion process with drastically reduced overhead. On the LDCT and Projection dataset, our model achieves superior perceptual quality, surpassing CNN/GAN-based methods while rivaling the reconstruction fidelity of computationally heavy diffusion models like DDPM and Dn-Dp. Most critically, in the inference stage, our model is over 60x faster than representative pixel space diffusion denoisers, while remaining competitive on PSNR/SSIM scores. By bridging the gap between high fidelity and clinical viability, our work demonstrates a practical path forward for advanced generative models in medical imaging.
