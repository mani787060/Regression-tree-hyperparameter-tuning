# 🌳 Regression Tree Hyperparameter Tuning Using Machine Learning

## 📌 Project Overview

This project demonstrates how to improve the performance of a **Decision Tree Regressor** by applying **Hyperparameter Tuning** on the **California Housing Dataset**.

Decision Trees are powerful machine learning models, but without proper tuning they can easily **overfit** or **underfit** the data. This notebook explores how different hyperparameters affect model performance and how selecting the optimal values leads to better generalization.

The project covers the complete workflow, from loading the dataset to evaluating the tuned model using multiple regression metrics.

---

## 🎯 Objectives

- Understand Decision Tree Regression
- Learn why Hyperparameter Tuning is important
- Reduce overfitting and improve model generalization
- Compare default and tuned Decision Tree models
- Evaluate model performance using regression metrics

---

## 📂 Dataset

**Dataset Used:** `fetch_california_housing()`

The California Housing dataset contains housing information collected from different districts in California.

### Features Include

- Median Income
- House Age
- Average Rooms
- Average Bedrooms
- Population
- Average Occupancy
- Latitude
- Longitude

### Target Variable

- Median House Value

---

## 📖 Concepts Covered

- Decision Tree Regression
- Hyperparameter Tuning
- GridSearchCV
- Cross Validation
- Regression Analysis
- Model Evaluation
- Bias-Variance Tradeoff
- Overfitting vs Underfitting
- Model Optimization

---

## 🛠️ Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn

---

## ⚙️ Implementation Steps

### Data Loading

- Load the California Housing dataset
- Explore dataset structure
- Analyze numerical features

### Data Preprocessing

- Prepare feature matrix and target variable
- Split data into training and testing sets

### Model Training

Train a baseline **Decision Tree Regressor** using default parameters.

### Hyperparameter Tuning

Optimize the model using **GridSearchCV** by tuning parameters such as:

- max_depth
- min_samples_split
- min_samples_leaf
- max_features
- criterion

Use Cross Validation to select the best parameter combination.

### Model Evaluation

Evaluate both the default and tuned models using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

### Performance Comparison

Compare the results before and after hyperparameter tuning to observe improvements in model performance and generalization.

---

## 🔍 Key Observations

- Default Decision Trees often overfit the training data.
- Hyperparameter tuning helps create a more balanced model.
- Cross Validation provides a reliable estimate of model performance.
- Proper parameter selection significantly improves prediction accuracy on unseen data.
- Model complexity should be controlled to avoid overfitting.

---

## ✅ Advantages

- Complete end-to-end regression project
- Practical demonstration of Hyperparameter Tuning
- Easy-to-understand workflow
- Uses Cross Validation for reliable model selection
- Beginner-friendly implementation with real-world dataset

---

## 💻 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn

---

## 🏁 Conclusion

This project demonstrates how **Hyperparameter Tuning** can significantly improve the performance of a **Decision Tree Regressor**. By optimizing important parameters through **GridSearchCV** and Cross Validation, the model achieves better generalization, reduced overfitting, and more accurate house price predictions on unseen data.

