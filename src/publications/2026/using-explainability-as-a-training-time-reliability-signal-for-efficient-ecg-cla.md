---
_hidden: false
title: Using Explainability as a Training-Time Reliability Signal for Efficient ECG Classification
authors:
  - Dangeti, Veerendhra Kumar
  - Gu, Xiao
  - Weng, Ying
  - Gowda, Shreyank Narayana
authors_orcid:
  - null
  - 0000-0002-3015-5818
  - 0000-0003-4338-713X
  - 0000-0002-4975-0705
year: 2026
doi: https://doi.org/10.48550/arxiv.2606.12252
openalex_id: W7164389218
venue: arXiv
abstract_screenshot: using-explainability-as-a-training-time-reliability-signal-for-efficient-ecg-cla.png
keywords:
  - ECG classification
  - explainability
  - Grad-CAM
  - training cost reduction
  - uncertainty estimation
  - attention maps
  - Earth Resources Technology Satellite
---

Training deep neural networks for clinical time-series analysis is computationally demanding, yet many healthcare settings lack the resources required for repeated model development and deployment. This challenge is particularly evident in electrocardiogram classification, where large datasets and long training schedules make efficiency practically important. Progressive Data Dropout reduces training cost by excluding samples from gradient updates once they are learned, but it relies on model confidence and may retain samples that are difficult due to noise or ambiguity rather than useful signal. In this work, we introduce ERTS, an explainability-based reliability training signal for efficient ECG classification. ERTS uses explanation quality during training to distinguish between informative and unreliable uncertainty. Building on progressive data selection, we compute Grad-CAM attention maps for candidate samples and derive a focus score that measures whether model predictions are supported by coherent and localised patterns. Samples with low focus are filtered out, while those with meaningful attention are prioritised for gradient updates. We evaluate ERTS across three ECG datasets and multiple backbone architectures, showing consistent improvements in macro-F1 alongside reduced effective training cost. These results suggest that explanation quality can serve as a practical signal for improving both efficiency and reliability in clinical time-series learning. Code will be released.
