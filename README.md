# Face Anti-Spoofing with Deep CNN Feature Fusion on CelebA-Spoof

Deep learning-based face anti-spoofing using transfer learning and hybrid CNN feature fusion on the CelebA-Spoof dataset.

---

## Overview

Facial recognition systems are vulnerable to presentation attacks such as printed photographs, replay attacks, and digital displays. This project investigates deep learning techniques for detecting spoofed facial images by leveraging transfer learning from multiple convolutional neural networks.

The project compares three pre-trained CNN architectures:

- VGG-16
- ResNet-50
- Xception

A hybrid feature-fusion approach combining VGG-16 and ResNet-50 features is proposed to improve spoof detection performance.

---

# Project Pipeline

<p align="center">
<img src="images/project_pipeline.png" width="700">
</p>

The workflow consists of:

1. Dataset preprocessing
2. Face extraction
3. Train/validation/test split
4. Deep feature extraction
5. Hybrid feature fusion
6. Model training
7. Model evaluation
8. Real-world image inference

---

# Dataset

The project uses the **CelebA-Spoof** dataset containing more than **625,000** images from over **10,000** identities.

The dataset includes:

- Live images
- Printed attacks
- Replay attacks
- Rich facial attribute annotations
- Diverse illumination and capture conditions

---

# Model Architecture

| Model | Purpose |
|------|---------|
| VGG-16 | Feature Extraction |
| ResNet-50 | Feature Extraction |
| Xception | Baseline Comparison |
| Hybrid CNN | Feature Fusion + Classification |

---

# Hybrid Model Performance

## Training Accuracy

<p align="center">
<img src="images/hybrid_training_accuracy.png" width="650">
</p>

---

## Training Loss

<p align="center">
<img src="images/hybrid_training_loss.png" width="650">
</p>

---

## Confusion Matrix

<p align="center">
<img src="images/hybrid_confusion_matrix.png" width="500">
</p>

---

# CNN Model Comparison

## VGG-16

<p align="center">
<img src="images/vgg16_accuracy.png" width="420">
<img src="images/vgg16_confusion_matrix.png" width="300">
</p>

---

## ResNet-50

<p align="center">
<img src="images/resnet50_accuracy.png" width="420">
<img src="images/resnet50_confusion_matrix.png" width="300">
</p>

---

## Xception

<p align="center">
<img src="images/xception_accuracy.png" width="420">
<img src="images/xception_confusion_matrix.png" width="300">
</p>

---

# Key Contributions

- Developed a complete face anti-spoofing pipeline using the CelebA-Spoof dataset.
- Applied transfer learning with VGG-16, ResNet-50, and Xception.
- Designed a hybrid feature-fusion architecture combining VGG-16 and ResNet-50 representations.
- Compared multiple CNN architectures under identical experimental settings.
- Evaluated performance using classification metrics and confusion matrices.
- Validated the trained model on real-world facial images.

---

# Technologies

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

---

# Repository Structure

```
.
├── notebooks/
│   ├── 01_celeba_spoof_preprocessing.ipynb
│   ├── 02_model_training.ipynb
│   └── 03_model_evaluation_and_inference.ipynb
│
├── images/
├── data/
├── models/
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Future Work

- End-to-end CNN fine-tuning
- Grad-CAM explainability
- ROC-AUC and Precision-Recall analysis
- Model deployment as a web application
- Cross-dataset evaluation

---

# Author

**Maryam Shojaei**