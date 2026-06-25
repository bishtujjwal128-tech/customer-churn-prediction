# 📊 Customer Churn Prediction using Machine Learning

Predicting telecom customer churn using Machine Learning and the IBM Telco Customer Churn Dataset.

---

## 🚀 Project Overview

Customer churn prediction helps telecom companies identify customers who are likely to leave their services. This project uses Machine Learning techniques to analyze customer behavior and predict whether a customer will churn or not.

The project includes:

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Model Training and Evaluation
- Model Saving for Deployment

---

## 🎯 Problem Statement

Customer retention is one of the biggest challenges in the telecom industry. Acquiring new customers is more expensive than retaining existing ones. This project predicts customers who are likely to leave the company, enabling businesses to take proactive retention measures.

---

## 📂 Dataset Information

- **Dataset:** IBM Telco Customer Churn Dataset
- **Total Records:** 7,043 Customers
- **Total Features:** 21
- **Target Variable:** Churn (Yes/No)

Features include:

- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Internet Service
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Churn Status

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook
- Git & GitHub

---

## 🤖 Machine Learning Workflow

1. Data Collection
2. Data Cleaning
3. Handling Missing Values
4. Exploratory Data Analysis
5. Feature Encoding
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Model Saving

---

## 📈 Model Used

### Random Forest Classifier

- Number of Trees: 100
- Random State: 42
- Train-Test Split: 80:20

---

## 📊 Model Performance

- **Accuracy:** 79.63%
- **Evaluation Metrics:**
  - Accuracy Score
  - Precision
  - Recall
  - F1-Score
  - Confusion Matrix
  - Feature Importance Analysis

---

## 📁 Project Structure

```text
Customer-Churn-Prediction
│
├── data/
│      └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│      └── churn_prediction.ipynb
│
├── models/
│      └── churn_model.pkl
│
├── images/
│
├── src/
│
├── app.py
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ⚙️ Installation and Setup

### Clone Repository

```bash
git clone https://github.com/bishtujjwal128-tech/customer-churn-prediction.git
cd customer-churn-prediction
```

### Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## ▶️ Run the Project

Open:

```text
notebooks/churn_prediction.ipynb
```

Run all cells to:

- Load the dataset
- Perform EDA
- Train the model
- Evaluate the model
- Save the trained model

---

## 📸 Project Outputs

- Customer Churn Distribution
- Contract Type vs Churn
- Internet Service vs Churn
- Confusion Matrix
- Feature Importance Graph

(screenshots inside the `images` folder.)

---

## 🔮 Future Improvements

- Build a Streamlit Web Application.
- Deploy the project on Streamlit Cloud.
- Hyperparameter Tuning.
- Compare multiple Machine Learning algorithms.
- Improve model performance.

---

## 💡 Key Learnings

- Data Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Classification Algorithms
- Model Evaluation
- Git & GitHub Workflow
- End-to-End Machine Learning Project Development

---

## 👨‍💻 Author

**Ujjwal Bisht**  
B.Tech – Artificial Intelligence & Machine Learning  
Delhi Technical Campus, GGSIPU

GitHub: https://github.com/bishtujjwal128-tech

Repository: https://github.com/bishtujjwal128-tech/customer-churn-prediction

---

⭐ If you found this project useful, please consider giving it a star on GitHub.