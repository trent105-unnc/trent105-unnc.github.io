---
_hidden: false
title: "LP 2 DH: A Locality-Preserving Pixel-Difference Hashing Framework for Dynamic Texture Recognition"
authors:
  - Ding, Ruxin
  - Ren, Jianfeng
  - Yu, Heng
  - Li, Jiawei
  - Jiang, Xudong
authors_orcid:
  - null
  - 0000-0003-4619-6590
  - 0000-0002-0305-2135
  - 0000-0003-4685-2615
  - 0000-0002-9104-2315
year: 2026
doi: https://doi.org/10.1109/tip.2026.3718418
openalex_id: W7172485476
venue: IEEE Transactions on Image Processing
abstract_screenshot: lp-2-dh-a-locality-preserving-pixel-difference-hashing-framework-for-dynamic-tex.png
keywords:
  - dynamic texture recognition
  - binary code learning
  - dictionary learning
---

Spatiotemporal Local Binary Pattern (STLBP) is a widely used dynamic texture descriptor, but it suffers from extremely high dimensionality. To tackle this, STLBP features are often extracted on three orthogonal planes, which sacrifice inter-plane correlation. In this work, we propose a Locality-Preserving Pixel-Difference Hashing (LP2DH) framework that jointly encodes pixel differences in the full spatiotemporal neighborhood. LP2DH transforms Pixel-Difference Vectors (PDVs) into compact binary codes with maximal discriminative power. Furthermore, we incorporate a locality-preserving embedding to maintain the PDVs' local structure before and after hashing. Then, a curvilinear search strategy is utilized to jointly optimize the hashing matrix and binary codes via gradient descent on the Stiefel manifold. After hashing, dictionary learning is applied to encode the binary vectors into codewords, and the resulting histogram is utilized as the final feature representation. The proposed LP2DH achieves state-of-the-art performance on three major dynamic texture recognition benchmarks: 99.80% against DT-GoogleNet's 98.93% on UCLA, 98.52% against HoGF3D's 97.63% on DynTex++, and 96.19% compared to STS's 95.00% on YUPENN. The source code is available at: https://github.com/drx770/LP2DH.
