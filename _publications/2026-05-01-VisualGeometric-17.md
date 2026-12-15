---
title: "Visual Geometric 6-DoF Grasping: A Multi-View Framework with Sparse RGB Observations"
collection: publications
permalink: /publication/2026-05-01-VisualGeometric-17
excerpt: "Current robotic grasping systems predominantly rely on single-view RGB-D grasp detection, which critically necessitates a depth sensor. While pure multi-view RGB estimation methods have emerged recently, those largely based on Implicit Neural Representations (INRs) often confront the challenge of inaccurate geometric reconstruction. ..."
date: 2026-05-01
venue: '2026 IEEE International Symposium on Circuits and Systems (ISCAS)'
paperurl: 'https://doi.org/10.1109/ISCAS66217.2026.11562096'
paperurltext: '[pdf]'
citation: 'Yixiang Dai, Kaiqin Yang, Haoran Zhu, Ruiyang Li, Yongjiang Zhao, Xiaobing Feng, Huimin Ma, Siang Chen, Guijin Wang. (2026). Visual Geometric 6-DoF Grasping: A Multi-View Framework with Sparse RGB Observations. 2026 IEEE International Symposium on Circuits and Systems (ISCAS): 3623-3627.'
---

## Abstract

Current robotic grasping systems predominantly rely on single-view RGB-D grasp detection, which critically necessitates a depth sensor. While pure multi-view RGB estimation methods have emerged recently, those largely based on Implicit Neural Representations (INRs) often confront the challenge of inaccurate geometric reconstruction, which subsequently reduces grasp prediction reliability. To address these limitations, we propose a novel Visual Geometric 6-DoF Grasping framework (VG-Grasp) that integrates sparse-view 3D reconstruction with heatmap-guided grasp generation. Leveraging transformer-based cross-view attention, our method reconstructs dense point clouds from a few RGB images and predicts stable grasp poses without requiring direct depth input. Evaluated on the GraspNet-1Billion dataset, our approach significantly outperforms existing RGB-based 6-DoF Grasping methods, especially on seen and similar objects. Real-robot experiments demonstrate a 61% grasp success rate and 83% completion rate, validating the effectiveness and practicality of our depth-free solution.

<sup>&dagger;</sup> Siang Chen is the corresponding author of this work.
