---
_hidden: false
title: "GDGraph: Geometry-Enhanced Dual-View Graph for Molecular Representation Learning"
authors:
  - Liu, Yu
  - Hirst, Jonathan D.
  - Rent, Jianfeng
  - Tang, Bencan
  - Towey, Dave
authors_orcid:
  - 0009-0002-5231-7360
  - 0000-0002-2726-0983
  - null
  - 0000-0002-4301-2496
  - 0000-0003-0877-4353
year: 2026
doi: https://doi.org/10.1109/compsac69091.2026.00378
openalex_id: W7203830193
venue: IEEE Annual International Computer Software and Applications Conference (COMPSAC)
abstract_screenshot: 
keywords:
  - molecular representation learning
  - molecular geometry
  - molecular property prediction
  - quantum chemical properties
  - QM9
  - drug discovery
---

Learning effective molecular representations is crucial for accurate property prediction in AI-aided drug discovery. However, most existing molecular pre-training methods are still primarily based on 2D topological graphs, limiting their ability to exploit 3D geometric information. Moreover, methods that do incorporate 3D geometry often do not distinguish between the roles of atom-centered and bond-centered representations. To address these limitations, we propose GDGraph, a geometryenhanced dual-view framework for molecular representation learning. GDGraph models molecular geometry from two complementary structural perspectives: an atom view for capturing global spatial dependencies and a bond view for modeling local geometric patterns. To support this dual-view design, we introduce a multi-scale geometric feature encoding scheme and a view-specific geometry-aware learning strategy, enabling each view to focus on the geometric dependencies it is best suited to capture. Extensive experiments demonstrate that GDGraph achieves strong and stable performance on molecular property prediction benchmarks, and effectively predicts geometrysensitive quantum chemical properties on the QM9 dataset.
