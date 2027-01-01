---
_hidden: false
title: "ATP-CLIP: A Few-Shot Vision–Language Framework for Automated Atypical Behavior Analysis in Autism Spectrum Disorder"
authors:
  - Xing, Chang
  - Zhang, Han
  - He, Xiangjian
  - Sun, Xu
  - Hua, Xiuping
  - Hu, Yuqi
authors_orcid:
  - null
  - 0000-0002-6645-8810
  - null
  - null
  - 0000-0002-9989-7668
  - null
year: 2026
doi: https://doi.org/10.1109/jbhi.2026.3734505
openalex_id: W7214213364
venue: IEEE Journal of Biomedical and Health Informatics
abstract_screenshot: 
keywords:
  - autism spectrum disorder
  - few-shot learning
  - vision-language models
  - automated behavior analysis
---

Early diagnosis of Autism Spectrum Disorder (ASD) significantly improves long-term developmental outcomes. However, clinical evaluations often suffer from delays and inconsistencies due to subjective judgments, labor-intensive processes, and the subtlety of atypical be havioral manifestations. Existing video-based approaches mainly focus on short, pre-segmented clips, limiting the scalability of temporal models and hindering generalization to real-world clinical scenarios. To address these chal lenges, we introduce the first Multimodal Vision-Language dataset for ASD (MVLASD), which collects long-form nat uralistic play video sessions with preschool-aged autistic children. MVLASD comprises 480 minutes of video anno tated with hierarchical clinician descriptions covering five categories of atypical behaviors. Building on MVLASD, we propose ATP-CLIP, a novel vision-language framework with few-shot adaptation for automated ASD behavior classifica tion and retrieval. ATP-CLIP integrates dual CLIP-based en coders and a Temporal Attention Pooling (TAP) mechanism to capture long-range video context, while leveraging hier archical text prompts to align visual patterns with clinical descriptions. Experimental results demonstrate that ATP CLIP achieves state-of-the-art performance across multiple tasks: 89.7% accuracy in standard classification on the SSBD dataset and 87.92% in few-shot classification on our MVLASD dataset. Furthermore, it demonstrates robust cross-modal alignment capabilities, attaining a video-to text retrieval R@1 score of 65.1% and a text-to-video retrieval R@1 score of 63.5%. These results validate ATP CLIP's capacity to detect various types of atypical ASD behaviors from limited data, highlighting its promise for scalable, objective support in ASD screening and clinical interpretation.
