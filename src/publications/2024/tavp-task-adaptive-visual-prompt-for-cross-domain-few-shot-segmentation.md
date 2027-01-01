---
_hidden: false
title: "TAVP: Task-Adaptive Visual Prompt for Cross-domain Few-shot Segmentation"
authors:
  - Yang, Jiaqi
  - Zhang, Yaning
  - Hu, Jingxi
  - He, Xiangjian
  - Shen, Linlin
  - Qiu, Guoping
authors_orcid:
  - null
  - 0000-0001-8442-2777
  - null
  - 0000-0001-8962-540X
  - 0000-0003-1420-0815
  - null
year: 2024
doi: https://doi.org/10.48550/arxiv.2409.05393
openalex_id: W4403618059
venue: arXiv
abstract_screenshot: tavp-task-adaptive-visual-prompt-for-cross-domain-few-shot-segmentation.png
keywords:
  - Segment Anything Model
  - visual prompts
  - multi-level feature fusion
  - domain adaptation
---

While large visual models (LVM) demonstrated significant potential in image understanding, due to the application of large-scale pre-training, the Segment Anything Model (SAM) has also achieved great success in the field of image segmentation, supporting flexible interactive cues and strong learning capabilities. However, SAM's performance often falls short in cross-domain and few-shot applications. Previous work has performed poorly in transferring prior knowledge from base models to new applications. To tackle this issue, we propose a task-adaptive auto-visual prompt framework, a new paradigm for Cross-dominan Few-shot segmentation (CD-FSS). First, a Multi-level Feature Fusion (MFF) was used for integrated feature extraction as prior knowledge. Besides, we incorporate a Class Domain Task-Adaptive Auto-Prompt (CDTAP) module to enable class-domain agnostic feature extraction and generate high-quality, learnable visual prompts. This significant advancement uses a unique generative approach to prompts alongside a comprehensive model structure and specialized prototype computation. While ensuring that the prior knowledge of SAM is not discarded, the new branch disentangles category and domain information through prototypes, guiding it in adapting the CD-FSS. Comprehensive experiments across four cross-domain datasets demonstrate that our model outperforms the state-of-the-art CD-FSS approach, achieving an average accuracy improvement of 1.3\% in the 1-shot setting and 11.76\% in the 5-shot setting.
