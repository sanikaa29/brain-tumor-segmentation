# Brain Tumor Segmentation using UNet Variants

> Comparative analysis of UNet, UNet++, DeepUNet, and ResUNet for low-grade glioma MRI segmentation.

---

## Overview

Brain tumor segmentation is an extremely critical task in medical image analysis that assists clinicians in early diagnosis and helps them in treatment planning. This project implements and compares four deep learning architectures for automatic segmentation of low-grade glioma tumors from FLAIR MRI scans.

We understand the impact of architectural modifications such as residual learning, dense skip connections, and increased network depth on segmentation performance.

### Models Implemented

* UNet
* UNet++
* DeepUNet
* ResUNet

---

## Dataset

The experiments were conducted using the **LGG MRI Segmentation Dataset**, which contains:

* 3929 FLAIR MRI slices
* 110 patients
* 256 × 256 image resolution
* Ground truth tumor masks for supervised segmentation

Dataset: https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation

---

## Training Configuration

| Parameter | Value |
|----------|--------|
| Optimizer | Adam |
| Learning Rate | 1 × 10⁻⁴ |
| Batch Size | 16 |
| Epochs | 50 |
| Input Size | 256 × 256 |
| Loss Function | BCE + Dice Loss |
| Train/Validation/Test Split | 70 / 15 / 15 |
---

## Performance Comparison

| Model    | Dice Score | IoU Score  |
| -------- | ---------- | ---------- |
| UNet     | 0.8682     | 0.7671     |
| UNet++   | 0.8695     | 0.7692     |
| DeepUNet | 0.7638     | 0.6179     |
| ResUNet  | **0.8740** | **0.7762** |

---

## Results

ResUNet achieved the highest segmentation performance, while UNet++ produced sharper tumor boundaries. DeepUNet demonstrated that increasing network depth alone does not improve segmentation performance when skip connections are removed.

### Model Performance Comparison

<p align="center">
  <img src="https://raw.githubusercontent.com/sanikaa29/brain-tumor-segmentation/main/results/model_comparison.png" width="700">
</p>

---

### Segmentation Results

<p align="center">
  <img src="https://raw.githubusercontent.com/sanikaa29/brain-tumor-segmentation/main/results/segmentation-results.png" width="900">
</p>

---

## Key Findings

* ResUNet achieved the highest Dice Score (0.8740) and IoU (0.7762) among all architectures.
* UNet++ produced more accurate tumor boundaries despite only marginal numerical improvement over UNet.
* DeepUNet, despite having the largest network capacity, performed significantly worse due to the absence of skip connections.
* Adding residual connections improved segmentation performance while preserving the original UNet architecture.

---

## Technologies Used

**Python • PyTorch • Torchvision • OpenCV • NumPy • Pandas • Scikit-learn • Matplotlib**

---

## Author

**Sanika Ajgaonkar**
