# Multimodal Brain Tumor Segmentation Using 3D Deep Learning and Explainable AI

## Project Overview

This research project aims to develop a multimodal brain tumor segmentation system using four MRI modalities: T1, T1ce, T2, and FLAIR.

The proposed approach combines medical image preprocessing, multimodal data fusion, 3D deep learning, and Explainable AI (XAI).

The project will investigate whether combining multiple MRI modalities improves tumor segmentation compared with individual modalities.

## Research Question

Does multimodal MRI fusion improve brain tumor segmentation performance compared with single-modality approaches?

## Research Objectives

1. Explore and preprocess multimodal brain MRI data.
2. Develop a unified four-channel MRI representation.
3. Implement a 3D U-Net segmentation architecture.
4. Compare single-modality and multimodal models.
5. Evaluate segmentation using Dice, IoU, sensitivity, and HD95.
6. Investigate model explanations using Grad-CAM and occlusion analysis.
7. Conduct controlled experiments and document findings.

## MRI Modalities

- T1: Anatomical brain information.
- T1ce: Contrast-enhanced anatomical information.
- T2: Tissue and fluid-related information.
- FLAIR: Highlights abnormalities and edema-related regions.

## Proposed Architecture

```text
BraTS Dataset
    |
MRI Data Loading
    |
Preprocessing and Normalization
    |
Multimodal Fusion
    |
3D U-Net
    |
Tumor Segmentation
    |
Evaluation and Explainability
```

## Dataset

The project plans to use an appropriate Brain Tumor Segmentation (BraTS) dataset edition.

Dataset access, licensing, cohort selection, and label definitions will be documented before experimentation.

The dataset itself will not be redistributed through this repository.

## Technology Stack

- Python 3.11
- PyTorch
- MONAI
- NiBabel
- SimpleITK
- NumPy
- SciPy
- Scikit-learn
- Matplotlib
- Captum
- Jupyter Notebook

## Evaluation Metrics

- Dice Similarity Coefficient
- Intersection over Union (IoU)
- Sensitivity
- Hausdorff Distance 95th percentile (HD95)

## Project Structure

```text
BrainTumor-Multimodal-Segmentation/
+-- configs/
+-- notebooks/
+-- src/
¦   +-- data/
¦   +-- preprocessing/
¦   +-- models/
¦   +-- training/
¦   +-- evaluation/
¦   +-- explainability/
+-- tests/
+-- results/
+-- reports/
+-- requirements.txt
+-- CITATION.cff
+-- LICENSE
+-- README.md
```
