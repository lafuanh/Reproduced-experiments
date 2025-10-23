# Reproduced Novel AR Labeling Techniques from IEEE VIS Publication

> **Chen Zhu-Tian, Daniele Chiappalupi, Tica Lin, Yalong Yang, Johanna Beyer, Hanspeter Pfister**  
> *IEEE Transactions on Visualization and Computer Graphics (IEEE VIS), 2023*  
> [[Paper](https://browse.arxiv.org/pdf/2308.13540.pdf)] | [[Video]()] | [[Training Code](https://github.com/ASportsV/vis-ml-agent)]

---

## Overview

This repository contains an Attempt to reproduction of the AR labeling experiments from the IEEE VIS 2023 publication. The project focuses on training reinforcement learning agents for optimal label placement in augmented reality environments and  different view management strategies.

---

### Model Training
- **Infrastructure**: Chameleon Cloud GPU (NVIDIA RTX 6000) at CHI@UC
- **Platform**: https://chameleoncloud.org/
- **Training Duration**: ~4 hours per scene
- **Training Steps**: ~20M steps
- **Scenes**: 
  - STU (Student) scene
  - NBA (Basketball) scene

### Value Heatmap Analysis
- Python-based computation of learned value heatmaps
- Visualizes the model's decision-making process

### View Management Evaluation
- Performance 3 view management methods: OURS, FORCE, NO
- Data exported from Unity 2022.3f environment as JSON
- Objective metrics comparison across methods

---

## Acknowledgments
- **Computing Resources**: Chameleon Cloud (CHI@UC) for providing GPU infrastructure
- **Original Authors**: For making the training code publicly available
- **IEEE VIS 2023**: For publishing the foundational research
---
