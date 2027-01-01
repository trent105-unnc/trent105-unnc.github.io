---
_hidden: false
title: "CoMA: Complementary Masking and Hierarchical Dynamic Multi-Window Self-Attention in a Unified Pre-training Framework"
authors:
  - Li, Jiaxuan
  - Xu, Qing
  - He, Xiangjian
  - Liu, Ziyu
  - Chang, Xing
  - Chen, Zhen
  - Zhang, Daokun
  - Qu, Rong
  - Chen, Chang Wen
authors_orcid:
  - null
  - null
  - 0000-0001-8962-540X
  - null
  - null
  - 0000-0003-1556-4880
  - 0000-0002-1803-5768
  - 0000-0001-8318-7509
  - 0000-0002-6720-234X
year: 2025
doi: https://doi.org/10.48550/arxiv.2511.05929
openalex_id: W4416156951
venue: arXiv
abstract_screenshot: coma-complementary-masking-and-hierarchical-dynamic-multi-window-self-attention.png
keywords:
  - masked autoencoder
  - hierarchical vision transformer
  - self-supervised learning
  - parameter efficiency
---

Masked Autoencoders (MAE) achieve self-supervised learning of image representations by randomly removing a portion of visual tokens and reconstructing the original image as a pretext task, thereby significantly enhancing pretraining efficiency and yielding excellent adaptability across downstream tasks. However, MAE and other MAE-style paradigms that adopt random masking generally require more pre-training epochs to maintain adaptability. Meanwhile, ViT in MAE suffers from inefficient parameter use due to fixed spatial resolution across layers. To overcome these limitations, we propose the Complementary Masked Autoencoders (CoMA), which employ a complementary masking strategy to ensure uniform sampling across all pixels, thereby improving effective learning of all features and enhancing the model's adaptability. Furthermore, we introduce DyViT, a hierarchical vision transformer that employs a Dynamic Multi-Window Self-Attention (DM-MSA), significantly reducing the parameters and FLOPs while improving fine-grained feature learning. Pre-trained on ImageNet-1K with CoMA, DyViT matches the downstream performance of MAE using only 12% of the pre-training epochs, demonstrating more effective learning. It also attains a 10% reduction in pre-training time per epoch, further underscoring its superior pre-training efficiency.
