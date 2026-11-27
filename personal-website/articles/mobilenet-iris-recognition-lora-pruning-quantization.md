---
title: "Optimizing MobileNet-Based Models for Iris Recognition using LoRA, Pruning, and Quantization"
date: "2025-11-25"
summary: "Published research paper on optimizing MobileNet models for efficient iris recognition."
tags: ["research", "machine learning", "iris recognition"]
---

Published research paper, read more at [IEEE Xplore](https://ieeexplore.ieee.org/document/11252024/).

## Abstract

Every individual has biological patterns such as fingerprints, voice, iris, ears, and faces that are unique characteristics that remain largely unchanged over time. Among these, the iris offers high security due to its complex and stable characteristics throughout a person's life. However, deploying deep learning models like Convolutional Neural Networks (CNNs) for iris recognition in resource-constrained environments remains challenging due to their high computational demands.

This study aims to enhance CNN models for iris recognition by optimizing them for efficient performance while maintaining their accuracy. The CNN models optimized in this study were the MobileNetV3-Large and MobileNetV4-Small architectures, pretrained using ImageNet weights. We used Low-Rank Adaptation (LoRA) during training to reduce the number of trainable parameters, followed by post-training optimization using pruning and quantization, then fine-tuned the models with a low number of epochs for recovery.

The accuracy achieved by our proposed model was evaluated on the Data Cornea Iris Multimodal dataset. We achieved a remarkable accuracy of 98.72% with MobileNetV4, significantly outperforming the baseline while also reducing trainable parameters by up to 83%. Additionally, for MobileNetV3, we obtained an accuracy of 93.59% alongside a 58% reduction in trainable parameters.
