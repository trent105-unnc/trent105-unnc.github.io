---
_hidden: false
title: "MorphText: Deep Morphology Regularized Accurate Arbitrary-Shape Scene Text Detection"
authors:
  - Xu, Chengpei
  - Jia, Wenjing
  - Wang, Ruomei
  - Luo, Xiaonan
  - He, Xiangjian
authors_orcid:
  - 0000-0001-8860-7701
  - 0000-0002-0940-3338
  - 0000-0002-2712-4412
  - 0000-0002-0751-5045
  - 0000-0001-8962-540X
year: 2022
doi: https://doi.org/10.1109/tmm.2022.3172547
openalex_id: W4285263829
venue: IEEE Transactions on Multimedia
abstract_screenshot: morphtext-deep-morphology-regularized-accurate-arbitrary-shape-scene-text-detect.png
keywords:
  - Computer science
  - Artificial intelligence
  - Text detection
  - Pattern recognition (psychology)
  - Benchmark (surveying)
  - Deep learning
  - Feature extraction
  - Process (computing)
  - Embedding
  - Closing (real estate)
  - Orientation (vector space)
  - Shape analysis (program analysis)
  - Mathematical morphology
  - Image processing
  - Image (mathematics)
  - Geometry
  - Mathematics

---

Bottom-up text detection methods play an important role in arbitrary-shape scene text detection but there are two restrictions preventing them from achieving their great potential, i.e., 1) the accumulation of false text segment detections, which affects subsequent processing, and 2) the difficulty of building reliable connections between text segments. Targeting these two problems, we propose a novel approach, named ``MorphText", to capture the regularity of texts by embedding deep morphology for arbitrary-shape text detection. Towards this end, two deep morphological modules are designed to regularize text segments and determine the linkage between them. First, a Deep Morphological Opening (DMOP) module is constructed to remove false text segment detections generated in the feature extraction process. Then, a Deep Morphological Closing (DMCL) module is proposed to allow text instances of various shapes to stretch their morphology along their most significant orientation while deriving their connections.Extensive experiments conducted on four challenging benchmark datasets (CTW1500, Total-Text, MSRA-TD500 and ICDAR2017) demonstrate that our proposed MorphText outperforms both top-down and bottom-up state-of-the-art arbitrary-shape scene text detection approaches.
