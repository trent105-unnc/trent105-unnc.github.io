---
_hidden: false
title: A Performance-Guided Framework for retinal vessel segmentation
authors:
  - Liu, Ziyu
  - He, Xiangjian
  - Chen, Xin
  - Jia, Fucang
  - He, Maggie M.
  - Wang, Yi
  - Zhou, Shoujun
authors_orcid:
  - 0009-0005-6586-7662
  - 0000-0001-8962-540X
  - 0000-0002-3685-0854
  - 0000-0003-0075-979X
  - 0000-0002-2117-9607
  - 0000-0002-2724-7834
  - 0000-0003-3232-6796
year: 2026
doi: https://doi.org/10.1016/j.knosys.2026.116958
openalex_id: W7208715228
venue: Knowledge-Based Systems
abstract_screenshot: 
keywords:
  - retinal vessel segmentation
  - Dice score
  - knowledge distillation
  - U-Net
  - fundus images
---

Accurate retinal vessel segmentation requires reliable delineation of fine and low-contrast vascular structures. However, conventional supervised training often treats all image regions equally despite substantial spatial variations in segmentation performance. To address this limitation, we propose a Performance-Guided Framework (PGF) for retinal vessel segmentation. PGF first trains a baseline model and estimates patch-level segmentation performance using Dice scores. Based on the resulting performance ranking, a performance-guided data reconstruction strategy selectively masks high-performing regions, thereby focusing training on more challenging areas. Then, the optimization stage employs a dual-objective learning scheme, combining direct segmentation supervision on retained regions with selective knowledge distillation on masked regions to preserve prediction consistency. Extensive experiments on four public retinal vessel datasets (DRIVE, STARE, CHASE_DB1, and ROSSA) demonstrate its effectiveness. Using a standard U-Net backbone, PGF achieves Dice scores of 79.57%, 77.55%, 76.44%, and 91.01%, respectively, outperforming competing methods across all datasets. Moreover, PGF consistently improves multiple backbone networks and enables a standard U-Net to achieve performance comparable to, or better than, substantially more complex architectures without introducing additional inference overhead. These results demonstrate that PGF is an effective, generalizable, and architecture-agnostic training framework for retinal vessel segmentation.
