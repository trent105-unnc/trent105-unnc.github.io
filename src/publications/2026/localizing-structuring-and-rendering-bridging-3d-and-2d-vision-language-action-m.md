---
_hidden: false
title: "Localizing, Structuring, and Rendering: Bridging 3D and 2D Vision-Language-Action Models for Robotic Manipulation"
authors:
  - Zhao, Yunlong
  - Deng, Xiaoheng
  - Cao, Yichao
  - Chen, Yi
  - He, Xiangjian
  - You, Shan
  - Yang, Shuo
  - Fan, Lei
  - Wang, Fei
  - Su, Xiu
authors_orcid:
  - 0000-0001-5019-5414
  - 0000-0003-2740-8025
  - null
  - 0000-0002-5432-7354
  - 0000-0001-8962-540X
  - 0000-0003-1964-0430
  - null
  - 0000-0003-4244-0971
  - null
  - null
year: 2026
doi: https://doi.org/10.1109/cvpr54509.2026.01943
openalex_id: W7241729637
venue: IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings - IEEE Computer Society Conference on Computer Vision and Pattern Recognition/Proceedings
abstract_screenshot: localizing-structuring-and-rendering-bridging-3d-and-2d-vision-language-action-m.png
keywords:
  - vision-language-action models
  - robotic manipulation
  - differentiable rendering
  - spatial reasoning
  - backpropagation
  - occlusion handling
  - cluttered environments
  - spatial grounding
---

Robotic manipulation in complex 3D environments requires unifying spatial reasoning with intuitive visual perception, which is a capability that current Vision-Language-Action paradigms address separately. While 3D VLAs excel in geometric and physical reasoning, they lack intuitive, image-level understanding and dense visual semantics; conversely, 2D VLAs (even with depth image) provide rich visual intuition and semantic continuity but miss explicit spatial global grounding. We introduce DiffRender-VLA, a differentiable rendering–based framework that bridges 3D and 2D Vision-Language-Action models through gradient-consistent visual mediation. It generates differentiable images by localizing the next end-effector target with a world-aligned cube marker, differentiably structuring surrounding geometry whose color encodes spatial relations to the marker, and rendering adaptive viewpoints optimized to reveal the target–environment spatial relationships. These differentiable images serve as visual bridges, embedding spatial semantics while allowing gradients from 2D VLAs to backpropagate into 3D representations, thereby coupling geometric reasoning with visual perception. This closed differentiable loop unifies reasoning and perception, substantially improving performance under occlusion, clutter, and complex spatial manipulation tasks, achieving average improvements of +12.1% over state-of-the-art methods. Codes are available at https://github.com/zyl123456aB/DIFFVLA.
