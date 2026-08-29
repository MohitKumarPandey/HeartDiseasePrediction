# ❤️ Heart Disease Prediction using Machine Learning

A machine learning project that predicts whether a person is likely to have **heart disease** based on various health and clinical attributes.

The project includes **Exploratory Data Analysis (EDA), data preprocessing, feature scaling, model training, evaluation, comparison, and model serialization**.

> **Note:** This project is intended for educational and research purposes only and should not be used as a substitute for professional medical diagnosis.
---
## 📌 Project Overview
Heart disease is one of the major health concerns worldwide. Machine learning can help analyze medical data and identify patterns associated with heart disease.
In this project, multiple classification algorithms are trained and evaluated to determine which model performs best for the given dataset.
### Objectives
* Perform Exploratory Data Analysis (EDA)
* Clean and preprocess the dataset
* Split data into training and testing sets
* Scale numerical features using StandardScaler
* Train multiple machine learning classification models
* Compare models using Accuracy and F1 Score
* Save the trained model for future predictions
---
## 🤖 Machine Learning Models
The following classification algorithms are implemented:

* **Logistic Regression**
* **K-Nearest Neighbors (KNN)**
* **Naive Bayes**
* **Decision Tree**
* **Support Vector Machine (SVM)**
The models are evaluated using:
* Accuracy Score
* F1 Score
* Classification Report
---
## 🔄 Project Workflow
```text
Dataset
   ↓
Exploratory Data Analysis
   ↓
Data Cleaning & Preprocessing
   ↓
Train-Test Split
   ↓
Feature Scaling
   ↓
Model Training
   ↓
Model Evaluation
   ↓
Model Comparison
   ↓
Best Model Selection
   ↓
Model Serialization
```

---

## 📊 Exploratory Data Analysis

The notebook performs EDA to understand:

* Dataset structure
* Feature distributions
* Missing values
* Relationships between features
* Target variable distribution
* Important patterns in the data
---
## 🧹 Data Preprocessing
The preprocessing pipeline includes:
1. Data cleaning
2. Feature and target separation
3. Train-test splitting
4. Feature scaling using `StandardScaler`

Scaling is particularly important for distance-based and margin-based algorithms such as **KNN and SVM**.

---

## 📈 Model Evaluation

Each model is trained on the training dataset and evaluated on the test dataset.

The project compares models using:

| Model               |               Accuracy |               F1 Score |
| ------------------- | ---------------------: | ---------------------: |
| Logistic Regression | Calculated in Notebook | Calculated in Notebook |
| KNN                 | Calculated in Notebook | Calculated in Notebook |
| Naive Bayes         | Calculated in Notebook | Calculated in Notebook |
| Decision Tree       | Calculated in Notebook | Calculated in Notebook |
| SVM                 | Calculated in Notebook | Calculated in Notebook |

The **KNN model** is selected and saved for future prediction.

---

## 💾 Saved Model Files

The project saves the trained components using `joblib`:

```text
KNN_Heart.pkl
scaler.pkl
columns.pkl
```

### `KNN_Heart.pkl`

Trained K-Nearest Neighbors classification model.

### `scaler.pkl`

Saved `StandardScaler` used during preprocessing.

### `columns.pkl`

Stores the feature column names used by the model.

Keeping the scaler and feature columns is important so that future input data is processed consistently with the training data.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**
* **Joblib**
* **Jupyter Notebook**

---

## 📂 Project Structure

```text
HeartDiseasePrediction/
│
├── HeartDiseases.ipynb
├── KNN_Heart.pkl
├── scaler.pkl
├── columns.pkl
├── README.md
└── dataset/
    └── heart_disease.csv
```

> File names may vary depending on the dataset and final project structure.

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/HeartDiseasePrediction.git
```

### 2. Navigate to the project directory

```bash
cd HeartDiseasePrediction
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
HeartDiseases.ipynb
```

and run the cells sequentially.

---

## 🧠 Prediction Pipeline

For making predictions with the saved model:

```text
Patient Input
     ↓
Feature Formatting
     ↓
Saved Scaler
     ↓
KNN Model
     ↓
Prediction
     ↓
Heart Disease / No Heart Disease
```
---
## 🌟 Key Features
* Exploratory Data Analysis
* Data preprocessing and cleaning
* Feature scaling
* Multiple ML algorithm comparison
* Accuracy and F1-score evaluation
* KNN-based heart disease prediction
* Trained model persistence using Joblib
* Reusable preprocessing pipeline

---

## 🔮 Future Improvements

* Build a web interface using **Streamlit, Flask, or FastAPI**
* Add real-time prediction functionality
* Perform hyperparameter tuning
* Add cross-validation
* Improve model performance using ensemble techniques
* Add confusion matrix and ROC-AUC visualization
* Deploy the prediction system as a web application
* Add explainable AI techniques such as SHAP

---

## ⚠️ Disclaimer

This project is developed for **educational and research purposes**. Predictions generated by this machine learning model should not be considered medical advice or a clinical diagnosis.

Always consult a qualified healthcare professional for medical evaluation and treatment decisions.

---

## 👨‍💻 Author

**Mohit Kumar Pandey**

If you found this project useful, consider giving the repository a ⭐.
