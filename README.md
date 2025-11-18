# aimltask3
linear regression 
# House Price Prediction using Linear Regression

This project implements **Simple Linear Regression** and **Multiple Linear Regression** on a House Price Dataset using **Python, Scikit‑Learn, Pandas, and Matplotlib**.

---

## 📌 Project Objective

To build a model that predicts house prices based on features such as area, bedrooms, bathrooms, parking, furnishing status, and more.

---

## 📂 Dataset Description

The dataset contains the following columns:

* **price** (target)
* **area**
* **bedrooms**
* **bathrooms**
* **stories**
* **parking**
* **mainroad** (Yes/No)
* **guestroom** (Yes/No)
* **basement** (Yes/No)
* **hotwaterheating** (Yes/No)
* **airconditioning** (Yes/No)
* **prefarea** (Yes/No)
* **furnishingstatus** (furnished / semi-furnished / unfurnished)

Categorical columns were encoded into boolean (0/1) columns.

---

## 🛠 Tools & Libraries Used

* Python
* Pandas
* NumPy
* Scikit‑Learn
* Matplotlib

---

## 🔄 Steps Performed

### 1. **Importing the dataset**

Loaded the dataset using Pandas and checked basic info and missing values.

### 2. **Data Preprocessing**

* Categorical columns were converted using one‑hot encoding.
* Boolean columns were kept as True/False (treated as 1/0).
* Verified numerical and categorical data types.

### 3. **Train–Test Split**

Split the data into:

* **X** → features (all columns except price)
* **y** → target (price)

Using:

```python
train_test_split(X, y, test_size=0.2, random_state=42)
```

### 4. **Model Training**

* Trained **Simple Linear Regression** using `area` only.
* Trained **Multiple Linear Regression** using all features.

### 5. **Model Evaluation**

Calculated:

* **MAE** (Mean Absolute Error)
* **MSE** (Mean Squared Error)
* **R² Score**

These metrics show how well the model predicts house prices.

### 6. **Plotting the Regression Line**

For simple regression (area vs price), plotted:

* scatter plot of actual values
* regression line of predicted values

### 7. **Coefficient Interpretation**

Interpreted how each feature affects house price.
Examples:

* If coefficient of `area` = **120**, then:

  > For every 1 sq.ft increase in area, the price increases by Rs. 120.
* If `airconditioning_yes` = **30000**, then:

  > Houses with air conditioning are Rs. 30,000 more expensive.

---

## 📊 Results Summary

* The regression line shows a positive relationship between area and price.
* Multiple regression revealed which features have the highest impact on price.
* Boolean encoded features (AC, basement, furnishing status) significantly influence the price.
* Evaluation metrics confirmed model performance.

---

## ✔️ Conclusion

This project successfully demonstrates:

* Data preprocessing for linear regression
* Use of one‑hot encoding
* Simple & multiple linear regression model building
* Plotting and interpreting regression results
* Evaluating prediction performance

The project can be extended with:

* Polynomial Regression
* Regularization (Lasso, Ridge)
* Feature scaling

---

## 📁 How to Run the Project

1. Install dependencies:

```
pip install numpy pandas scikit-learn matplotlib
```

2. Run the Python script or Jupyter notebook step by step.
3. View results in console & graphs.

---

## 📝 Author

Project completed as part of Task 3: Linear Regression (Simple & Multiple).
