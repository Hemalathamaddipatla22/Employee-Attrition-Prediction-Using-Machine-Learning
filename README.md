** Employee Attrition Prediction Using Machine Learning **

** Overview **

Employee Attrition Prediction Using Machine Learning is a project that predicts whether an employee is likely to leave an organization. The project analyzes employee data and identifies important factors that influence attrition. This helps HR teams make better decisions to improve employee retention and reduce employee turnover.

** Objectives **

- Predict employee attrition using machine learning.
- Identify the key factors that influence employees to leave.
- Compare different machine learning models.
- Help HR teams make data-driven decisions.

** Features **

- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Feature encoding and scaling
- Employee attrition prediction
- Comparison of multiple machine learning models
- Feature importance analysis
- Data visualization with charts

** Dataset **

The project uses the IBM HR Analytics Employee Attrition dataset, which contains employee information such as:

- Age
- Department
- Job Role
- Monthly Income
- Overtime
- Work-Life Balance
- Job Satisfaction
- Years at Company
- Attrition (Target Variable)

** Technologies Used **

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

** Machine Learning Models: **

- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier

** Evaluation Metrics **

The models were evaluated using:

- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

** Visualizations **

The project includes:

- Attrition Rate by Department and Job Role
- Monthly Income vs Attrition
- Confusion Matrix Heatmap
- Top 10 Feature Importance
- ROC Curve Comparison

## Project Structure

```
EmployeeAttrition_[MaddipatlaHemaLatha]/
│
├── HR_Attrition.csv                  # Employee attrition dataset
├── analysis.ipynb                    # Complete Jupyter Notebook
├── requirements.txt                  # Required Python libraries
├── README.md                         # Project documentation
├── summary.docx                      # Project summary
│
├── charts/
   ├── chart1_attrition_by_department.png
   ├── chart2_income_vs_attrition.png
   ├── chart3_confusion_matrix.png
   ├── chart4_feature_importance.png
   └── chart5_roc_curves.png                       


## Installation

1. Clone the repository:

git clone https://github.com/Hemalathamaddipatla22/Employee-Attrition-Prediction-Using-Machine-Learning.git

2. Install the required libraries:

pip install -r requirements.txt

3. Open the Jupyter Notebook:

jupyter notebook

Results

- Employee data was successfully analyzed and preprocessed.
- Three machine learning models were trained and compared.
- The best-performing model was selected based on evaluation metrics.
- Important factors influencing employee attrition were identified.
- The prediction system can help HR teams identify employees at risk of leaving and take early retention measures.

Future Improvements

- Deploy the model as a web application.
- Use real-time HR data for predictions.
- Improve prediction accuracy with advanced machine learning techniques.
- Add an interactive dashboard for HR managers.

Author
Maddipatla Hema Latha
B.Tech – Artificial Intelligence and Machine Learning
