# 🌱 Crop Recommendation System Using Machine Learning

## 📌 Project Overview

This project implements a Crop Recommendation System using Machine Learning techniques.
It analyzes soil and environmental factors to predict the most suitable crop for cultivation.

The system uses:
- Data preprocessing
- Feature scaling
- Correlation analysis
- Decision Tree Classifier
- XGBoost Classifier
- Hyperparameter tuning (GridSearchCV)

to build and evaluate predictive models.

---

## 📂 Project Structure

  Crop_recommendation.ipynb # Main Jupyter Notebook
  
  Crop_Recommendation.csv # Dataset (required)
  
  README.md # Project documentation
  
---

## 📊 Dataset

The dataset (Crop_Recommendation.csv) contains information such as:

- Nitrogen
- Phosphorus
- Potassium
- Temperature
- Humidity
- pH
- Rainfall
- Crop (Target Variable)

Each row represents environmental and soil conditions for a crop.

---

## ⚙️ Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

## 🚀 Installation

### 1️⃣ Clone the Repository (Optional)

```bash
git clone https://github.com/prachishende007/Crop_Recommendation_System.git
cd crop-recommendation
```
### 2️⃣ Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost

```
### ▶️ How to Run

- Make sure Crop_Recommendation.csv is in the correct path.

- Open Jupyter Notebook:

  ```bash
  jupyter notebook
  ```
- Open:

  ```bash
  Crop_recommendation.ipynb
  ```
-Run all cells in order.

---

### 📈 Models Used
- 🌳 Decision Tree Classifier
  - Criterion: Gini / Entropy
  - Tuned using GridSearchCV
  - Used for baseline performance
- ⚡ XGBoost Classifier
   - Advanced boosting algorithm
   - Better performance and generalization
   - Tuned using GridSearchCV

---

### ✅ Results

- The models are evaluated using:
  -Accuracy Score
  -Cross-validation
  
XGBoost generally provides higher accuracy than Decision Tree.
(Exact accuracy depends on dataset and hyperparameters.)

---

### 📌 Future Enhancements
- Add Random Forest model
- Deploy as a web app (Flask / Streamlit)
- Add real-time prediction interface
- Improve feature engineering
- Handle missing values

---

### 👨‍💻 Author
Developed by: Prachi Shende

Project: Crop Recommendation System

Field: Machine Learning / Data Science
