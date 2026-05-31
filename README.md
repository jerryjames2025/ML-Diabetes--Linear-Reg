# 🩺 Diabetes Disease Progression Prediction using Linear Regression

A machine learning project that predicts diabetes disease progression using the Diabetes dataset from Scikit-Learn and a Linear Regression model. The notebook demonstrates data loading, preprocessing, model training, evaluation, and visualization of predictions.

---

## 📖 Overview

This project uses the built-in Diabetes dataset provided by Scikit-Learn to build a regression model capable of predicting a quantitative measure of disease progression one year after baseline.

The notebook covers:

- Dataset loading
- Data exploration
- Train-test splitting
- Linear Regression model training
- Prediction generation
- Model evaluation
- Data visualization

---

## ✨ Features

- Diabetes dataset analysis
- Linear Regression implementation
- Train-Test Split
- Model training and prediction
- Mean Squared Error (MSE) evaluation
- R² Score evaluation
- Prediction visualization
- Beginner-friendly machine learning workflow

---

## 📂 Dataset

The project uses the Diabetes dataset available in Scikit-Learn.

### Dataset Information

- 442 samples
- 10 baseline variables
- Continuous target variable

### Features

| Feature | Description |
|----------|------------|
| age | Age of patient |
| sex | Gender |
| bmi | Body Mass Index |
| bp | Average Blood Pressure |
| s1 | Total Serum Cholesterol |
| s2 | Low-Density Lipoproteins |
| s3 | High-Density Lipoproteins |
| s4 | Total Cholesterol / HDL |
| s5 | Serum Triglycerides |
| s6 | Blood Sugar Level |

### Target Variable

Disease progression measure after one year.

---

## 🛠 Technologies Used

- Python
- Scikit-Learn
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Google Colab

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/diabetes-prediction-ml.git
cd diabetes-prediction-ml
```

Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## ▶️ Usage

Run the notebook:

```bash
jupyter notebook Diabetes-ML.ipynb
```

Or open directly in Google Colab.

---

## 🧠 Machine Learning Workflow

```text
Load Diabetes Dataset
          ↓
Data Exploration
          ↓
Train-Test Split
          ↓
Linear Regression Model
          ↓
Model Training
          ↓
Prediction
          ↓
Performance Evaluation
          ↓
Visualization
```

---

## 📊 Model Evaluation

The model is evaluated using:

### Mean Squared Error (MSE)

Measures the average squared difference between actual and predicted values.

### R² Score

Measures how well the regression model explains the variance in the target variable.

Example:

```python
print("MSE:", mean_squared_error(y_test, y_pred))
print("R2 Score:", r2_score(y_test, y_pred))
```

---

## 📈 Visualization

The notebook generates scatter plots comparing:

- Actual values
- Predicted values

This visualization helps evaluate the quality of predictions and identify prediction patterns.

Example:

```python
sns.scatterplot(x=y_test, y=y_pred)
```

---

## 📋 Project Structure

```text
Diabetes-Prediction/
│
├── Diabetes-ML.ipynb
├── README.md
└── requirements.txt
```

---

## 🎯 Results

The Linear Regression model learns relationships between patient health indicators and diabetes progression.

Output includes:

- Model Coefficients
- Model Intercept
- Mean Squared Error
- R² Score
- Prediction Visualization

---

## 🚀 Future Improvements

- Feature Engineering
- Data Scaling
- Polynomial Regression
- Random Forest Regressor
- XGBoost Regressor
- Hyperparameter Tuning
- Web Application Deployment
- Diabetes Risk Prediction Dashboard

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Jerry James**

Machine Learning Enthusiast



---

⭐ If you found this project useful, consider giving it a star on GitHub.
