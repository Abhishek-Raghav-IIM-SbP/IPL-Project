# IPL-Project
# CART Model with One-Hot Encoding

## 📘 Project Overview

This project implements a **CART (Classification and Regression Tree)** model to predict cricket match outcomes. It demonstrates a complete machine learning workflow — from data preprocessing and one-hot encoding to model training, evaluation, and interpretation.

## 📂 Dataset

* File: `matches.csv`
* Description: Contains IPL match details such as teams, winner, result margin, etc.
* Source: [Specify source or mention if it's self-collected]

## ⚙️ Steps Performed

1. Data loading and cleaning
2. Dropping irrelevant or null-heavy columns
3. One-hot encoding of categorical variables
4. Splitting dataset into training and testing sets
5. Training the Decision Tree (CART) model
6. Evaluating using accuracy and confusion matrix

## 🧠 Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

## 📈 Results

* Achieved good classification accuracy on test data
* Key match features identified using feature importance from CART

## 🚀 How to Run

1. Clone the repository
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook:

   ```bash
   jupyter notebook "Data Mining - Notebook 1 - CART - With onehot.ipynb"
   ```

## 🧩 Future Improvements

* Add more evaluation metrics (F1-score, ROC-AUC)
* Apply hyperparameter tuning using GridSearchCV
* Visualize the decision tree for better interpretability

## 👤 Author

**Abhishek Raghav**
