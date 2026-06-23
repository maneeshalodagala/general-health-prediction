# General Health Prediction Using Machine Learning

## Project Overview

This project uses Machine Learning techniques to predict the presence of heart disease based on a person's health and lifestyle information.

The system analyzes factors such as age, exercise habits, diabetes status, BMI, smoking history, alcohol consumption, and other health indicators to classify whether a person is likely to have heart disease.

---

## Objectives

- Load and analyze healthcare data
- Preprocess categorical and numerical features
- Train Machine Learning models
- Compare model performance
- Predict heart disease risk for new samples

---

## Dataset

Dataset Used: **CVD_cleaned.csv**

The dataset contains health-related information including:

- General Health
- Checkup History
- Exercise
- Diabetes
- Arthritis
- Depression
- Skin Cancer
- Other Cancer
- Age Category
- Gender
- BMI
- Height
- Weight
- Smoking History
- Alcohol Consumption
- Fruit Consumption
- Vegetable Consumption

### Target Variable

**Heart_Disease**

- Yes
- No

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## Machine Learning Models

### Logistic Regression

Used as a baseline classification model to predict heart disease risk.

### Random Forest Classifier

Used to improve prediction performance by combining multiple decision trees.

---

## Project Workflow

### 1. Data Loading

- Imported healthcare dataset
- Displayed sample records
- Verified successful dataset loading

### 2. Data Preprocessing

- Separated features and target variable
- Encoded categorical features using Label Encoding
- Prepared data for machine learning models

### 3. Train-Test Split

- Training Data: 80%
- Testing Data: 20%

### 4. Model Training

Trained:

- Logistic Regression
- Random Forest Classifier

### 5. Model Evaluation

Evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

### 6. Model Comparison

Compared model accuracies using a bar chart visualization.

### 7. Prediction

Generated predictions for sample health records using the trained Random Forest model.

---

## Project Structure

```text
General-Health-Prediction/
│
├── General_Health_prediction.ipynb
├── CVD_cleaned.csv
├── README.md
└── Major_Project_Report.pdf
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/general-health-prediction.git
```

Move into the project folder:

```bash
cd general-health-prediction
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

---

## Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
General_Health_prediction.ipynb
```

Run all cells to:

- Load the dataset
- Train the models
- Evaluate performance
- Generate predictions

---

## Key Learning Outcomes

- Data Cleaning and Preprocessing
- Label Encoding
- Classification Algorithms
- Logistic Regression
- Random Forest
- Model Evaluation
- Data Visualization
- Healthcare Data Analysis

---

## Future Improvements

- Hyperparameter Tuning
- Feature Engineering
- Cross Validation
- XGBoost Implementation
- Web Application Deployment using Flask
- Real-Time Health Risk Prediction Dashboard

---



