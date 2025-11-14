# MSCS 634 — Lab 4: Regression Analysis with Regularization Techniques

## Overview

This lab focuses on implementing and comparing several regression techniques using the **Diabetes Dataset** from `sklearn.datasets`.  
The goal is to understand how different regression models behave, how they generalize to unseen data, and how regularization helps prevent overfitting.

The lab includes:

- **Simple Linear Regression**
- **Multiple Linear Regression**
- **Polynomial Regression** (degree 2 and 3)
- **Ridge Regression**
- **Lasso Regression**

Each model is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

---

## Purpose of the Lab

The purpose of this lab is to apply a variety of regression techniques both basic and regularized to a real dataset and compare their performance.  
Particular emphasis is placed on:

- Understanding the effect of using one feature vs. multiple features  
- Observing the impact of polynomial expansion on model complexity  
- Comparing unregularized models to models with **L1 (Lasso)** and **L2 (Ridge)** penalties  
- Identifying overfitting and underfitting behaviors  
- Developing skills in interpreting regression metrics and visualizations  

---

## Running the Notebook

### **1. Create a virtual environment (recommended)**

```bash
python -m venv venv
```

### **2. Activate the environment**

**Windows**
```bash
venv\Scripts\activate
```

**macOS/Linux**
```bash
source venv/bin/activate
```

### **3. Install dependencies**

If you use a requirements file:
```bash
pip install -r requirements.txt
```

Or install packages manually:
```bash
pip install numpy pandas scikit-learn matplotlib jupyter
```

### **4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the file:

```
MSCS_634_Lab_4.ipynb
```

Run all cells from top to bottom.

---

## Dataset Description

The Diabetes dataset contains **442 samples** with **10 standardized numeric features**, including:

- Age  
- Sex  
- BMI  
- Blood pressure  
- 6 serum measurements  

The target variable represents **disease progression** one year after baseline.

This dataset is appropriate for regression analysis and regularization experiments due to:

- Moderate size  
- Standardized features  
- Linear and nonlinear relationships  

---

## Summary of Results

Below is a summary of the model performances (sorted by R²):

| Model | MAE | MSE | RMSE | R² |
|------|------|--------|--------|------|
| **Lasso Regression (alpha = 1.0)** | 42.80 | 2824.57 | 53.15 | **0.4669** |
| Ridge Regression (alpha = 10.0) | 42.86 | 2875.78 | 53.63 | 0.4572 |
| Lasso Regression (alpha = 0.1) | 42.81 | 2884.62 | 53.71 | 0.4555 |
| Ridge Regression (alpha = 1.0) | 42.81 | 2892.01 | 53.78 | 0.4541 |
| Ridge Regression (alpha = 0.1) | 42.80 | 2899.05 | 53.84 | 0.4528 |
| **Multiple Linear Regression** | 42.79 | 2900.19 | 53.85 | 0.4526 |
| Lasso Regression (alpha = 10.0) | 44.76 | 2933.83 | 54.16 | 0.4463 |
| Polynomial Regression (deg 2) | 43.58 | 3096.03 | 55.64 | 0.4156 |
| Simple Linear Regression (BMI) | 52.26 | 4061.83 | 63.73 | 0.2333 |
| Polynomial Regression (deg 3) | 164.85 | 82446.05 | 287.13 | **-14.5613** |

---

## Key Insights & Interpretation

### **1. Best-Performing Model**
The best overall performance came from:  
👉 **Lasso Regression (alpha = 1.0)**  
This model achieved the highest R² (≈ 0.47) and the lowest RMSE.

Lasso’s L1 penalty likely helped by shrinking weak features to zero, improving generalization.

---

### **2. Impact of Feature Choice**
- Simple Linear Regression using **BMI only** performed poorly (R² ≈ 0.23).  
- Using **all 10 features** improved performance significantly (R² ≈ 0.45).  

➡️ Conclusion: Diabetes progression depends on multiple health indicators, not just BMI.

---

### **3. Polynomial Regression & Overfitting**
- Degree 2 polynomial improved flexibility but did **not** outperform regularized models.  
- Degree 3 polynomial **severely overfit**, giving R² < -14.

➡️ High-degree polynomial models become too complex for this dataset.

---

### **4. Effect of Regularization**
Both Ridge and Lasso provided slight improvements over standard multiple regression.

- **Ridge** shrinks coefficients smoothly (L2 penalty).  
- **Lasso** can shrink coefficients to zero (L1 penalty), performing implicit feature selection.  

Moderate alpha values (0.1–1.0) produced the best results.

---

## Challenges and Decisions

### **1. Choosing the Feature for Simple Regression**
The BMI feature was selected because it is a well-known predictor of diabetes-related health outcomes.

### **2. Selecting Polynomial Degrees**
Degrees 2 and 3 were tested:
- Degree 2 performed moderately well.
- Degree 3 immediately showed overfitting and instability.

Higher degrees were avoided due to computational cost and overfitting likelihood.

### **3. Choosing Regularization Strengths (Alpha)**
Alphas 0.1, 1.0, and 10.0 were chosen to demonstrate:
- Light regularization  
- Moderate regularization  
- Strong regularization  

Alpha = 1.0 for Lasso yielded the best model.

---

## Conclusion

This lab demonstrated the strengths and weaknesses of different regression approaches:

- **Regularization improves generalization** and slightly outperforms unregularized linear regression.
- **Too simple (BMI only) or too complex (degree 3 polynomial)** models perform poorly.
- The **best balance** came from **Lasso Regression (alpha = 1.0)**.

The combination of evaluation metrics, visualizations, and comparisons helps build a solid understanding of regression behavior on real data.

