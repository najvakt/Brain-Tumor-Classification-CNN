# Brain Tumor Classification using Custom CNN

This repository contains a Deep Learning project developed in Python using TensorFlow/Keras to classify brain MRI scans into four distinct categories: Glioma, Meningioma, Pituitary, and No Tumor.

## 📊 Project Overview
* **Framework:** TensorFlow / Keras
* **Language:** Python
* **Input Size:** 128x128x3 (RGB)
* **Architecture:** Sequential Custom CNN with Conv2D, MaxPooling2D, and Dropout layers.
* **Dataset:** Brain Tumor MRI Dataset

## 🚀 Key Highlights & Optimization
* **Memory Optimization:** Successfully resolved local hardware training constraints (`MemoryError`) by resizing high-resolution MRI scans to 128x128 pixels and tuning the batch size to 32.
* **Robust Evaluation:** Evaluated using Confusion Matrix heatmaps and standard Classification Reports.

## 📈 Performance Results
The custom model achieved a total test accuracy of **73%** on local evaluation.

### Classification Report:
```text
              precision    recall  f1-score   support

           0       0.80      0.20      0.32       100
           1       0.72      0.94      0.81       115
           2       0.66      0.98      0.79       105
           3       0.92      0.76      0.83        74

    accuracy                           0.73       394
   macro avg       0.77      0.72      0.69       394
weighted avg       0.76      0.73      0.68       394