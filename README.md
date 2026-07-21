# ♻️ Biochemical Methane Potential (BMP) Prediction using Machine Learning

A machine learning project that predicts **Biochemical Methane Potential (BMP)** and **Electricity Generation Potential** from biodegradable waste using various regression and classification algorithms.

The project aims to reduce the time and cost involved in conventional laboratory BMP tests by providing accurate predictions using data-driven machine learning models.

---

## 📖 Overview

Biochemical Methane Potential (BMP) tests are widely used to estimate methane production from biodegradable waste during anaerobic digestion. However, these experiments are expensive and can take several weeks to complete.

This project applies Machine Learning techniques to predict methane yield and electricity generation using substrate characteristics and digestion parameters. Multiple ML models were evaluated, and the **Decision Tree model** achieved the best overall performance.

---

## 🎯 Objectives

- Predict methane production (BMP)
- Estimate electricity generation potential
- Compare multiple Machine Learning algorithms
- Identify the most influential substrate characteristics
- Reduce dependence on time-consuming laboratory experiments

---

## 📊 Dataset Features

The model uses several physicochemical properties of biodegradable waste, including:

- Moisture Content
- Total Solids (TS)
- Volatile Solids (VS)
- Ash Content
- Carbon
- Hydrogen
- Oxygen
- Nitrogen
- Inoculum-to-Substrate Ratio
- Digestion Temperature
- Retention Time
- Substrate Type

### Target Variables

- Methane Potential (ml CH₄/g VS)
- Electricity Generation Potential (kWh/ton)

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## 🤖 Machine Learning Models

Several machine learning models were implemented and compared, including:

- Linear Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Logistic Regression (for classification tasks)
- K-Nearest Neighbors (KNN)

After evaluating different performance metrics, the **Decision Tree model** produced the best results for both methane and electricity prediction.

---

## 📈 Evaluation Metrics

The models were evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Accuracy
- Precision
- Recall
- F1 Score

---

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/DhritimanMandal/bmp.git
```

### Navigate to the project

```bash
cd bmp
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

---

## 📌 Results

- Successfully predicted methane yield using machine learning.
- Predicted electricity generation from biodegradable waste.
- Decision Tree achieved the best overall performance among all evaluated models.
- Feature analysis identified key parameters affecting methane production.

---

## 🌍 Applications

- Renewable Energy Planning
- Waste-to-Energy Systems
- Smart Waste Management
- Anaerobic Digestion Optimization
- Sustainable Energy Research

---

## 👥 Project Team

| Name |
|------|
| **Dhritiman Mandal** |
| **Sayani Sarkar** |
| **Anish Jha** |
| **Imon Kalyan Murmu** |
| **Sudipta Dhal** |

---

## 📜 License

This project was developed for academic and research purposes.

---

## ⭐ Acknowledgements

This project was completed as a collaborative academic research effort focusing on the application of Machine Learning in renewable energy and biodegradable waste management. Also this was the final year group project for Bachelor of Engineering in Power Engineering in Jadavpur University, Kolkata, India.
