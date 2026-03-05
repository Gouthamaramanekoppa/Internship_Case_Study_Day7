# Internship_Case_Study_Day7

Overview
On Day 7, a deeper technical analysis of the shortlisted AI/ML approaches was conducted. The goal was to understand how each algorithm works, its training process, and how suitable it is for detecting fraudulent credit card transactions.

The analysis focuses on four shortlisted models:
Logistic Regression
Random Forest
XGBoost
Neural Networks (MLP)

Logistic Regression
Working Principle
Logistic Regression is a supervised machine learning algorithm used for binary classification problems. It estimates the probability that a given transaction belongs to a particular class (fraud or non-fraud).

It uses the **sigmoid function** to convert linear outputs into probability values between 0 and 1.

Mathematical Representation
P(Y=1) = 1 / (1 + e^-z)

Where:
z = w1x1 + w2x2 + ... + b

Suitability for Fraud Detection
Advantages:
Simple and interpretable
Fast training and prediction
Works well as a baseline model

Limitations:
Cannot capture complex nonlinear patterns
Performance decreases when fraud patterns are highly complex


Random Forest
Working Principle
Random Forest is an ensemble learning method that builds multiple decision trees during training and combines their outputs using majority voting.

Each tree is trained on a random subset of the dataset and features, improving generalization.

Key Characteristics
Bagging-based ensemble method
Reduces overfitting
Handles nonlinear patterns

Suitability for Fraud Detection

Advantages:
High accuracy
Handles imbalanced datasets better than simple models
Provides feature importance

Limitations:
Larger model size
Slower inference compared to simple models

XGBoost
Working Principle
XGBoost (Extreme Gradient Boosting) is an advanced ensemble algorithm that builds decision trees sequentially. Each new tree corrects the errors made by previous trees.

The algorithm optimizes a loss function using gradient descent.

Key Features
Gradient boosting framework
Built-in regularization
Handles missing values
Highly optimized implementation

Suitability for Fraud Detection
Advantages:
Excellent predictive performance
Handles complex fraud patterns
Widely used in fraud detection competitions

Limitations:
Requires hyperparameter tuning
Higher computational complexity

Neural Networks (MLP)
Working Principle
A Multi-Layer Perceptron (MLP) is a type of neural network composed of multiple layers of interconnected neurons.

Layers include:
Input Layer
Hidden Layers
Output Layer

Each neuron applies an activation function to the weighted sum of inputs.

Suitability for Fraud Detection
Advantages:
Can learn complex nonlinear relationships
Flexible architecture

Limitations:
Requires larger datasets
Longer training time
Lower interpretability

Comparative Technical Summary
| Model | Complexity | Interpretability | Accuracy Potential | Training Speed |
|------|------------|------------------|--------------------|---------------|
| Logistic Regression | Low | High | Moderate | Very Fast |
| Random Forest | Medium | Medium | High | Moderate |
| XGBoost | High | Medium | Very High | Moderate |
| Neural Network | High | Low | High | Slow |

and final model selection phase**.

---

Next Step → Day 8: Feasibility Analysis and Decision Matrix
