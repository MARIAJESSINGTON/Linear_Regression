# Linear Regression Machine Learning Project

## Project Overview

This project demonstrates how to build a simple **Linear Regression model** using Python and machine learning libraries.
The goal of the project is to **predict a student's exam score based on the number of hours they studied**.

Linear Regression is one of the most fundamental supervised learning algorithms used to predict **continuous numerical values**.

---

## Problem Statement

The objective of this project is to predict **student scores** based on **study hours**.
By analyzing the relationship between these two variables, the model learns a linear pattern and uses it to make predictions.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Project Workflow

### 1. Problem Definition

The first step is defining the problem we want to solve.
In this project, we aim to **predict student exam scores using study hours**.

---

### 2. Import Required Libraries

We import the necessary Python libraries for data manipulation, visualization, and machine learning.

---

### 3. Load the Dataset

The dataset is loaded using Pandas.
We then explore the dataset using functions like:

* `df.head()`
* `df.shape`
* `df.info()`
* `df.describe()`

This helps us understand the structure of the data.

---

### 4. Data Visualization

We visualize the relationship between **study hours** and **student scores** using a scatter plot.
If the data forms a roughly straight-line pattern, it indicates that Linear Regression is a suitable model.

---

### 5. Data Preparation

The dataset is split into:

* **Input variable (X)** → Study hours
* **Target variable (y)** → Student scores

---

### 6. Train-Test Split

The data is divided into training and testing sets using `train_test_split()`.

* **Training data** is used to train the model.
* **Testing data** is used to evaluate the model's performance.

---

### 7. Model Training

A Linear Regression model from Scikit-learn is created and trained using the training dataset.
The model learns the **best-fit line** that represents the relationship between study hours and scores.

---

### 8. Making Predictions

After training, the model predicts scores for the test dataset.

---

### 9. Model Evaluation

The performance of the model is evaluated using:

* **Mean Squared Error (MSE)** – measures the average squared difference between actual and predicted values.
* **R² Score** – indicates how well the model explains the variance in the data.

A higher R² score means the model performs better.

---

### 10. Visualization of Results

Finally, we visualize the regression line along with the test data to see how well the model fits the data.

---

## Project Structure

linear-regression-project
│
├── data
│   └── student_scores.csv
│
├── notebook
│   └── linear_regression.ipynb
├── requirements.txt
└── README.md

---

## Conclusion

This project demonstrates the complete workflow of building a simple machine learning model using Linear Regression.
It covers important steps such as data exploration, visualization, model training, prediction, and evaluation.
