Diabetes Prediction using Logistic Regression

A Machine Learning project that predicts whether a patient is diabetic or non-diabetic using the Logistic Regression algorithm. The project includes Exploratory Data Analysis (EDA), data cleaning, outlier treatment, model training, and performance evaluation using various classification metrics.

Project Overview

Diabetes is one of the most common chronic diseases worldwide. Early prediction can help in timely diagnosis and treatment.

This project builds a Logistic Regression model to classify patients as diabetic or non-diabetic based on medical attributes such as glucose level, blood pressure, insulin level, BMI, age, and other health indicators.

Business Problem

Develop a predictive model that can determine whether a patient is likely to have diabetes based on their medical measurements.

Dataset Features

The dataset contains the following attributes:

Pregnancies
Glucose
BloodPressure
SkinThickness
Insulin
BMI
DiabetesPedigreeFunction
Age
Outcome (Target Variable)
Target Variable
0 → Non-Diabetic
1 → Diabetic
Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
Jupyter Notebook
Project Workflow
1. Data Collection
Load diabetes dataset
Inspect data structure and data types
2. Exploratory Data Analysis (EDA)

Performed analysis on:

Feature distributions
Correlation analysis
Statistical summaries
Target variable distribution
3. Data Cleaning
Checked missing values
Checked duplicate records
Replaced invalid zero values in:
Glucose
BloodPressure
SkinThickness
Insulin
BMI
4. Outlier Treatment

Applied IQR (Interquartile Range) method for:

Insulin feature outlier detection
Outlier clipping
5. Feature Selection

Separated:

X = Features
y = Outcome
6. Train-Test Split

Dataset split into:

Training Data: 80%
Testing Data: 20%
7. Model Building

Implemented:

LogisticRegression()
8. Model Evaluation

Evaluated using:

Accuracy Score
Cross Validation Score
Confusion Matrix
Classification Report
ROC Curve
AUC Score
Machine Learning Pipeline
Data Collection
       │
       ▼
Exploratory Data Analysis
       │
       ▼
Data Cleaning
       │
       ▼
Outlier Treatment
       │
       ▼
Feature Selection
       │
       ▼
Train-Test Split
       │
       ▼
Logistic Regression Model
       │
       ▼
Prediction
       │
       ▼
Model Evaluation
Visualizations Included
Correlation Heatmap
Boxplots for Outlier Detection
Confusion Matrix
ROC Curve
Model Evaluation Metrics

The project evaluates model performance using:

Accuracy Score
Precision
Recall
F1-Score
ROC-AUC Score
Cross Validation Accuracy
Project Structure
Diabetes-Prediction-Using-Logistic-Regression/
│
├── Logistic Regression.ipynb
├── diabetes.csv
├── README.md
│
└── outputs/
    ├── heatmaps
    ├── confusion_matrix
    ├── roc_curve
    └── evaluation_reports
Installation

Clone the repository:

git clone https://github.com/your-username/Diabetes-Prediction-Using-Logistic-Regression.git

Move into the project directory:

cd Diabetes-Prediction-Using-Logistic-Regression

Install required packages:

pip install pandas numpy matplotlib seaborn scikit-learn

Launch Jupyter Notebook:

jupyter notebook

Open:

Logistic Regression.ipynb
Future Enhancements
Hyperparameter tuning
Feature engineering
Ensemble learning models
Diabetes risk prediction web application
Model deployment using Flask or Streamlit
Author

Kedarling Ashok Kanade

GitHub: Kedarling7838 GitHub
License

This project is developed for educational, research, and learning purposes. Feel free to use, modify, and extend it for academic and personal projects.
