---
_hidden: false
title: "BraTS-Pathology 2024: Insights and Future Directions Informed by the AI-RANO & RANO-RGP Effort to Assess Glioblastoma Heterogeneity"
authors:
  - Thakur, Siddhesh Pravin
  - Malec, Sylwia
  - Pitarch, Carla
  - Linardos, Akis
  - Innani, Shubham
  - Adap, Sanyukta
  - Faghani, Shahriar
  - Moassefi, Mana
  - Nasrallah, MacLean P.
  - Ahrendsen, Jared T.
  - Barresi, Valeria
  - Gubbiotti, Maria A.
  - Lopez, Giselle Yvette
  - Lucas, Calixto‐Hope G.
  - Chung, Verena
  - Karargyris, Alexandros
  - Kassem, Hasan
  - Miller, Michael
  - Pati, Sarthak
  - Baheti, Bhakti
  - Wodziński, Marek
  - Müller, Henning
  - Zhang, Juexin
  - Weng, Ying
  - Chen, Ke
  - Kumar, Rithik
  - Vinit, Vinit
  - Arora, Madhav
  - Dhingra, Twinkle
  - Zahra, Syed Rameem
  - Gupta, Ankur
  - Sandino, Álvaro Andrés
  - Tiwari, Pallavi
  - Cooper, Lee A.D.
  - Huse, Jason T.
  - Bell, Robert
  - Bakas, Spyridon
authors_orcid:
  - 0000-0003-4807-2495
  - 0000-0002-3603-9930
  - null
  - 0000-0002-5470-1908
  - 0000-0003-3616-0308
  - 0009-0006-3639-0911
  - 0000-0003-3275-2971
  - 0000-0002-0111-7791
  - 0000-0003-4861-0898
  - 0000-0002-9309-6544
  - 0000-0001-7086-1920
  - 0000-0003-2246-7958
  - 0000-0001-5435-6668
  - 0000-0002-8347-9592
  - 0000-0002-5622-7998
  - 0000-0002-1930-3410
  - 0000-0001-5830-8890
  - null
  - 0000-0003-2243-8487
  - 0000-0001-5475-3903
  - 0000-0002-8076-6246
  - 0000-0001-6800-9878
  - 0000-0002-1826-1140
  - 0000-0003-4338-713X
  - 0000-0003-2882-9358
  - null
  - null
  - 0009-0001-4940-9531
  - 0009-0002-5157-0014
  - 0000-0002-6416-2143
  - 0000-0001-5917-2382
  - null
  - 0000-0001-9477-4856
  - 0000-0002-3504-4965
  - 0000-0003-4514-0640
  - 0000-0003-0427-2567
  - 0000-0001-8734-6482
year: 2025
doi: https://doi.org/10.1093/neuonc/noaf201.1200
openalex_id: W4416085640
venue: Neuro-Oncology
abstract_screenshot: 
keywords:
  - glioblastoma
  - neuropathology
  - ground truth annotation
  - interobserver variability
  - pseudopalisading necrosis
  - microvascular proliferation
  - foundation models
  - histopathology image analysis
---

INTRODUCTION Glioblastoma is the most common malignant adult brain tumor with poor prognosis, largely due to its heterogeneous landscape. The AI-RANO and RANO-RGP groups organized the BraTS-Pathology 2024 challenge, providing a publicly-available dataset and a benchmarking environment for AI models to automatically identify six clinically-relevant histopathologic sub-regions in H&E-stained whole slide images (WSIs). METHODS We reclassified the TCGA-GBM and TCGA-LGG data according to the WHO 2021 criteria and identified diagnostic WSIs of 188 glioblastoma (IDH-wt, CNS WHO Gr.4) patients. A well-defined annotation protocol was communicated to eight neuropathologists, across eight institutions, who created “ground truth” annotations for Cellular Tumor (CT), Geographic Necrosis, Cortical Infiltration, Pseudopalisading Necrosis (PN), Microvascular Proliferation, and Penetration into White Matter (PWM). Comprehensive WSI curation for elimination of artifactual content and follow up partitioning resulted in approximately 300,000 data samples/patches. FINDINGS Inter-observer variability assessment highlighted difficulties in establishing a “gold standard”. The least annotated sub-regions (PWM and PN) were the most challenging to the participating methods, whereas all methods achieved their highest accuracy in the most annotated sub-region (CT). The highest average performance across sub-regions was obtained by a foundation model-based method. However, this top-ranked solution achieved an F1 score of 0.51 (Accuracy=0.65, Sensitivity=0.56, Specificity=0.93). CONCLUSIONS Our findings suggest that achieving state-of-the-art performance, in automatically identifying clinically-relevant glioblastoma sub-regions, remains an unsolved research problem. Analysis of the ground-truth annotations underscores the critical need for more precisely defined and neuropathologically standardized annotation protocol. Current AI algorithms are facing difficulties in addressing glioblastoma’s heterogeneous histologic landscape in the absence of large, comprehensively, and consistently annotated data. Building upon these findings, and towards developing more accurate AI algorithms, the 2025 iteration of the BraTS-Path challenge is currently on-going by leveraging two million data samples, aiming to enhance our disease understanding and improve diagnostic accuracy, ultimately contributing to improved patient outcomes.
