---
_hidden: false
title: Action Recognition in RGB-D Videos via an End-to-End Cross-Modal Attention Transformer
authors:
  - Ma, Yujun
  - Zhou, Benjia
  - Zhang, Hong
  - Zhang, Xizheng
  - He, Xiangjian
  - Wang, Ruili
authors_orcid:
  - 0000-0002-8014-0067
  - 0000-0003-4883-5552
  - 0000-0003-1206-9841
  - 0000-0003-2261-5973
  - 0000-0001-8962-540X
  - 0000-0001-7117-2772
year: 2026
doi: https://doi.org/10.1109/tcsvt.2026.3674923
openalex_id: W7137823325
venue: IEEE Transactions on Circuits and Systems for Video Technology
abstract_screenshot: 
keywords:
  - human action recognition
  - RGB-D video
  - cross-modal attention
  - transformer models
  - multimodal fusion
  - spatio-temporal representation
  - class token
  - end-to-end learning
  - computational complexity reduction
---

Recognizing actions in RGB-D videos necessitates an in-depth understanding of spatial and temporal information from both RGB and depth modalities, as well as an efficient fusion of these data streams. Existing late fusion approaches often suffer from modality collapse due to high semantic similarity between modalities, where the fusion diminishes the distinct contributions of each modality and compromises overall effectiveness. In this context, we propose a novel End-to-end Cross-Modal Attention Transformer (E-CMAT) model. Our model processes RGB and depth inputs through two distinct expert encoders that utilize factorized spatio-temporal representations to capture dimension-independent features, enhancing motion understanding. The extracted RGB and depth tokens are subsequently fused via our innovative cross-modal attention, which is applied iteratively to ensure a robust integration that accentuates critical patterns and discrepancies between the modalities, thereby facilitating more precise action recognition. Our cross-modal attention utilizes one class token per expert for inter-expert information exchange, focusing attention on salient features and fostering synergistic predictions while reducing computational complexity from quadratic to linear. Furthermore, extensive experiments conducted on widely used benchmark datasets, such as NTU RGB-D 60, NTU RGB-D 120, and THU-READ, demonstrate the favorable performance of E-CMAT compared to state-of-the-art models.
