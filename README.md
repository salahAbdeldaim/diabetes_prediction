# 🩺 Diabetes Prediction using Machine Learning

## 📌 Project Overview

This project aims to predict whether a patient has diabetes using machine learning techniques.
The model analyzes several health indicators such as age, BMI, blood glucose level, and HbA1c level to classify patients as diabetic or non-diabetic.

The project demonstrates the full machine learning workflow including data preprocessing, exploratory data analysis, model training, and evaluation.

---

## 📊 Dataset

The dataset contains **~100,000 patient records** with multiple medical features.

### Features

* `gender`
* `age`
* `hypertension`
* `heart_disease`
* `bmi`
* `HbA1c_level`
* `blood_glucose_level`
* `smoking_history`

### Target

* `diabetes`

  * `0` → Non-diabetic
  * `1` → Diabetic

---

## 🔍 Data Preprocessing

The following preprocessing steps were applied:

* Handling missing values
* Encoding categorical features (`gender`, `smoking_history`)
* One-Hot Encoding for smoking history
* Feature scaling using **StandardScaler**
* Train-test split with **stratified sampling**
* Handling class imbalance using **class_weight = balanced**

---

## 🤖 Machine Learning Model

Model used in this project:

**Logistic Regression**

The model was trained to classify patients based on health indicators.

Additional improvement:

* Threshold tuning to improve classification performance.

---

## 📈 Model Performance

| Metric               | Score    |
| -------------------- | -------- |
| Accuracy             | **93%**  |
| Precision (Diabetes) | **0.58** |
| Recall (Diabetes)    | **0.80** |
| F1 Score             | **0.67** |

The model shows strong recall for detecting diabetic patients while maintaining reasonable precision.

---

## 📊 Key Insights

Feature correlation analysis showed that the most influential factors for diabetes prediction are:

* **Blood Glucose Level**
* **HbA1c Level**
* **Age**
* **BMI**

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn
* Jupyter Notebook

---

## 📁 Project Structure

```
diabetes_prediction_project
│
├── data
│   └── diabetes.csv
│
├── notebooks
│   └── diabetes_analysis.ipynb
│
├── model
│   ├── logistic_regression_model.pkl
│   └── scaler.pkl
│
├── README.md
└── requirements.txt
```

---

## 🚀 Future Improvements

Possible improvements for the project:

* Try advanced models such as **Random Forest** and **XGBoost**
* Build a **Streamlit dashboard** for interactive predictions
* Deploy the model using **FastAPI**
* Perform deeper feature engineering

---

## 👨‍💻 Author

**Salah Abd Eldaim**

Artificial Intelligence Student
Interested in **Machine Learning, Data Engineering, and AI Applications**.
