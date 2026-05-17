# Handwritten Digit Recognition using MLP on MNIST Dataset

## Project Description

This project implements a Multilayer Perceptron (MLP) neural network
to classify handwritten digits using the MNIST dataset.

The model was trained and evaluated using TensorFlow/Keras.

---

# Dataset

MNIST Dataset:
https://keras.io/api/datasets/mnist/

The dataset contains:
- 60,000 training images
- 10,000 testing images
- Image size: 28x28 grayscale

---

# Preprocessing

The following preprocessing steps were applied:

- Flattening images from 28x28 to 784
- Normalization using division by 255
- One-hot encoding for labels

---

# Model Architecture

## Experiment 1
- Dense(128, ReLU)
- Dropout(0.2)
- Dense(64, ReLU)
- Output Dense(10, Softmax)

Learning Rate: 0.001

---

## Experiment 2
- Dense(256, Tanh)
- Dropout(0.3)
- Dense(128, Tanh)
- Output Dense(10, Softmax)

Learning Rate: 0.0005

---

# Results

| Experiment | Activation | Neurons | Learning Rate | Accuracy |
|------------|------------|----------|----------------|----------|
| Exp 1 | ReLU | 128-64 | 0.001 | ~97% |
| Exp 2 | Tanh | 256-128 | 0.0005 | ~96% |

---

# Visualizations

The project includes:
- Training vs Validation Loss Curves
- Training vs Validation Accuracy Curves

---

# Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

---

# How to Run

Install requirements:

```bash
pip install -r requirements.txt