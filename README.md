# 🩺 Cancer Prediction Using Machine Learning

## 📌 Overview

This project uses **Machine Learning** to predict cancer risk based on diagnostic features from the **Breast Cancer dataset** available through Scikit-learn.

A **Logistic Regression** classification model is trained to distinguish between the two cancer classes. The project covers the complete machine learning workflow, including data loading, exploratory data analysis, preprocessing, feature scaling, model training, evaluation, and prediction on sample patient data.

> **Note:** This project is for educational and demonstration purposes only and should not be used as a medical diagnostic tool.

---

## 🎯 Objectives

- Load and understand the Breast Cancer dataset.
- Perform basic **Exploratory Data Analysis (EDA)**.
- Separate features and target variables.
- Split the dataset into training and testing sets.
- Standardize numerical features using `StandardScaler`.
- Build a **Logistic Regression** classification model.
- Evaluate the model using:
  - Accuracy
  - Confusion Matrix
  - Classification Report
- Demonstrate cancer-risk prediction using sample patient data.

---

## 📊 Dataset

The project uses the **Breast Cancer Wisconsin dataset** provided by Scikit-learn.

The dataset contains multiple diagnostic features describing characteristics of cell nuclei obtained from breast cancer samples.

The target variable is:

- `0` – Malignant
- `1` – Benign

The dataset is loaded directly using:

```python
from sklearn.datasets import load_breast_cancer
```

---

## 🔄 Project Workflow

```text
Dataset Loading
       ↓
Data Exploration
       ↓
Statistical Analysis
       ↓
Feature & Target Separation
       ↓
Train-Test Split
       ↓
Feature Standardization
       ↓
Logistic Regression
       ↓
Model Prediction
       ↓
Model Evaluation
       ↓
Sample Patient Prediction
```

---

## 🛠️ Technologies & Libraries

### Programming Language
- Python

### Libraries
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

### Machine Learning Algorithm
- Logistic Regression

### Evaluation Metrics
- Accuracy Score
- Confusion Matrix
- Classification Report

---

## ⚙️ Methodology

### 1. Data Acquisition

The Breast Cancer dataset is loaded using Scikit-learn's built-in dataset collection.

### 2. Data Preparation

The dataset is converted into a Pandas DataFrame and the target variable is added as the `diagnosis` column.

### 3. Exploratory Data Analysis

Basic dataset information and statistical summaries are analyzed. A class distribution plot is also created to understand the distribution of the target classes.

### 4. Train-Test Split

The dataset is divided into:

- **80% Training Data**
- **20% Testing Data**

A `random_state` of 42 is used to ensure reproducibility.

### 5. Feature Scaling

`StandardScaler` is used to standardize the features before training the model.

### 6. Model Development

A **Logistic Regression** classifier is trained using the standardized training data.

### 7. Model Evaluation

The trained model is evaluated on unseen test data using:

- Accuracy Score
- Confusion Matrix
- Classification Report

### 8. Cancer Risk Prediction

The trained model is demonstrated on sample patient data to generate a predicted cancer class.

---

## 📈 Model Evaluation

The model's performance is evaluated using the following metrics:

### Accuracy

Measures the percentage of correctly classified samples.

### Confusion Matrix

Shows the number of:

- True Positives
- True Negatives
- False Positives
- False Negatives

### Classification Report

Provides:

- Precision
- Recall
- F1-score
- Support

The exact results can be viewed by running the notebook.

---

## 📁 Project Structure

```text
Cancer-Prediction/
│
├── Cancer_Prediction.ipynb
└── README.md
```

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Cancer-Prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd Cancer-Prediction
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### 4. Run the Notebook

Open:

```text
Cancer_Prediction.ipynb
```

using **Jupyter Notebook**, **JupyterLab**, or **Google Colab**.

---

## 💡 Key Learnings

Through this project, the following concepts are demonstrated:

- Data preprocessing
- Exploratory Data Analysis
- Feature scaling
- Train-test splitting
- Binary classification
- Logistic Regression
- Model evaluation
- Confusion matrix interpretation
- Classification metrics
- Applying machine learning to healthcare-related datasets

---

## 🔮 Future Improvements

The project can be further improved by:

- Comparing Logistic Regression with other classification algorithms such as Random Forest, SVM, KNN, and Decision Tree.
- Performing hyperparameter tuning.
- Using cross-validation.
- Adding ROC-AUC analysis.
- Improving visualization and EDA.
- Creating an interactive prediction interface using **Streamlit**.
- Deploying the trained model as a web application.

---

## ⚠️ Disclaimer

This project is created for **educational and machine learning demonstration purposes only**. The predictions generated by this model should **not be considered medical advice or a clinical diagnosis**.

---

## 👩‍💻 Author

**Shreya Sarkate**

BE – Computer Engineering

Interested in **Data Analytics, Machine Learning, Data Science, and Business Analytics**.

---

⭐ If you found this project useful, consider giving the repository a **star**!
