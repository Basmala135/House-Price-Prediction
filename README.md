# 🏠 California Housing Price Prediction

This project applies **Machine Learning models** to predict house prices in California using the **California Housing dataset**.  
We compare the performance of **Linear Regression** and **Random Forest Regressor** to determine which model better captures the underlying patterns in the data.

---

## 📂 Project Structure
- `notebook.ipynb` → Exploratory Data Analysis (EDA), preprocessing, model training & evaluation  
- `data/` → Dataset (if included, otherwise provide Kaggle/Scikit-learn link)  
- `plots/` → Visualization results (Actual vs Predicted plots, residuals, etc.)  
- `README.md` → Project documentation  

---

## ⚙️ Steps & Methodology

### 1. Exploratory Data Analysis (EDA)
- Summary statistics & missing values check  
- Distribution plots of key features  
- Outlier detection using IQR  

### 2. Data Preprocessing
- Dropped irrelevant columns (`latitude`, `longitude`)  
- Encoded categorical features  
- Train-test split (80/20)  
- Standardization applied for Linear Regression  

### 3. Model Training
- **Linear Regression** as a baseline model  
- **Random Forest Regressor** as an advanced, non-linear model  

### 4. Evaluation Metrics
- **RMSE (Root Mean Squared Error)** → average prediction error in house prices  
- **R² (Coefficient of Determination)** → how much variance in prices is explained by the model  

---

## 📊 Results

| Model             | RMSE ($) | R²    |
|-------------------|----------|-------|
| Linear Regression | 70,255.67 | 0.6297 |
| Random Forest     | 59,118.97 | 0.7378 |

---

## 📈 Visualization

### Actual vs Predicted House Values
![Model Comparison](4da8c6d9-5ac6-4ba8-9eb1-542bab7e980a.png)

- **Linear Regression:** Struggles with high-priced houses, underestimates values.  
- **Random Forest:** Predictions are closer to the diagonal (ideal line), showing better accuracy.  

---

## ✅ Conclusion
- Random Forest significantly outperforms Linear Regression.  
- It reduces average error by ~$11,000 and explains ~11% more variance.  
- Tree-based models are more suitable for capturing the **non-linear relationships** in housing prices.  

---

