# 📊 Customer Churn Prediction: Model Development, Validation, and Deployment

### 🧾 Overview
This project addresses **customer churn prediction** within the telecommunications industry using **predictive analytics**. The goal is to identify customers most likely to churn before they leave, enabling the company to optimize retention strategies.

Two primary models were developed and compared:
- **Logistic Regression** (Predictive Scoring)
- **Decision Tree Classifier** (Rule Induction / CHAID Proxy)

Due to compatibility issues with the proprietary `CHAID-Py` library, a Scikit-learn Decision Tree was used as a proxy for rule generation.

---

### 🎯 Objectives
1. Perform comprehensive **data preparation and exploratory analysis**.  
2. Develop an **interpretable rule-induction model** (CHAID or proxy).  
3. Compare the **Decision Tree** and **Logistic Regression** models using performance metrics like ROC-AUC, Lift, and Gains.  
4. Propose a complete framework for **model deployment and continuous monitoring**.  

---

### 📂 Dataset Description
- **Source:** Telco Customer Churn Dataset  
- **Total Records:** 7,043  
- **Features:** 21  
- **Target Variable:** `Churn`

**Data Cleaning and Preparation Steps**
- Converted `TotalCharges` to numeric and imputed 11 missing values.
- Removed **22 duplicate records**, resulting in 7,021 unique observations.
- Applied **One-Hot Encoding** for categorical variables.
- Handled **class imbalance** (73% vs 27%) through metric adjustments.
- Binned continuous features (e.g., `MonthlyCharges`, `TotalCharges`) for CHAID compatibility.

---

### 🧠 Model Development

#### 1. Logistic Regression (Champion Model)
- Trained on **One-Hot Encoded features**.
- Provided the best performance for scoring and interpretability.

#### 2. Decision Tree Classifier (CHAID Proxy)
- Used **Label Encoded Discretized data**.
- Implemented with parameters `max_depth=5` and `min_samples_split=100` to ensure a shallow, interpretable structure.

---

### 📈 Model Validation
- **Validation Method:** Hold-out split (70% train / 30% test, stratified by churn rate).  
- **Metrics Used:** ROC-AUC, Accuracy, Lift, and Gains.

| Model | Accuracy | ROC-AUC |
|--------|-----------|----------|
| Decision Tree (CHAID Proxy) | 0.7893 | 0.8231 |
| Logistic Regression (Champion) | 0.8125 | 0.8452 |

**Champion Model:** Logistic Regression  
**ROC-AUC:** 0.8452  
**Lift (Top 10%):** 2.5×  
**Gains:** Captures ~70% of churners within top 30% risk segment.

---

### 🔍 Key Insights
- **Contract Type** is the strongest churn indicator.
- Customers with **Month-to-month contracts** and **no OnlineSecurity** show the highest risk of churn.
- Offering bundled services and promoting longer-term contracts can significantly reduce churn.

---

### ⚙️ Deployment Strategy
**1. Model Serialization**  
- Serialized the Logistic Regression model using **Joblib**:  
  `champion_model_logreg.joblib`

**2. Production Pipeline**  
- New customer data undergoes **identical preprocessing** (OHE encoding, imputation) before scoring.  

**3. Model Maintenance**  
- Continuous monitoring of **live ROC-AUC** with threshold alerts.  
- **Retraining every 3–6 months** using the latest dataset.  
- **A/B testing** for challenger models before deployment.

---

### 🧩 Technical Stack
- **Language:** Python  
- **Libraries:** Scikit-learn, Pandas, NumPy, Matplotlib, Joblib  
- **Frameworks Used:** CHAID-Py (proxy via Scikit-learn Decision Tree)  
- **Deployment Tools:** Joblib, PMML (recommended for cross-platform use)

---

### 📊 Business Impact
- Enables **data-driven retention strategies**.
- Reduces marketing costs by targeting **high-risk customers** efficiently.
- Supports **real-time churn scoring** and continuous improvement through A/B testing.


