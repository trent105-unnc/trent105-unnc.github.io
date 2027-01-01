---
_hidden: false
title: "BiPA: Bilevel Prompt Adaptation for Underwater Instance Segmentation"
authors:
  - Ma, Long
  - Zheng, Haoze
  - Mao, Yuhang
  - Liu, Jinyuan
  - Xu, Chengpei
  - Xue, Xinwei
  - Wang, Yi
  - He, Xiangjian
  - Wang, Weimin
authors_orcid:
  - null
  - null
  - null
  - null
  - null
  - 0000-0003-0082-3034
  - null
  - 0000-0001-8962-540X
  - null
year: 2026
doi: https://doi.org/10.1109/cvpr54509.2026.01004
openalex_id: W7241681632
venue: IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings - IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings
abstract_screenshot: bipa-bilevel-prompt-adaptation-for-underwater-instance-segmentation.png
keywords:
  - Segment Anything Model
  - bi-level optimization
  - prompt learning
  - domain adaptation
  - turbidity
  - cross-domain adaptation
  - Bayesian optimization
  - fine-tuning
---

Underwater instance segmentation is essential for fine-grained scene understanding. However, underwater imagery exhibits a strong domain gap from in-air vision due to severe degradation (e.g., turbidity). Consequently, despite its general segmentation ability, SAM degrades sharply underwater. In this work, we propose BiPA, which effectively adapts SAM to the underwater domain. To be concrete, we construct an underwater SAM with dual prompts and introduce a foreground-attentive injection block to enhance local foreground representation. We formulate dense prompt learning as a bilevel optimization, explicitly capturing the mutual dependency between prompt and model. To make this tractable, we design a two-stage learning strategy. The first stage adapts the dense prompt itself, updating it with Bayesian optimization to learn efficiently. The second stage fine-tunes the model parameters under the frozen optimized prompt, which finally enables effective cross-domain adaptation. Extensive experiments and analyses verify the superiority and efficiency of BiPA. The code is publicly available at https://github.com/ZeAstra/BiPA.
