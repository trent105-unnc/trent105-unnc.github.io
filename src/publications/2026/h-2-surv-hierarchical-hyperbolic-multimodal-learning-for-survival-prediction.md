---
_hidden: false
title: "H 2 -Surv: Hierarchical Hyperbolic Multimodal Learning for Survival Prediction"
authors:
  - Yang, Jiaqi
  - Chen, Wenting
  - He, Xiangjian
  - Li, Yuanbai
  - Yang, Sen
  - Shen, Linlin
  - Xing, Xiaohan
authors_orcid:
  - 0000-0002-2071-2457
  - 0000-0002-7457-9540
  - 0000-0001-8962-540X
  - null
  - 0000-0002-0639-4122
  - 0000-0003-1420-0815
  - 0000-0002-9992-3387
year: 2026
doi: https://doi.org/10.1109/cvpr54509.2026.02642
openalex_id: W7241915173
venue: IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings - IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings
abstract_screenshot: h-2-surv-hierarchical-hyperbolic-multimodal-learning-for-survival-prediction.png
keywords:
  - cancer survival prediction
  - multimodal learning
  - histopathological images
  - genomic data
  - hyperbolic space
  - whole slide images
  - gene pathways
---

Cancer survival prediction through multimodal learning that combines histopathology images with genomic data represents a promising research direction. However, current approaches still suffer from two key limitations. First, most methods operate in a Euclidean feature space, which makes it difficult to capture the intrinsic hierarchies in histopathology, where information is organized from patches to whole-slide images to patients, and in genomics, where it progresses from genes to pathways to patients. Second, they typically discretize survival times into coarse risk intervals, neglecting fine-grained ordinal relationships among samples within the same interval and thus failing to capture the continuous ranking characteristics of survival outcomes. To address these issues, we propose \ourmethod, a hyperbolic hierarchical multimodal learning framework for survival prediction. H2-SurvNet first employs a **hyperbolic hierarchical information modeling** (H2IM) module that maps multimodal features into a shared hyperbolic space and explicitly encodes intra-modal and inter-modal hierarchies across patches, WSIs, patients, genes, and pathways. On top of this representation, we design a **Temporal Ordinal Contrastive learning** (TOCL) module that models the temporal progression of survival outcomes by enforcing ordinal risk ordering through contrastive objectives, thereby promoting continuity in the learned risk scores. Extensive experiments on heterogeneous cohorts from TCGA, CPTAC, and NLST demonstrate that H2-SurvNet consistently outperforms state-of-the-art multimodal survival prediction methods and exhibits strong robustness and generalization across diverse data distributions. Source code will be released upon acceptance.
