---
_hidden: false
title: "AGT-Diff: Anatomy-Guided Multimodal Adaptive Diffusion for Temporally-Aware PET Denoising"
authors:
  - Hu, Jingxi
  - Yang, Jiaqi
  - He, Xiangjian
  - Hu, Yingying
  - Hu, Zhanli
authors_orcid:
  - 0000-0003-4564-710X
  - 0000-0002-6407-1591
  - 0000-0001-8962-540X
  - null
  - 0000-0003-0618-6240
year: 2025
doi: https://doi.org/10.1109/bibm66473.2025.11356433
openalex_id: W7126075896
venue: IEEE International Conference on Bioinformatics and Biomedicine (BIBM)
abstract_screenshot: 
keywords:
  - PET-CT fusion
  - adaptive diffusion
  - whole-body PET/CT
---

Positron emission tomography (PET) is essential in clinical imaging but limited by long scan times and radiation exposure. Enhancing low-dose PET (LDPET) images is vital for reducing patient burden while maintaining diagnostic reliability. Existing denoising methods either ignore anatomical information from CT or over-integrate it, leading to poor generalization and PET signal distortion. We propose AGT-Diff—Anatomy-Guided Multimodal Adaptive Diffusion for temporally-aware PET denoising. AGT-Diff introduces two key modules. The Anatomy-Guided Multimodal Adaptive Fusion (AGMA) module selectively incorporates CT-derived structural priors through learnable soft fusion, preserving PET-specific metabolic patterns. The Progressive Time-Aware Supervision (PTA) module aligns intermediateduration PET scans with diffusion steps via signal-to-noise-ratio scheduling, enabling realistic and duration-adaptive denoising. Extensive experiments on whole-body PET/CT datasets demonstrate that AGT-Diff surpasses state-of-the-art methods in quantitative accuracy and structural fidelity while reducing dependence on paired high-dose data. Its fast inference and adaptive multimodal design make AGT-Diff a practical and generalizable framework for clinical PET enhancement.
