# LogisticRegression
# Salary Increment Prediction using Logistic Regression

## Project Overview
This mini-project uses **Machine Learning and Logistic Regression** to predict whether an employee will receive a salary increment based on their years of work experience and performance score.

The model performs a binary classification task and predicts one of two outcomes:

- **0 – No Increment**
- **1 – Increment**

This project is developed as an educational exercise to understand the implementation of Logistic Regression using Python.

## Problem Statement
An organization wants to understand whether an employee will receive a salary increment based on their work experience and performance score.

The objective is to build a Logistic Regression classification model that predicts the possibility of an employee receiving an increment.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab

## Dataset Description
The project uses an employee salary increment dataset containing the following features:

| Feature | Description |
|---|---|
| Experience_Years | Employee's years of work experience |
| Performance_Score | Employee's performance score |
| Promoted | Target variable (0 or 1) |

**Note:** The dataset used in this project contains 200 sample employee records.

## Project Workflow
1. Import the required Python libraries.
2. Load the dataset using Pandas.
3. Explore the dataset using `head()`, `shape`, and `isnull().sum()`.
4. Separate input features and target variables.
5. Split the dataset into 80% training data and 20% testing data.
6. Create a Logistic Regression model.
7. Train the model using training data.
8. Predict results using testing data.
9. Evaluate model performance using accuracy.
10. Visualize the confusion matrix.
11. Predict the result for a new employee.

## Machine Learning Algorithm
**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for classification problems. It predicts the probability of an outcome belonging to a particular class.

In this project, it predicts whether an employee will receive a salary increment.

## Model Evaluation
The model is evaluated using:

- Accuracy Score
- Confusion Matrix

**Model Accuracy: 72.5%**

The accuracy represents the percentage of correct predictions on the test dataset.

## Sample Prediction
A new employee's details are provided to the trained model:

- Experience: 5 years
- Performance Score: 70

**Predicted Output: Promoted (Increment)**

## Project Files
- `Student_Project_Salary_Increment_Prediction.ipynb` – Jupyter Notebook containing the complete implementation.
- `Salary_Increment_Dataset.csv` – Dataset used for model training and testing.
- `README.md` – Project documentation.

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/sanju251724-alt/LogisticRegression.git
   ```

2. Navigate to the project folder:

   ```bash
   cd LogisticRegression
   ```

3. Install the required libraries:

   ```bash
   pip install pandas matplotlib scikit-learn jupyter
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Student_Project_Salary_Increment_Prediction.ipynb` and run all cells.

## Learning Outcomes
- Understanding supervised machine learning.
- Learning binary classification.
- Implementing Logistic Regression.
- Understanding training and testing datasets.
- Evaluating model performance using accuracy and confusion matrix.
- Making predictions using a trained machine learning model.

## Disclaimer
This is a small educational machine learning project. It is not intended for actual salary decisions or real-world HR decision-making.
