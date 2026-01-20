📈 Predicting Stock Price Direction using Support Vector Machines (SVM)
📌 Overview

This project implements a machine learning model to predict the directional movement of stock prices (up or down) using historical market data and Support Vector Machines (SVM). The goal is to build a classification model that learns from past price behavior and provides insight into future price direction, which can support analytical and strategic decision-making.

🧠 Objective

To develop a machine learning pipeline that processes historical stock price data and predicts whether the price will rise or fall, using classification techniques and performance evaluation metrics.

🛠 Features & Approach
📊 Data Preprocessing

Loaded historical stock price data (Open, High, Low, Close, Volume).

Computed additional features such as daily returns and rolling technical indicators.

Converted the target into a binary classification label:

1 → Price went up

0 → Price went down

📈 Feature Engineering

Calculated features like:

Percentage price returns

Moving averages

Rolling statistics

Normalized and structured features for better model performance.

🤖 Model Implementation

Used Support Vector Machine (SVM) classifier from scikit-learn.

Split the dataset into training and test sets to ensure generalization.

Trained an SVM model with tuned parameters for classification.

📊 Evaluation

Evaluated model performance using:

Accuracy

Precision

Recall

Visualized results using confusion matrices and trend plots for better interpretability.

📊 Results

Demonstrated directional prediction performance above random baseline (better than guessing up/down).

Evaluated model behavior using classification metrics and visual performance plots.

Identified the role of feature engineering in improving model insights and performance.
