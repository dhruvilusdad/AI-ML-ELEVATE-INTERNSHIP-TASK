# AI/ML Internship – All Task 

## Overview
This repository contains the work completed during my AI & ML Internship.

The tasks were performed using Python and popular data science libraries on the Titanic dataset.

---

## Task 1: Data Cleaning and Preprocessing

### Objective
To understand and perform data cleaning and preprocessing using Python.

### Dataset
Titanic Dataset (`titanic.csv`)

### Tasks Performed
1. Loaded and explored the dataset.
2. Checked missing values and data types.
3. Handled missing values using median and mode.
4. Converted categorical features into numerical values using encoding.
5. Applied StandardScaler for feature scaling.
6. Detected and visualized outliers using boxplots.
7. Performed data preprocessing and validation.

### Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Task 2: Exploratory Data Analysis (EDA)

### Objective
To understand data using statistics and visualizations.

### Dataset
Titanic Dataset (`titanic.csv`)

### Tasks Performed
1. Loaded and explored the dataset.
2. Generated summary statistics using `describe()`.
3. Created histograms to understand numerical feature distributions.
4. Created boxplots to visualize data distribution and outliers.
5. Used pairplots to explore relationships between features.
6. Created a correlation matrix using a heatmap.
7. Observed patterns and relationships in the dataset.

### Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Learning Outcomes
- Learned data cleaning and preprocessing techniques.
- Understood missing value handling and categorical encoding.
- Learned feature scaling and outlier visualization.
- Practiced descriptive statistics and data visualization.
- Improved understanding of patterns and relationships in data.

---

## Task 3: House Price Prediction using Multiple Linear Regression

### Objective
To build a Machine Learning model that predicts house prices based on different house features.

### Dataset Features
- Area_sqft
- Bedrooms
- Bathrooms
- House_Age
- Location_Score

**Target Variable:** Price

### Model Used
- Multiple Linear Regression (Scikit-learn)

### Model Performance & Evaluation

The model was evaluated using the following regression metrics:

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 102,360.19 |
| Mean Squared Error (MSE) | 13,806,169,965.48 |
| R² Score | 0.9984 |

### Performance Analysis
- The model achieved an R² score of approximately **99.84%**.
- The R² score indicates that the model explains approximately 99.84% of the variation in house prices on the test data.
- MAE represents the average absolute difference between actual and predicted prices.
- MSE measures the average squared prediction error.

**Note:** R² Score is used for regression evaluation; it is not classification accuracy.

### Visualization
- Actual vs. Predicted values were visualized using a scatter plot and regression line.

### Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

### Learning Outcomes
- Learned Multiple Linear Regression.
- Understood model training and prediction.
- Practiced train-test splitting.
- Evaluated model performance using MAE, MSE, and R² Score.
- Visualized model predictions.

---

# Task 4: Breast Cancer Classification Using Logistic Regression

## Project Overview
This project focuses on building a binary classification model using Logistic Regression to predict whether a breast tumor is **Benign (B)** or **Malignant (M)**.

The Breast Cancer Wisconsin dataset is used to train and evaluate the machine learning model.

## Objective
- Understand and implement Logistic Regression.
- Perform data preprocessing.
- Split data into training and testing sets.
- Standardize the features.
- Train a classification model.
- Evaluate model performance using different metrics.
- Understand the Sigmoid Function.
- Perform classification threshold tuning.

## Dataset Information
- Dataset: Breast Cancer Wisconsin Dataset
- Total Records: 569
- Target Column: `diagnosis`
- Features: Numerical tumor-related features
- Classes:
  - Benign (B) = 0
  - Malignant (M) = 1

## Technologies & Libraries Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Data Preprocessing
The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Removed unnecessary columns (`id` and `Unnamed: 32`).
3. Encoded the target variable:
   - Benign = 0
   - Malignant = 1
4. Separated features (X) and target (y).
5. Split the dataset into training and testing sets (80:20).
6. Used StandardScaler to standardize the features.

## Model Training
Logistic Regression was used for binary classification.

The model was trained using the training dataset and predictions were made on the testing dataset.

## Model Evaluation

The model was evaluated using Confusion Matrix, Precision, Recall, F1-score and ROC-AUC.

### Confusion Matrix
```text
[[71  1]
 [ 3 39]]
```

### Classification Report

| Metric | Benign (0) | Malignant (1) |
|---|---:|---:|
| Precision | 0.96 | 0.97 |
| Recall | 0.99 | 0.93 |
| F1-score | 0.97 | 0.95 |
| Support | 72 | 42 |

- Accuracy: Approximately 96%
- ROC-AUC Score: 0.9960

## Threshold Tuning
The default classification threshold of 0.5 was changed to 0.3 to study its effect on model predictions.

| Metric | Default Threshold (0.5) | New Threshold (0.3) |
|---|---:|---:|
| Precision | 0.9750 | 0.9762 |
| Recall | 0.9286 | 0.9762 |

The lower threshold improved Recall, helping the model identify more malignant cases in the test dataset.

## Sigmoid Function
The Sigmoid Function converts a model's output into a probability between 0 and 1.

Formula:

σ(z) = 1 / (1 + e⁻ᶻ)

It is used in Logistic Regression to estimate the probability of a sample belonging to a particular class.

## ROC Curve
The ROC Curve visualizes the relationship between True Positive Rate and False Positive Rate at different classification thresholds.

The model achieved an ROC-AUC score of 0.9960, indicating excellent class discrimination on the test dataset.

## Conclusion
In this project, Logistic Regression was successfully implemented for breast cancer classification.

The model achieved approximately 96% accuracy and an ROC-AUC score of 0.9960. Threshold tuning also improved the Recall score from 0.9286 to 0.9762.

This project provided practical experience with binary classification, feature scaling, model evaluation, the Sigmoid Function, ROC Curve and threshold tuning.

# Task 5: Decision Trees and Random Forests

## AI & ML Internship – Elevate Labs

### Objective
To learn and implement tree-based machine learning models for classification, analyze overfitting, understand feature importance, and evaluate model performance using cross-validation.

### Dataset
- **Dataset:** Heart Disease Dataset
- **Task:** Binary Classification
- **Target:** Heart Disease Prediction

### Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Graphviz
- Joblib
- Jupyter Notebook

### Work Completed
1. Loaded and explored the Heart Disease dataset.
2. Performed data preprocessing and feature encoding.
3. Trained a Decision Tree Classifier.
4. Visualized the Decision Tree.
5. Analyzed overfitting using training and testing accuracy.
6. Controlled tree complexity using `max_depth`.
7. Trained a Random Forest Classifier.
8. Compared Decision Tree and Random Forest performance.
9. Visualized Random Forest Feature Importance.
10. Evaluated the model using Confusion Matrix, Classification Report, and Cross-Validation.
11. Saved both trained models using Joblib.

### Model Performance

| Model | Testing Accuracy |
|---|---:|
| Decision Tree | 78.3% |
| Random Forest | 84.24% |

*Note: Results are based on the current notebook outputs.*

### Feature Importance
The Random Forest model identified important features such as:
- Cholesterol (chol)
- Thalach
- Age
- Oldpeak
- Exercise-induced angina (exang)

### Saved Models
- `decision_tree_model.pkl`
- `random_forest_model.pkl`

### Key Learnings
- Decision Tree classification
- Random Forest and Ensemble Learning
- Overfitting and tree depth control
- Feature Importance
- Cross-Validation
- Model Evaluation

### Conclusion
Implemented Decision Tree and Random Forest classifiers for heart disease prediction. Compared their performance and explored feature importance and overfitting. Random Forest achieved better testing accuracy than the Decision Tree model in this experiment.

**Internship:** AI & ML Internship  
**Organization:** Elevate Labs
