# Titanic-Survival-Prediction
Predicts Titanic passenger survival using a Logistic Regression model. Includes data preprocessing, feature scaling, model training, evaluation, and prediction for new passengers.

## Project Overview
The goal of this project is to analyze the Titanic dataset and build a model that predicts survival chances based on features such as:
- Passenger class  
- Gender  
- Age  
- Fare  
- Family size  
- Embarkation point  

---

## Steps Involved

### 1. Data Preprocessing
- Loaded the dataset (`Titanic-Dataset.csv`)
- Handled missing values in columns like **Age** and **Embarked**
- Created a new feature **HasCabin** (1 if cabin info available, else 0)
- Dropped irrelevant columns (`Cabin`, `Ticket`, `PassengerId`, `Name`)

### 2. Feature Encoding
- Converted **Sex** using Label Encoding  
- One-hot encoded the **Embarked** column  

### 3. Feature Scaling
- Scaled numerical columns (`Age`, `Fare`) using **StandardScaler**

### 4. Model Training
- Used **Logistic Regression** from Scikit-learn  
- Split data into 80% training and 20% testing  

### 5. Evaluation
- Evaluated the model using:
  - Accuracy  
  - Precision  
  - Recall  
  - F1 Score  
  - Confusion Matrix Visualization  

---

## Model Performance
Example output metrics:
Accuracy : 0.83
Precision: 0.79
Recall : 0.74
F1 Score : 0.76

yaml
Copy code

---

## Prediction Example
The model predicts survival for a new passenger based on their data:

```python
new_passenger = {
    'Pclass': 1,
    'Sex': 1,
    'Age': 25,
    'SibSp': 0,
    'Parch': 0,
    'Fare': 723.25,
    'HasCabin': 0,
    'Embarked_Q': 0,
    'Embarked_S': 0
}
Output:
Survived
```
Libraries Used
pandas
numpy
scikit-learn
matplotlib

Author
Talha
Machine Learning Project — Titanic Survival Prediction
Developed in Google Colab / Jupyter Notebook
