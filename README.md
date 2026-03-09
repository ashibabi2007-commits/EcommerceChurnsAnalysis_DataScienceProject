📊 E-Commerce Customer Satisfaction Prediction








📌 Project Overview

This project analyzes customer behavior in an e-commerce platform to understand the factors that influence customer satisfaction levels.

Using machine learning techniques, the project predicts whether a customer is Satisfied or Unsatisfied based on purchasing behavior, demographics, and shopping activity.

The model used for prediction is Random Forest Classifier, which helps identify patterns in customer purchasing behavior.

🎯 Problem Statement

E-commerce companies need to understand:

Why customers feel satisfied or dissatisfied

Which factors affect customer experience

How to improve customer retention and loyalty

This project uses data analytics and machine learning to analyze customer data and build a predictive model.

📂 Dataset Features
Feature	Description
Gender	Customer gender
Age	Age of the customer
Total Spend	Total money spent
Items Purchased	Number of items purchased
Average Rating	Average rating given by the customer
Discount Applied	Whether discount was applied
Days Since Last Purchase	Customer purchase frequency
Satisfaction Level	Target variable
⚙️ Data Preprocessing

Several preprocessing steps were applied before building the model.

Cleaning Steps

Removed extra spaces in column names

Converted categorical variables into numerical values

Checked for missing values

Split dataset into training and testing data

Encoding Example
Category	Converted Value
Male	0
Female	1
Satisfaction	Binary
Satisfied	1
Neutral	1
Unsatisfied	0
🤖 Machine Learning Model

The project uses:

Random Forest Classifier

Advantages:

Handles nonlinear relationships

Works well with mixed data types

Reduces overfitting using multiple decision trees

🔬 Project Workflow
Dataset
   ↓
Data Cleaning
   ↓
Feature Selection
   ↓
Train-Test Split
   ↓
Random Forest Model
   ↓
Prediction
   ↓
Model Evaluation
📊 Model Evaluation

Model performance is evaluated using Accuracy Score.

Example:

from sklearn.metrics import accuracy_score
accuracy_score(y_test, y_pred)

The model achieved high prediction accuracy, indicating strong relationships between customer behavior and satisfaction.

🛠️ Technologies Used

Python

Pandas

NumPy

Scikit-Learn

Jupyter Notebook

📈 Business Insights

The analysis can help e-commerce companies:

Understand customer satisfaction drivers

Improve customer experience

Optimize discount strategies

Increase customer retention

🚀 Future Improvements

Future enhancements could include:

Adding more behavioral features

Applying advanced models (XGBoost / Gradient Boosting)

Creating interactive dashboards

Performing customer segmentation

📌 Conclusion

This project demonstrates how machine learning can be used to analyze customer behavior and predict satisfaction levels in e-commerce platforms.

The insights obtained from this analysis can help businesses improve services, enhance customer satisfaction, and make data-driven decisions.
