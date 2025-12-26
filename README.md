# Contactless Palmprint Verification Using Dual Networks and Multimodal Feature Fusion

This repository contains the implementation of a **multimodal contactless palmprint verification system** that combines deep learning features, traditional texture descriptors, and frequency-based representations within a **Siamese (Dual Network) metric learning framework**.  
The system further improves robustness through a **four-way ensemble score fusion strategy**.

This project was developed as part of academic coursework/research at **San Jose State University**.

---

## 📌 Key Contributions

- Multimodal feature fusion combining:
  - **Deep features**: EfficientNet-B4, ResNet-152, Vision Transformer (ViT-B/16)
  - **Traditional features**: Local Binary Patterns (LBP), KAZE
  - **Frequency features**: Gabor filters, Discrete Wavelet Transform (DWT), Discrete Cosine Transform (DCT)
- **Dual Network (Siamese) architecture** trained using **triplet loss** for metric learning
- **Four-part ensemble evaluation strategy**:
  - Cohort normalization
  - Multi-template fusion
  - Adaptive matcher fusion
  - Quality-based score filtering
- Strong verification performance on a standard benchmark dataset

---

## 🧠 System Overview

The pipeline consists of the following stages:

1. **Preprocessing & ROI Extraction**
   - Gaussian smoothing
   - Otsu threshold-based hand segmentation
   - Central palm ROI extraction
   - CLAHE contrast enhancement

2. **Feature Extraction**
   - Deep CNN and Transformer-based embeddings
   - Handcrafted texture descriptors
   - Multi-scale and frequency-domain features

3. **Feature Fusion**
   - Concatenation into a joint high-dimensional representation

4. **Metric Learning**
   - Siamese network with shared weights
   - Triplet loss optimization
   - 256-dimensional L2-normalized embedding

5. **Verification & Evaluation**
   - Gallery–probe protocol
   - Ensemble score fusion
   - ROC, AUC, EER, and TAR metrics

---
