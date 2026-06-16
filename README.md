# HiSTAR: Hierarchical Spatio-Temporal Attention Reasoning for Weakly Supervised Video Anomaly Detection

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)]()
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red.svg)]()
[![License](https://img.shields.io/badge/License-MIT-green.svg)]()

Official implementation of **HiSTAR (Hierarchical Spatio-Temporal Attention Reasoning)** for **Weakly Supervised Video Anomaly Detection (WS-VAD)**.

## Overview

Weakly Supervised Video Anomaly Detection aims to identify anomalous events in videos using only video-level labels during training. Existing approaches often achieve strong anomaly detection performance but struggle to provide accurate spatial localization and interpretable reasoning.

To address these limitations, we propose **HiSTAR**, a novel hierarchical reasoning framework that integrates graph-based spatio-temporal modeling with multi-granular attention mechanisms to localize anomalies in both space and time.

The framework is designed to answer three critical surveillance questions:

* **What** is anomalous?
* **Where** does the anomaly occur?
* **When** does the anomaly occur?

---

## Key Features

### Hierarchical Graph Construction

HiSTAR constructs a unified graph representation across three complementary levels:

* **Frame-Level Graph**: Captures global scene context and temporal evolution.
* **Patch-Level Graph**: Models regional spatial structures and motion patterns.
* **Object-Level Graph**: Represents object interactions and fine-grained anomaly cues.

### Spatio-Temporal Reasoning Layer

The proposed reasoning layer introduces:

* Spatial-to-Temporal Projection
* Temporal-to-Spatial Reconstruction
* Causal Relation Learning
* Iterative Refinement

These components enable the model to reason about anomaly progression and distinguish meaningful anomalous behaviors from incidental correlations.

### Multi-Granular Attention Propagation

HiSTAR employs bidirectional attention propagation across:

* Frame-Level Nodes
* Patch-Level Nodes
* Object-Level Nodes

This mechanism enables fine-grained anomaly localization without requiring bounding-box annotations.

### Cross-Scale Consistency Regularization

A novel consistency strategy enforces agreement across multiple spatial and temporal granularities, improving localization robustness and model interpretability.

---

## Framework

<p align="center">
  <img src="figures/histar_framework.png" width="100%">
</p>

The HiSTAR framework consists of:

1. Feature Extraction
2. Hierarchical Graph Construction
3. Spatio-Temporal Reasoning
4. Multi-Granular Attention Propagation
5. Cross-Scale Consistency Learning
6. Reasoning-Aware Anomaly Scoring
7. Multiple Instance Learning Optimization

---

## Experimental Results

### UCF-Crime

| Method     | AUC (%)   |
| ---------- | --------- |
| VadCLIP    | 88.02     |
| LOP-VAD    | 88.07     |
| TPWNG      | 87.79     |
| **HiSTAR** | **91.76** |

### XD-Violence

| Method     | AP (%)    |
| ---------- | --------- |
| VadCLIP    | 84.51     |
| LOP-VAD    | 86.18     |
| DE-Net     | 85.20     |
| **HiSTAR** | **88.65** |

---

## Qualitative Localization

HiSTAR provides interpretable anomaly localization through:

* Spatial bounding box visualization
* Attention heatmaps
* Temporal anomaly score trajectories

These visualizations allow users to understand both the model's predictions and the underlying reasoning process.

---

## Datasets

Experiments are conducted on:

* UCF-Crime
* XD-Violence
* ShanghaiTech

Please download the datasets from their official sources.

---

## Citation

If you find this work useful, please cite:

```bibtex
@article{abiew2026histar,
  title={HiSTAR: Hierarchical Spatio-Temporal Attention Reasoning for Weakly Supervised Video Anomaly Detection},
  author={Abiew, Nuku Atta Kordzo and Mensah, Godbless and Owusu-Agyemang, Kwabena and Gao, Lijian and Dong, Wenlong and Mao, Qirong},
  journal={Under Review},
  year={2026}
}
```

---

## Acknowledgements

This work was conducted at the School of Computer Science and Communication Engineering, Jiangsu University, China.

---

## Contact

For questions, suggestions, or collaborations:

**Nuku Atta Kordzo Abiew**
School of Computer Science and Communication Engineering
Jiangsu University, China

Email: [nukshimaro@gmail.com](mailto:nukshimaro@gmail.com)

---

# TODO

**The code will be released soon, please wait!**
