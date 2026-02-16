# Diabetes Prediction Using Support Vector Machine: A Machine Learning Approach

## Abstract

This study presents a machine learning-based system for predicting the onset of diabetes mellitus using the PIMA Indians Diabetes Database. A Support Vector Machine (SVM) classifier with a linear kernel is employed to classify patients as diabetic or non-diabetic based on eight medical predictor variables. The dataset comprises 768 instances, which are preprocessed via feature standardization. The model is trained on 80% of the data and evaluated on the remaining 20%, achieving an accuracy of 78.66% on the training set and 77.27% on the test set. The trained model is serialized using the joblib library for future deployment. Additionally, an interactive prediction system is developed to accept user input and return real‑time predictions.

---

## 1. Introduction

Diabetes mellitus is a chronic metabolic disorder characterized by elevated blood glucose levels, which can lead to severe complications if not diagnosed early. Machine learning techniques have shown promise in assisting early diagnosis by analyzing patient data. This work utilizes the widely‑used PIMA Indians Diabetes Dataset to build a predictive model based on a Support Vector Machine (SVM). The objective is to develop a robust classifier and to provide a practical tool for diabetes prediction.

---

## 2. Dataset

The dataset originates from the National Institute of Diabetes and Digestive and Kidney Diseases and is available on Kaggle. It contains 768 samples, each with 8 numerical features and a binary outcome variable.

**Features**:
- `Pregnancies`: Number of times pregnant
- `Glucose`: Plasma glucose concentration (2 hours in an oral glucose tolerance test)
- `BloodPressure`: Diastolic blood pressure (mm Hg)
- `SkinThickness`: Triceps skinfold thickness (mm)
- `Insulin`: 2‑Hour serum insulin (mu U/ml)
- `BMI`: Body mass index (weight in kg/(height in m)²)
- `DiabetesPedigreeFunction`: Likelihood of diabetes based on family history
- `Age`: Age in years
- `Outcome`: Class label (0 = non‑diabetic, 1 = diabetic)

---

## 3. Methodology

### 3.1. Data Preprocessing
- The dataset is loaded into a Pandas DataFrame.
- Basic exploratory analysis is performed to understand distributions and class balance.
- Features and target are separated: `X` contains all predictor columns, `Y` contains the `Outcome`.
- Feature standardization is applied using `StandardScaler` to bring all features to a common scale (mean = 0, standard deviation = 1).

### 3.2. Train‑Test Split
The standardized data is split into training (80%) and testing (20%) sets using `train_test_split` with stratification to preserve the class distribution. A fixed random state ensures reproducibility.

### 3.3. Model Training
A linear Support Vector Machine classifier (`SVC` with `kernel='linear'`) is instantiated and trained on the training data.

### 3.4. Evaluation
Predictions are made on both training and test sets, and accuracy scores are computed using `accuracy_score` from scikit‑learn.

### 3.5. Prediction System
An interactive cell prompts the user to enter the eight feature values as a comma‑separated list. The input is converted to a NumPy array, standardized using the previously fitted scaler, and passed to the trained model to output a prediction.

### 3.6. Model Persistence
The trained SVM model is saved to disk as `trained_model.pkl` using the `joblib` library for later use without retraining.

---

## 4. Results

- **Training Accuracy**: 78.66%
- **Test Accuracy**: 77.27%

The close values indicate that the model generalizes well without overfitting.

---

## 5. Conclusion

A linear SVM classifier was successfully implemented to predict diabetes with satisfactory accuracy. The model, along with the preprocessing scaler, can be saved and reused. The interactive prediction system provides a user‑friendly interface for real‑time classification, making it a practical tool for preliminary screening.

---

