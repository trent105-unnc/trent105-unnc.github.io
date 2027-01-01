---
_hidden: false
title: Subtle motion perception via memory spatial mamba for video camouflaged object detection
authors:
  - Jiang, Tao
  - Wang, Yi
  - He, Xiangjian
  - Liao, Bolin
authors_orcid:
  - 0009-0002-0203-2877
  - null
  - 0000-0001-8962-540X
  - 0000-0001-9036-2723
year: 2026
doi: https://doi.org/10.1016/j.neucom.2026.135469
openalex_id: W7223471596
venue: Neurocomputing
abstract_screenshot: 
keywords:
  - motion perception
  - temporal redundancy
---

Video Camouflaged Object Detection (VCOD) aims to segment objects that visually blend into their surroundings. In video scenarios, camouflaged objects are characterized by subtle and intermittent motion, whereas adjacent frames contain substantial temporal redundancy. Thus, the central temporal-modeling challenge is not to accumulate dense historical observations indiscriminately, but to preserve compact, non-redundant cues that can guide current-frame inference. To this end, we propose Subtle Motion Perception via Memory Spatial Mamba (SMP-Mamba), a flow-free VCOD framework for redundancy-aware temporal modeling. Its Memory Spatial Mamba retrieves historical memory and injects the readout into the recurrent spatial update of the current frame. A Similarity-Guided Memory Bank selectively retains non-redundant historical descriptors for subsequent inference. To recover fine details and sharpen boundaries in low-contrast scenes, we further use a Multi-Scale Triplet Encoder and an Amplify Decoder with multi-granularity refinement and cross-scale enhancement. Experiments on CAD and MoCA-Mask-TE show that SMP-Mamba ranks first on all five reported metrics on CAD and achieves the best or tied-best results on four of five metrics on MoCA-Mask-TE among the compared methods. Additional zero-shot evaluation on six VSOD benchmarks is included only as an auxiliary transferability probe.
