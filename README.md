# MNIST Classification Project

This project is a machine learning classification project using the MNIST handwritten digits dataset. The goal is to build, evaluate, and compare different classifiers for recognizing digits from 0 to 9.

The project follows a step-by-step approach starting from binary classification and then moving toward multiclass classification.

## Project Overview

The MNIST dataset contains grayscale images of handwritten digits. Each image is represented as a 28 × 28 pixel image, flattened into 784 input features.

In this project, I explored:

- Binary classification, such as detecting whether a digit is `5` or not
- Multiclass classification for digits `0` to `9`
- Model evaluation using cross-validation
- Precision, recall, F1-score, ROC curve, and precision-recall curve
- Confusion matrix analysis
- Error analysis using normalized confusion matrices
- Comparing different classifiers

## Models Used

The following models were trained and evaluated:

- `SGDClassifier`
- `RandomForestClassifier`
- `SVC` / Support Vector Classifier

## Key Concepts Covered

- Train-test splitting
- Binary classification
- Multiclass classification
- One-vs-rest and one-vs-one classification
- Cross-validation
- Precision and recall tradeoff
- ROC curve and AUC score
- Confusion matrix
- Error analysis
- Feature scaling using `StandardScaler`

## Project Structure

```text
mnist-classification-project/
│
├── notebooks/
│   └── mnist_classification.ipynb
│
├── datasets/
│
├── models/
│
├── README.md
├── .gitignore
└── requirements.txt
