# Breast Cancer Classification (Machine Learning Project)

##  Overview
This project focuses on classifying breast cancer tumors as **malignant** or **benign** using multiple machine learning algorithms.

The goal is to compare the performance of different models and identify which algorithm performs best on this dataset.

---

##  Dataset
- Source: `sklearn.datasets.load_breast_cancer`
- Number of samples: 569
- Number of features: 30
- Target classes:
  - 0 → Malignant
  - 1 → Benign

---

##  Preprocessing
- Train-test split: **80% training / 20% testing**
- Feature scaling: **MinMaxScaler (0 → 1 normalization)**

---

##  Implemented Algorithms
The following 7 classification algorithms were implemented and compared:

1. Naive Bayes (GaussianNB)
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Random Forest
5. Support Vector Machine (SVM)
6. Logistic Regression
7. Artificial Neural Network (MLPClassifier)

---

##  Evaluation Metrics
Each model was evaluated using:

- Accuracy (Train & Test)
- Precision
- Recall

A custom function was used to calculate and display metrics for consistency across all models.

---

##  Model Comparison
The models were compared using bar charts based on:

- Training Accuracy
- Testing Accuracy
- Precision
- Recall

This allows visual comparison of model performance.

---

##  Key Observations
- Ensemble models like **Random Forest** generally perform better due to reduced overfitting.
- **ANN** can achieve strong performance but depends on tuning.
- **KNN** performance is sensitive to hyperparameters (e.g., number of neighbors).
- **SVM** performance depends heavily on kernel choice.
- Simpler models like **Logistic Regression** still provide solid baseline results.

---

##  How to Run

1. Clone the repository:
```bash
git clone https://github.com/Ali-RF92/ML---Breast-Canser.git

```bash
2. pip install numpy pandas scikit-learn matplotlib