Artificial Neural Network — Regression & Classification

This project demonstrates the implementation of Artificial Neural Networks (ANNs) using PyTorch for two different machine learning tasks: regression and multi-class classification.

📌 Projects
1. Power Plant Dataset — Regression

An ANN regression model is implemented using the Power Plant dataset to predict a continuous target variable from multiple input features.

Workflow:

Data loading and exploration
Data preprocessing
Train-test split
Feature scaling
Conversion of data into PyTorch tensors
PyTorch TensorDataset and DataLoader
ANN architecture using nn.Linear
ReLU activation functions
Forward propagation
Mean Squared Error (MSE) loss
Backpropagation
Adam optimizer
Model training and evaluation
MSE and RMSE evaluation
Comparison of predicted and actual values
2. Date Fruit Dataset — Classification

An ANN classification model is implemented using the Date Fruit dataset to classify different varieties of date fruits based on their features.

Workflow:

Data loading and exploration
Data preprocessing
Feature scaling
Encoding class labels
Train-test split
PyTorch tensors and DataLoaders
Multi-layer ANN architecture
ReLU activation functions
Cross-Entropy Loss
Backpropagation
Adam optimizer
Multi-class prediction
Model evaluation
🧠 ANN Architecture
Regression Model
Input Features
      ↓
Linear Layer
      ↓
ReLU
      ↓
Hidden Layer
      ↓
ReLU
      ↓
Output Layer (1 neuron)
      ↓
Continuous Prediction
Classification Model
Input Features
      ↓
Linear Layer
      ↓
ReLU
      ↓
Hidden Layer
      ↓
ReLU
      ↓
Output Layer (Number of Classes)
      ↓
Class Prediction
🔄 Training Process

Both models follow the standard neural-network training workflow:

Dataset
   ↓
Data Preprocessing
   ↓
Feature Scaling
   ↓
Train/Test Split
   ↓
PyTorch Tensors
   ↓
DataLoader
   ↓
ANN
   ↓
Forward Propagation
   ↓
Loss Calculation
   ↓
Backpropagation
   ↓
Adam Optimizer
   ↓
Updated Weights
📊 Loss Functions
Task	Dataset	Loss Function
Regression	Power Plant	MSELoss
Classification	Date Fruit	CrossEntropyLoss
📈 Model Evaluation
Regression

The Power Plant regression model is evaluated using:

Mean Squared Error (MSE)
Root Mean Squared Error (RMSE)
Actual vs. predicted values
Classification

The Date Fruit classification model can be evaluated using:

Accuracy
Confusion Matrix
Precision
Recall
F1-Score
🛠️ Technologies Used
Python
PyTorch
Pandas
NumPy
Scikit-learn
Matplotlib
Jupyter Notebook
