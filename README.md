# AI/ML Internship – Task 1 & Task 2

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

**Internship:** AI & ML Internship  
**Organization:** Elevate Labs
