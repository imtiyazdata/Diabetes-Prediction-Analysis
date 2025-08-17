# Diabetes-Prediction-Analysis
# Overview
This project focuses on predicting diabetes using a Support Vector Machine (SVM) classifier. The dataset used contains various 
health metrics such as glucose levels, blood pressure, BMI, and more. The goal is to build a model that can accurately 
classify whether a person is diabetic or not based on these features.
# Dataset
The dataset consists of 768 entries with the following features:
Pregnancies: Number of times pregnant
Glucose: Plasma glucose concentration
BloodPressure: Diastolic blood pressure (mm Hg)
SkinThickness: Triceps skinfold thickness (mm)
Insulin: 2-Hour serum insulin (mu U/ml)
BMI: Body mass index (weight in kg/(height in m)^2)
DiabetesPedigreeFunction: Diabetes pedigree function
Age: Age in years
Outcome: Binary classification (0 = non-diabetic, 1 = diabetic)
# Methodology
Data Loading and Exploration: The dataset is loaded and explored to understand its structure and statistics.
Data Preprocessing: Features are standardized using StandardScaler to ensure uniformity.
Train-Test Split: The data is split into training (80%) and testing (20%) sets.
Model Training: An SVM classifier with a linear kernel is trained on the standardized training data.
Evaluation: The model's accuracy is evaluated on both the training and test sets.
# Results
Training Accuracy: 78.66%
Test Accuracy: 77.27%
# Requirements
Python 
Libraries:
pandas
numpy
scikit-learn
seaborn
