# ANN-Based Date Fruit Classification

## Overview
This project implements an Artificial Neural Network (ANN) to classify date fruits into seven different varieties using PyTorch.

It also explores Principal Component Analysis (PCA) for dimensionality reduction and evaluates its impact on classification performance.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- PyTorch
- Matplotlib

## Dataset Information
- Total Samples: 898
- Original Features: 34
- Classification Classes: 7
- Train-Test Split: 80:20

## Model Architecture
- Input Layer: 34 features
- Hidden Layer 1: 64 neurons (ReLU)
- Hidden Layer 2: 64 neurons (ReLU)
- Output Layer: 7 neurons

## PCA Implementation
- Original Features: 34
- Reduced Features: 20
- Variance Retained: Approximately 99.88%

## Model Performance

| Model | Accuracy |
|---|---:|
| ANN without PCA | 95.56% |
| ANN with PCA | 94.44% |

## How to Run

Clone the repository:

```bash
git clone https://github.com/Invictus372/ANN-Date-Fruit-Classification.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook ANN_classification.ipynb
```

## Author
Ayush Singh Chandel

GitHub: [Invictus372](https://github.com/Invictus372)