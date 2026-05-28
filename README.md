# Image_Classification_DL
Using deep learning to classify images 
# Image Classification using Deep Learning

## Project Overview

This project implements an advanced image classification system using Deep Learning and Transfer Learning techniques.

A pretrained ResNet18 model is fine-tuned on the CIFAR-10 dataset to classify images into 10 categories.

The project also compares the performance of a custom CNN model with ResNet18 to demonstrate the effectiveness of transfer learning.

---

## Dataset

The project uses the CIFAR-10 dataset containing 60,000 color images belonging to 10 classes:

- Airplane
- Car
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

Dataset:
- 50,000 training images
- 10,000 testing images

---

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## Deep Learning Techniques Used

### Transfer Learning
- Pretrained ResNet18 model
- Fine-tuning last layers
- Feature extraction

### Data Augmentation
- Random Cropping
- Horizontal Flipping
- Normalization

### Optimization Techniques
- AdamW Optimizer
- Learning Rate Scheduler
- Early Stopping
- Label Smoothing

---

## Models Implemented

### 1. ResNet18 (Transfer Learning)
- Pretrained on ImageNet
- Fine-tuned for CIFAR-10 classification

### 2. Custom CNN
- Built from scratch
- Used for performance comparison

---

## Model Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

## Results

### ResNet18
- Final Validation Accuracy: ~59.5%

### Custom CNN
- Validation Accuracy: ~50.4%

The pretrained ResNet18 model significantly outperformed the custom CNN due to transfer learning and deeper feature extraction capabilities.

---

## Visualizations Included

- Training vs Validation Loss Curve
- Training vs Validation Accuracy Curve
- Confusion Matrix
- CNN vs ResNet Accuracy Comparison
- Real Image Prediction Results

---

## Features

- Real-time image prediction
- Top-3 prediction probabilities
- Model saving and loading
- Transfer learning implementation
- Deep learning model comparison

---

## Project Structure

```bash
Image-Classification-Using-ResNet18/
│
├── notebooks/
├── src/
├── models/
├── results/
├── screenshots/
├── report/
├── README.md
├── requirements.txt
└── LICENSE
```

---

## How to Run

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Python File

```bash
python image_classification.py
```

---

## Future Improvements

- Use larger datasets
- Higher resolution image classification
- Grad-CAM visualization
- Vision Transformers (ViT)
- Real-time web deployment

---

## Author

Yashika Rajput
