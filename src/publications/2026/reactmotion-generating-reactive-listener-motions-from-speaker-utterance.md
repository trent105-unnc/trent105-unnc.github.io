---
_hidden: false
title: "ReactMotion: Generating Reactive Listener Motions from Speaker Utterance"
authors:
  - Luo, Cheng
  - Wu, Bizhu
  - Li, Bing
  - Ren, Jianfeng
  - Bai, Ruibin
  - Qu, Rong
  - Shen, Linlin
  - Ghanem, Bernard
authors_orcid:
  - null
  - 0000-0002-6783-6561
  - null
  - null
  - 0000-0003-1722-568X
  - null
  - 0000-0003-1420-0815
  - 0000-0002-5534-587X
year: 2026
doi: https://doi.org/10.48550/arxiv.2603.15083
openalex_id: W7138333338
venue: King Abdullah University of Science and Technology Repository (King Abdullah University of Science and Technology)
abstract_screenshot: reactmotion-generating-reactive-listener-motions-from-speaker-utterance.png
keywords:
  - nonverbal communication
  - emotion modeling
---

In this paper, we introduce a new task, Reactive Listener Motion Generation from Speaker Utterance, which aims to generate naturalistic listener body motions that appropriately respond to a speaker's utterance. However, modeling such nonverbal listener behaviors remains underexplored and challenging due to the inherently non-deterministic nature of human reactions. To facilitate this task, we present ReactMotionNet, a large-scale dataset that pairs speaker utterances with multiple candidate listener motions annotated with varying degrees of appropriateness. This dataset design explicitly captures the one-to-many nature of listener behavior and provides supervision beyond a single ground-truth motion. Building on this dataset design, we develop preference-oriented evaluation protocols tailored to evaluate reactive appropriateness, where conventional motion metrics focusing on input-motion alignment ignore. We further propose ReactMotion, a unified generative framework that jointly models text, audio, emotion, and motion, and is trained with preference-based objectives to encourage both appropriate and diverse listener responses. Extensive experiments show that ReactMotion outperforms retrieval baselines and cascaded LLM-based pipelines, generating more natural, diverse, and appropriate listener motions.
