# AD3164-CIE-2-Activity-1-Linear-Regression

# Student Performance Prediction using Linear Regression

## Overview
Predict a student's mathematics score from their reading score using Linear Regression.

## Dataset
**Students Performance in Exams (Kaggle: spscientist/students-performance-in-exams)**

The dataset is downloaded in the notebook with `kagglehub`. You do not need to manually upload the CSV when running in a compatible Google Colab or Python environment with KaggleHub access.

## Workflow
- Loads the Students Performance dataset using KaggleHub.
- Inspects dataset shape, data types, missing values, and descriptive statistics.
- Uses reading score as the independent variable and math score as the target.
- Splits the data into 80% training and 20% testing sets.
- Trains a scikit-learn Linear Regression model.
- Evaluates the model with MAE, MSE, RMSE, and R².
- Plots the actual data and fitted regression line.
- Predicts the math score for a reading score of 85.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- KaggleHub
- Jupyter Notebook / Google Colab

## How to Run
1. Open `Linear_Regression_Model.ipynb` in Google Colab or Jupyter Notebook.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook cells from top to bottom.
4. If KaggleHub asks for authentication, configure your Kaggle API credentials according to KaggleHub's documentation.

## Model Inputs and Evaluation
- **Target:** math score
- **Evaluation:** MAE, MSE, RMSE, R²
- **Example:** reading score = 85


## Notes
- Results shown in the notebook are based on its current dataset and train/test split. Your results may vary if the dataset or code changes.
- This repository is intended for learning and educational demonstration.
