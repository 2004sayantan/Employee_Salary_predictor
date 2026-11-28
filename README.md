# 💼 Employee Salary Predictor | Machine Learning Project

## 📌 Project Overview

The **Employee Salary Predictor** is a Machine Learning project that predicts an employee's salary based on different factors such as age, education level, job title, and years of experience.

The main goal of this project is to analyze employee data, train different Machine Learning models, compare their performance, and predict salaries based on employee details.

## 🎯 Project Objectives

- Analyze employee salary data.
- Clean and prepare the dataset.
- Apply different data encoding techniques.
- Build and train Machine Learning regression models.
- Compare model performance using evaluation metrics.
- Predict employee salaries using new input data.

## 📊 Dataset Information

The project uses the **Salary Prediction Dataset** from Kaggle.

Dataset Link: [Salary Prediction Dataset](https://www.kaggle.com/datasets/wardabilal/salary-prediction-dataset)

The original dataset contains 6,704 rows and 6 columns.

**Features used:**
- Age
- Gender
- Education Level
- Job Title
- Years of Experience
- Salary (Target Variable)

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- KaggleHub
- Google Colab

## ⚙️ Project Workflow

**1. Data Collection**
- Downloaded the salary dataset from Kaggle using KaggleHub.

**2. Data Exploration**
- Checked dataset shape and information.
- Analyzed data types and statistical summaries.
- Identified missing values and duplicate records.

**3. Data Cleaning**
- Handled missing values.
- Removed duplicate records.
- Prepared the dataset for Machine Learning.

**4. Data Preprocessing**
- Applied Label Encoding.
- Applied One-Hot Encoding.
- Converted categorical features into numerical format.

**5. Model Building**

Implemented and trained four Machine Learning regression algorithms:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- Histogram-Based Gradient Boosting Regressor

**6. Model Evaluation**

Evaluated the models using:

- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- R² Score

**7. Salary Prediction**

Used employee details such as age, education, job title, and years of experience to predict the expected salary.

## 📈 Model Performance & Comparison

### Results Using Label Encoding

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 21934.64 | 27850.92 | 72.37% |
| Random Forest | 9565.18 | 14602.68 | 92.40% |
| Gradient Boosting | 12008.04 | 16309.44 | 90.52% |
| Hist Gradient Boosting | 10172.37 | 14485.51 | 92.53% |

### Results Using One-Hot Encoding

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 21934.64 | 27850.92 | 72.37% |
| Random Forest | 8736.88 | 12881.36 | **94.09%** |
| Gradient Boosting | 12203.05 | 15920.23 | 90.97% |
| Hist Gradient Boosting | 10164.32 | 14061.45 | 92.96% |

### 🏆 Best Performing Model

**Random Forest Regressor with One-Hot Encoding**

- R² Score: 94.09%
- MAE: 8,736.88
- RMSE: 12,881.36

Based on the evaluation results, Random Forest with One-Hot Encoding performed best among the tested models.

## 💡 Example Prediction

The notebook includes an example with the following employee details:

- Age: 30
- Education: Bachelor's
- Job Title: Software Engineer
- Experience: 5 Years

The One-Hot Encoding Linear Regression example predicted a salary of approximately **127,387.16**.

## 🚀 How to Run This Project

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_LINK
   ```

2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib scikit-learn kagglehub
   ```

3. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.

4. Run all the cells step by step.

5. Enter employee details when prompted to get the predicted salary.

**Note:** An internet connection is required to download the dataset through KaggleHub.

## 📚 What I Learned

Through this project, I gained practical experience in:

- Data Cleaning and Data Preprocessing.
- Exploratory Data Analysis.
- Label Encoding and One-Hot Encoding.
- Machine Learning Model Training.
- Regression Algorithms.
- Model Evaluation and Comparison.
- Making Predictions using Machine Learning.

## 🔮 Future Improvements

- Develop a user-friendly web application using Streamlit.
- Improve model performance through hyperparameter tuning.
- Save trained models for future predictions.
- Add more employee-related features.
- Improve input validation and prediction handling.

## ⚠️ Disclaimer

This project is created for educational and learning purposes. The predicted salary is only an estimate based on the available dataset and should not be treated as an exact real-world salary.

---

⭐ **If you find this project interesting, feel free to explore the code and share your feedback!**
