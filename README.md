# Artificial Neural Network: Regression & Classification

This project demonstrates the implementation of Artificial Neural Networks (ANNs) using PyTorch for two different machine learning tasks:

1. Regression using the Power Plant dataset
2. Multi-class Classification using the Date Fruit dataset

The project covers data preprocessing, feature scaling, PyTorch tensors, DataLoaders, ANN architecture, forward propagation, backpropagation, optimization, loss functions, and model evaluation.

---

## Project Overview

### 1. Power Plant Dataset - Regression

An Artificial Neural Network is developed to solve a regression problem using the Power Plant dataset.

The model learns the relationship between the input features and a continuous target variable.

#### Key Steps

- Load and explore the dataset
- Perform data preprocessing
- Split data into training and testing sets
- Apply feature scaling
- Convert data into PyTorch tensors
- Create TensorDataset and DataLoader
- Build ANN architecture using PyTorch
- Apply ReLU activation functions
- Perform forward propagation
- Calculate Mean Squared Error (MSE)
- Perform backpropagation
- Optimize model parameters using Adam optimizer
- Train the model for multiple epochs
- Evaluate the model using MSE and RMSE
- Compare actual and predicted values

---

### 2. Date Fruit Dataset - Classification

An Artificial Neural Network is developed for multi-class classification using the Date Fruit dataset.

The model predicts the variety/class of date fruit based on its input features.

#### Key Steps

- Load and explore the dataset
- Perform data preprocessing
- Encode class labels
- Split data into training and testing sets
- Apply feature scaling
- Convert data into PyTorch tensors
- Create TensorDataset and DataLoader
- Build a multi-layer ANN
- Apply ReLU activation functions
- Use Cross-Entropy Loss
- Perform forward propagation
- Perform backpropagation
- Optimize parameters using Adam optimizer
- Train the classification model
- Generate class predictions
- Evaluate classification performance

---

## ANN Architecture

### Regression Model

Input Features
        |
        v
Linear Layer
        |
        v
ReLU Activation
        |
        v
Hidden Layer
        |
        v
ReLU Activation
        |
        v
Output Layer
        |
        v
Continuous Prediction


### Classification Model

Input Features
        |
        v
Linear Layer
        |
        v
ReLU Activation
        |
        v
Hidden Layer
        |
        v
ReLU Activation
        |
        v
Output Layer
        |
        v
Class Prediction

---

## Training Workflow

Both ANN models follow the standard neural network training process:

Dataset
   |
   v
Data Preprocessing
   |
   v
Train/Test Split
   |
   v
Feature Scaling
   |
   v
PyTorch Tensors
   |
   v
DataLoader
   |
   v
ANN Model
   |
   v
Forward Propagation
   |
   v
Loss Calculation
   |
   v
Backpropagation
   |
   v
Adam Optimizer
   |
   v
Updated Model Weights
   |
   v
Model Evaluation

---

## Loss Functions

| Task | Dataset | Loss Function |
|------|---------|---------------|
| Regression | Power Plant | Mean Squared Error (MSELoss) |
| Classification | Date Fruit | Cross Entropy (CrossEntropyLoss) |

---

## Model Evaluation

### Regression

The Power Plant regression model is evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Actual vs Predicted Values

MSE measures the average squared difference between actual and predicted values.

RMSE is the square root of MSE and provides the prediction error in the same unit as the target variable.

---

### Classification

The Date Fruit classification model can be evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

These metrics help measure how effectively the ANN classifies the different date fruit varieties.

---

## Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## PyTorch Concepts Used

This project provides practical experience with the following PyTorch concepts:

- nn.Module
- nn.Sequential
- nn.Linear
- ReLU
- Tensor
- TensorDataset
- DataLoader
- MSELoss
- CrossEntropyLoss
- Adam Optimizer
- Forward Propagation
- Backpropagation
- Gradient Descent
- model.train()
- model.eval()
- torch.no_grad()

