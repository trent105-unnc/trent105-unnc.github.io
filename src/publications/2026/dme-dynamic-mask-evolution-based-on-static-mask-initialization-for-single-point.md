---
_hidden: false
title: "DME: Dynamic Mask Evolution Based on Static Mask Initialization for Single-Point Supervised Infrared Small Target Detection"
authors:
  - Cao, Zhe
  - Deng, Xiaoheng
  - He, Feixiang
  - Zhang, Dawei
  - Gui, Jinsong
  - He, Xiangjian
authors_orcid:
  - 0000-0002-8252-9201
  - 0000-0003-2740-8025
  - 0009-0000-9475-6834
  - 0000-0002-0841-7826
  - 0000-0001-9399-9092
  - 0000-0001-8962-540X
year: 2026
doi: https://doi.org/10.1109/tim.2026.3736114
openalex_id: W7214212030
venue: IEEE Transactions on Instrumentation and Measurement
abstract_screenshot: 
keywords:
  - infrared small target detection
  - infrared imaging
---

In recent years, significant progress has been made in training convolutional neural networks (CNNs) for infrared small target detection (IRSTD). Due to the high cost of pixel-level annotations, increasing attention has been directed toward single-point supervision to reduce labeling effort. However, training with only single-point supervision often leads to severe anomalous mapping degeneration and unstable predictions. In addition, existing mask evolution methods usually lack effective stopping mechanisms and reliable erroneous-pixel filtering strategies, which may cause excessive mask expansion and cumulative errors. To address these issues, we propose a dynamic mask evolution (DME) framework based on static mask initialization. In particular, we first expand single-point annotations into initial masks before training by leveraging prior knowledge and intrinsic target characteristics. This step provides a stronger supervision signal, substantially alleviates anomalous mapping degeneration, and stabilizes network optimization. On this basis, during training, we further introduce an adaptive threshold to progressively select high-confidence pixels for mask evolution, and design a gradient-based mask edge filtering strategy to suppress erroneous pixels and maintain clearer boundaries. Experimental results show that our method achieves more than 90 % of the fully supervised performance in terms of intersection over union (IoU) on average while demonstrating strong target detection performance under single-point supervision.
