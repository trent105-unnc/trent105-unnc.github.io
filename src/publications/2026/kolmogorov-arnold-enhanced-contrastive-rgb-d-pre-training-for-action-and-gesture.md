---
_hidden: false
title: Kolmogorov-Arnold Enhanced Contrastive RGB-D Pre-Training for Action and Gesture Recognition
authors:
  - Zhang, Hong
  - Ma, Yujun
  - Liu, Mingzhe
  - Li, Dongfen
  - He, Xiangjian
  - Jiang, Min
  - Wang, Ruili
authors_orcid:
  - 0000-0003-1206-9841
  - 0000-0002-8014-0067
  - 0000-0001-7054-997X
  - 0000-0002-3892-4546
  - 0000-0001-8962-540X
  - 0000-0003-2946-6974
  - 0000-0001-7117-2772
year: 2026
doi: https://doi.org/10.1109/tetci.2026.3752791
openalex_id: W7239807779
venue: IEEE Transactions on Emerging Topics in Computational Intelligence
abstract_screenshot: 
keywords:
  - gesture recognition
  - cross-modal contrastive learning
  - pre-training
---

Action and gesture recognition is a fundamental yet challenging task in human-centered video understanding, owing to the complexity of fine-grained motion patterns and large intra-class variations. Although cross-modal contrastive learning has achieved remarkable success across various domains, its application to RGB-D action and gesture recognition remains underexplored. Since RGB and depth modalities are naturally complementary, contrastive learning offers a principled means to exploit their shared structure while preserving modality-specific features. Nevertheless, two key challenges persist: (i) How to design a contrastive RGB-D pre-training framework that thoroughly captures the complementary relationship between RGB appearance and depth geometry without textual supervision? (ii) How to enable visual encoders to adaptively model complex intra-modal spatio-temporal dynamics while supporting fine-grained semantic alignment across modalities? To address these challenges, we propose Motion-aware Contrastive RGB-Depth Pre-training (MCRDP), a framework in which two visual encoders jointly learn rich representations from paired RGB and depth inputs. Within this framework, we introduce a motion-aware Kolmogorov-Arnold Layer (mKAL) enhanced Decomposed Spatio-Temporal (DST) encoder as the visual backbone. The mKAL replaces standard MLPs in Transformers with spline-based temporal-wise and channel-wise layers, enabling flexible modeling of fine-grained intra-modal semantics across spatial and temporal dimensions. Extensive experiments on three benchmarks, namely NTU RGB-D 60, NTU RGB-D 120, and IsoGD, demonstrate that MCRDP achieves superior performance and strong generalization in both RGB-D action and gesture recognition.
