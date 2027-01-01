---
_hidden: false
title: "From Micro to Macro: Multi‐Scale Lesion Perception for Interpretable Weakly‐Supervised Diabetic Retinopathy Grading"
authors:
  - Chan, Sixian
  - Wang, Zehong
  - Yao, Yuan
  - Li, Chao
  - Wang, Yalin
  - Hao, Pengyi
  - Bai, Cong
authors_orcid:
  - 0000-0001-8916-1174
  - null
  - 0000-0002-2705-6245
  - 0000-0001-6340-9960
  - 0000-0002-6241-735X
  - 0000-0002-1515-3937
  - 0000-0002-6177-3862
year: 2026
doi: https://doi.org/10.1049/ipr2.70458
openalex_id: W7204036834
venue: IET Image Processing
abstract_screenshot: 
keywords:
  - diabetic retinopathy grading
  - weakly supervised learning
  - fundus images
  - lesion localization
  - long-range dependencies
  - interpretability
  - activation maps
---

Diabetic retinopathy (DR) grading from fundus images remains a challenging task, particularly under weak supervision where pixel‐level annotations are unavailable. Existing methods often struggle to capture the diverse, multi‐scale lesions and their complex global inter‐dependencies simultaneously. To address this, we propose a novel micro‐to‐macro weakly‐supervised framework. Our approach features a multi‐level lesion‐aware module that integrates features from shallow to deep layers for comprehensive lesion localization. A lesion relation modelling module then captures long‐range dependencies among the identified lesions. Furthermore, we introduce a class‐aware label smoothing loss that incorporates the ordinal relationship between DR grades into the optimization. Extensive experiments on public datasets demonstrate that our framework achieves state‐of‐the‐art performance. More importantly, the generated lesion activation maps show high clinical concordance with expert annotations, validating the model's superior interpretability and its potential for reliable automated DR screening.
