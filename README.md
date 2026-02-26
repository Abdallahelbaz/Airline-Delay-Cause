# ✈️ Linear Regression — Airline Delay Prediction

This project demonstrates a complete machine learning workflow using Linear Regression on the Airline Delay Cause dataset.  
The goal is to predict **late_aircraft_ct** (number of delays caused by late aircraft) based on historical airline delay data.

---

## 📊 Dataset
**Airline Delay Cause Dataset**

The dataset contains airline delay statistics including:

- carrier information  
- airport information  
- delay causes  
- flight statistics  

In this project, unnecessary categorical columns were removed and missing values were handled before modeling.

---

## ⚙️ Project Workflow

The notebook follows a standard ML pipeline:

1. Data loading (CSV)
2. Exploratory inspection
3. Handling missing values
4. Feature selection / column removal
5. Train–test split
6. Linear Regression training
7. Model evaluation

---

## 🧠 Model

**Algorithm:** Linear Regression  
**Target variable:** `late_aircraft_ct`

All remaining numerical features were used as predictors after preprocessing.

---

## 🛠️ Technologies Used

- Python  
- Pandas  
- Scikit-learn  
- Jupyter Notebook  

---

## ▶️ How to Run

1. Open the notebook: