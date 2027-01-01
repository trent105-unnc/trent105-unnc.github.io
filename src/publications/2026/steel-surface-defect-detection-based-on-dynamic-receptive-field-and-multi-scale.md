---
_hidden: false
title: Steel surface defect detection based on dynamic receptive field and multi-scale features fusion
authors:
  - Zhang, Hongkai
  - Song, Xue
  - Yao, Yuan
  - Fan, Xinggang
  - Chen, Jianan
  - Chan, Sixian
  - Li, Chao
  - Zhou, Xiaolong
authors_orcid:
  - 0000-0002-5309-1984
  - 0000-0003-0324-277X
  - 0000-0002-2705-6245
  - null
  - null
  - 0000-0001-8916-1174
  - null
  - null
year: 2026
doi: https://doi.org/10.1038/s41598-026-70164-7
openalex_id: W4416190461
venue: Scientific Reports
abstract_screenshot: steel-surface-defect-detection-based-on-dynamic-receptive-field-and-multi-scale.png
keywords:
  - steel surface defect detection
  - dynamic receptive field
  - multi-scale feature fusion
  - object detection
  - YOLO
  - real-time inference
  - industrial inspection
---

Steel surface defect detection is vital for guaranteeing product quality in contemporary manufacturing. However, traditional steel surface defect detection algorithms often face challenges due to insufficient resilience in feature extraction under complex backgrounds. To address this, we present a framework for defect detection which boosts feature extraction through a multi-path optimization strategy, markedly enhancing both accuracy and efficiency. Firstly, we introduce a dynamic receptive field (DRF) module which employs the spatial kernel selection mechanism to enable the network for dynamic perception according to defect scales. Meanwhile, a multi-scale feature fusion (MFF) module is designed to combine shallow and deep contextual information, minimizing information loss and enhancing feature representation. Finally, comprehensive experiments on the GC10-DET, NEU-DET, and APDDD datasets show that our model achieves a mean average precision of 71.4%, 82.0%, and 68.3%, respectively, outperforming the compared methods while maintaining a compact computational profile and real-time inference on the tested NVIDIA A10 platform. The source codes are at https://github.com/ssjddb/DM-YOLO.git.
