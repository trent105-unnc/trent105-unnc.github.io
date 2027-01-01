---
_hidden: false
title: "SP-Det: Self-prompted dual-text fusion for generalized multi-label lesion detection"
authors:
  - Xu, Qing
  - Wang, Yanqian
  - He, Xiangjian
  - Li, Yue
  - Zhang, Yixuan
  - Qu, Rong
  - Duan, Wenting
  - Chen, Zhen
authors_orcid:
  - 0000-0001-6898-0269
  - 0009-0000-9435-136X
  - 0000-0001-8962-540X
  - 0000-0002-6908-3591
  - 0009-0000-9636-6397
  - 0000-0001-8318-7509
  - 0000-0001-9665-4890
  - 0000-0003-0255-6435
year: 2026
doi: https://doi.org/10.1016/j.knosys.2026.115792
openalex_id: W7136958276
venue: Knowledge-Based Systems
abstract_screenshot: sp-det-self-prompted-dual-text-fusion-for-generalized-multi-label-lesion-detecti.png
keywords:
  - self-prompting
  - chest diseases
---

Automated lesion detection in chest X-rays has demonstrated significant potential for improving clinical diagnosis by precisely localizing pathological abnormalities. While recent promptable detection frameworks have achieved remarkable accuracy in target localization, existing methods typically rely on manual annotations as prompts, which are labor-intensive and impractical for clinical applications. To address this limitation, we propose SP-Det, a novel self-prompted detection framework that automatically generates rich textual context to guide multi-label lesion detection without requiring expert annotations. Specifically, we introduce an expert-free dual-text prompt generator (DTPG) that leverages two complementary textual modalities: semantic context prompts that capture global pathological patterns and disease beacon prompts that focus on disease-specific manifestations. Moreover, we devise a bidirectional feature enhancer (BFE) that synergistically integrates comprehensive diagnostic context with disease-specific embeddings to significantly improve feature representation and detection accuracy. Extensive experiments on two chest X-ray datasets with diverse thoracic disease categories demonstrate that our SP-Det framework outperforms state-of-the-art detection methods while completely eliminating the dependency on expert-annotated prompts compared to existing promptable architectures.
