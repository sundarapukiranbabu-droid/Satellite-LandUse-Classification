# Satellite Land Use Classification Using CNN and MobileNetV2

## Project Overview

This project develops a deep learning framework for satellite land-use classification using the EuroSAT dataset. The objective is to classify satellite images into ten different land-use categories using a custom Convolutional Neural Network (CNN) and MobileNetV2 transfer learning model.

The project demonstrates the effectiveness of transfer learning for remote sensing image classification and compares its performance with a custom CNN model.

---

## Dataset Information

Dataset Name: EuroSAT Dataset

Dataset Link:  
https://www.kaggle.com/datasets/apollo2506/eurosat-dataset/data

Total Images: 27,000

Number of Classes: 10

### Classes

- AnnualCrop
- Forest
- HerbaceousVegetation
- Highway
- Industrial
- Pasture
- PermanentCrop
- Residential
- River
- SeaLake

### Image Type

RGB Satellite Images

---

## Methodology

### Data Preprocessing

- Dataset loading
- Image resizing
- Image normalization
- Train-validation-test split

### Data Augmentation

- Random horizontal flip
- Random rotation
- Random zoom

### Models Implemented

#### Custom CNN

- Convolution Layers
- Max Pooling Layers
- Dense Layers
- Dropout Layers
- Softmax Output Layer

#### MobileNetV2 Transfer Learning

- Pretrained ImageNet Weights
- Frozen Feature Extraction Layers
- Global Average Pooling Layer
- Dropout Layer
- Dense Softmax Classification Layer

---

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report
- Accuracy Curves
- Loss Curves

---

## Results

| Model | Validation Accuracy (%) |
|---------|---------|
| CNN | 81.61 |
| MobileNetV2 | 94.67 |

### Key Findings

- MobileNetV2 outperformed the custom CNN model.
- Transfer learning significantly improved classification accuracy.
- MobileNetV2 achieved superior class-wise performance across most categories.

---

## Generated Figures

- Sample Images from EuroSAT Dataset
- Data Augmentation Examples
- CNN Accuracy Curve
- CNN Loss Curve
- CNN Confusion Matrix
- MobileNetV2 Accuracy Curve
- MobileNetV2 Loss Curve
- MobileNetV2 Confusion Matrix

---

## Generated Tables

- Dataset Summary Table
- MobileNetV2 Classification Report
- Model Comparison Table

---

## Requirements

Required Python libraries:

- TensorFlow
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Seaborn

Install using:

pip install tensorflow numpy pandas matplotlib scikit-learn seaborn

---

## How to Run

1. Download the EuroSAT dataset.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Update the dataset path.
4. Run all notebook cells sequentially.
5. Generated figures and tables will be saved automatically.

---

## Future Work

- Compare with ResNet50 and EfficientNetB0.
- Implement Grad-CAM explainability.
- Perform advanced error analysis.
- Explore deployment for remote sensing applications.

---

## Author

Sundarapu Kiran Babu

Machine Learning Project – Satellite Land Use Classification
