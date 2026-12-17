# Diabetes Prediction Using Machine Learning

## MLNN Assignment – Data Exploration, Model Development and Performance Evaluation

## 1. Project Overview

This project focuses on predicting diabetes outcomes using machine learning classification techniques. It uses patient health data to explore patterns and develop predictive models that classify individuals into positive or negative diabetes outcome categories.

The project was completed as part of a Machine Learning and Neural Networks (MLNN) assignment. It demonstrates the practical application of data preprocessing, exploratory data analysis, machine learning model development, hyperparameter tuning and model evaluation.

## 2. Dataset Description

The dataset contains 776 observations and eight input features, together with a binary target variable.

The features include:

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

**Target variable:**
- 0 – Negative
- 1 – Positive

## 3. Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## 4. Project Workflow

The project follows these main stages:

1. Dataset loading and inspection.
2. Data cleaning and preprocessing.
3. Handling missing and invalid values.
4. Exploratory Data Analysis (EDA).
5. Visualisation of dataset distributions and correlations.
6. Implementation of Random Forest and XGBoost classifiers.
7. Hyperparameter tuning using GridSearchCV.
8. Model evaluation using different performance metrics.
9. Comparison of model performance.
10. Discussion of challenges, limitations and insights.

## 5. Machine Learning Models

Two classification algorithms were implemented:

### Random Forest

Random Forest combines multiple decision trees to improve classification performance and reduce overfitting.

### XGBoost

XGBoost is a gradient boosting algorithm that builds an ensemble of decision trees sequentially to improve predictive performance.

Both models use median imputation to handle missing values.

## 6. Model Performance

The best recorded result was achieved by the Random Forest model using an 80/20 train-test split.

| Performance Metric | Result |
|---|---:|
| Accuracy | 75.64% |
| Precision | 62.12% |
| Recall | 75.93% |
| F1-Score | 68.33% |
| ROC-AUC | 82.79% |

The Random Forest model achieved the highest F1-score and recall among the evaluated configurations.

## 7. Challenges and Limitations

Some of the challenges encountered during the project included:

- Handling missing and inconsistent dataset values.
- Identifying invalid zero values in clinical measurements.
- Addressing class imbalance.
- Selecting appropriate machine learning algorithms.
- Tuning hyperparameters to improve model performance.
- Evaluating models using multiple performance metrics.

The results are for academic experimentation and should not be used as a clinical diagnostic tool.

## 8. Generative AI and Personal Insights

Generative AI tools can assist with understanding Python code, explaining machine learning concepts, suggesting solutions and identifying potential errors.

However, AI-generated code and explanations require independent verification and testing.

An important lesson from this project was that data quality, preprocessing decisions and the selection of appropriate evaluation metrics have a significant influence on machine learning performance.

## 9. Repository Structure

```text
Diabetes-Prediction-Using-Machine-Learning/
│
├── MLNN_assignment.ipynb
├── README.md
└── Diabetes_Prediction_Report.docx
```

## 10. How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open Jupyter Notebook.
4. Open `MLNN_assignment.ipynb`.
5. Run the notebook cells sequentially.

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost openpyxl
```

## 11. Conclusion

This project demonstrates how machine learning techniques can be applied to diabetes outcome prediction. Random Forest and XGBoost were implemented and compared using multiple evaluation metrics.

The results highlight the importance of data preprocessing, model selection, hyperparameter optimisation and critical evaluation when developing machine learning classification systems.

---

## Author

**Student Name:** shyam alasyam

**Module:** Machine Learning and Neural Networks (MLNN)

**Project:** Diabetes Prediction Using Machine Learning
