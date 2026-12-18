# Employer Salary Prediction Using Linear Regression

## 📌 Project Overview

This project focuses on predicting employee salaries using Linear Regression, a supervised Machine Learning algorithm.

The model uses various employee-related features such as age, gender, department, job title, years of experience, education level, and location to predict employee salaries.

## 🎯 Project Objectives

- Understand and explore the employee salary dataset.
- Perform data preprocessing and feature engineering.
- Handle missing values and categorical variables.
- Convert categorical variables into numerical values using encoding techniques.
- Build a Linear Regression model.
- Evaluate model performance using regression metrics.
- Predict salaries for new employee input data.

## 📂 Dataset Information

- **Dataset:** Employee Salary Dataset
- **Total Records:** 10,000
- **Total Columns:** 10
- **Input Features:** 8
- **Target Variable:** Salary

The dataset contains information about employees, including their personal details, professional experience, educational qualifications, job roles, departments, and geographical locations.

**Dataset Columns:**

| Column | Description |
|---|---|
| Employee_ID | Unique employee identification number |
| Name | Employee name |
| Age | Employee age |
| Gender | Employee gender |
| Department | Employee department |
| Job_Title | Employee job title |
| Experience_Years | Years of professional experience |
| Education_Level | Employee education qualification |
| Location | Employee work location |
| Salary | Employee salary (Target Variable) |

*Note: Employee_ID and Name are identification columns and are not used as model input features.*

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

1. Data Loading
2. Dataset Exploration
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Input and Output Feature Separation
6. Categorical Feature Encoding
7. Train-Test Split
8. Linear Regression Model Building
9. Model Training
10. Model Prediction
11. Model Evaluation
12. Actual vs Predicted Salary Visualization
13. Salary Prediction for New Employee Data

## 🤖 Machine Learning Algorithm

**Linear Regression**

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values by identifying the relationship between input features and the target variable.

In this project, Linear Regression is used to predict employee salaries based on factors such as age, gender, department, job title, experience, education level, and location.

## 📊 Model Evaluation

The model was evaluated using the following regression metrics:

| **Metric** | **Result** |
|---|---:|
| MAE | 13,037.23 |
| MSE | 280,859,874.20 |
| RMSE | 16,758.87 |
| R² Score | 0.8642 (86.42%) |

The model achieved an **R² score of 86.42%**, indicating that it explains approximately 86.42% of the variation in employee salaries on the test dataset.

- **MAE:** The model's average absolute prediction error is approximately 13,037 salary units.
- **MSE:** Measures the average squared difference between actual and predicted salaries.
- **RMSE:** Indicates a prediction error of approximately 16,758.87 salary units, expressed in the same units as salary.
- **R² Score:** Measures how well the model explains the variation in employee salaries.

## 🔍 Sample Prediction

The trained Linear Regression model was used to predict the salary of a new employee based on the employee's details.

**Predicted Employee Salary:** Add your sample predicted salary here.

## 📈 Visualization

The project includes visualizations to understand employee salary patterns and evaluate model performance.

- Salary Distribution Analysis.
- Experience vs Salary Analysis.
- Department-wise Salary Analysis.
- Job Title vs Salary Analysis.
- Actual vs Predicted Salary Scatter Plot.

## 📁 Project Structure

```text
Employer-Salary-Prediction-Using-Linear-Regression/
│
├── Linear_Regression.ipynb
├── README.md
└── employee_salary.csv
```

## 💡 Key Learnings

- Understanding the complete Linear Regression workflow.
- Working with a dataset containing 10,000 employee records.
- Performing data cleaning and exploratory data analysis.
- Handling categorical features using encoding techniques.
- Understanding the relationship between employee attributes and salary.
- Building and training a Linear Regression model.
- Evaluating regression models using MAE, MSE, RMSE, and R² Score.
- Interpreting model performance.
- Making salary predictions for new employee data.

## 🙏 Acknowledgment

Thanks to Innomatics Research Labs for providing a supportive learning environment and practical opportunities to improve my Machine Learning skills.

Special thanks to my mentors for their continuous guidance and support.

---

**If you find this project useful, feel free to explore the repository!**
