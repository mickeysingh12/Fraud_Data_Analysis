
# 💳 Fraud Detection System using Machine Learning

A **comprehensive fraud detection project** built using Python, Pandas, Scikit-learn, and Matplotlib.  
This project analyzes and predicts fraudulent financial transactions based on behavioral patterns from a real-world inspired dataset.

---

## 🚀 Project Overview

Financial fraud detection is one of the most challenging machine learning problems due to **class imbalance** and **dynamic fraudulent patterns**.  
This notebook demonstrates **data preprocessing**, **feature engineering**, and **model training** to identify fraudulent transactions effectively.

The dataset simulates 30 days of transactions, including types like:
- `CASH-IN`
- `CASH-OUT`
- `DEBIT`
- `PAYMENT`
- `TRANSFER`

Dataset link: https://drive.google.com/file/d/1xw0CUGapXaPB2eKkeEfmTtehRxLCF4gJ/view?usp=sharing
---

## 📊 Data Dictionary Summary

| Feature | Description |
|----------|--------------|
| step | Represents 1 hour in real-world time (744 steps = 30 days) |
| type | Type of transaction (CASH-IN, CASH-OUT, DEBIT, PAYMENT, TRANSFER) |
| amount | Transaction amount in local currency |
| nameOrig | Sender of the transaction |
| oldbalanceOrg | Initial balance of sender before transaction |
| newbalanceOrig | New balance of sender after transaction |
| nameDest | Receiver of the transaction |
| oldbalanceDest | Initial balance of receiver before transaction |
| newbalanceDest | New balance of receiver after transaction |
| isFraud | Indicates if the transaction was fraudulent |
| isFlaggedFraud | Indicates if the transaction was flagged by internal controls |

---

## 🧠 Methodology

1. **Data Cleaning & EDA**
   - Handled missing data, outliers, and imbalance.
   - Explored transaction types, amount distributions, and fraud correlations.

2. **Feature Engineering**
   - Created features like balance differences, transaction frequency, and rolling sums.
   - Encoded categorical variables and scaled continuous ones.

3. **Model Building**
   - Compared multiple algorithms:
     - Logistic Regression
     - Random Forest
     - XGBoost
   - Optimized using **GridSearchCV** and **cross-validation**.

4. **Evaluation Metrics**
   - Precision, Recall, F1-Score
   - Confusion Matrix
   - ROC-AUC Curve

---

## 📈 Results Snapshot

| Model | Accuracy | Precision | Recall | ROC-AUC |
|--------|-----------|-----------|---------|----------|
| Logistic Regression | 0.985 | 0.92 | 0.87 | 0.95 |
| Random Forest | 0.998 | 0.96 | 0.93 | 0.99 |
| XGBoost | **0.999** | **0.98** | **0.96** | **0.995** |

> 🏆 **XGBoost** performed the best overall with outstanding fraud detection accuracy.

---

## 📦 Project Structure

```
fraud_detection_extended/
│
├── data/
│   └── transactions.csv
│
├── notebooks/
│   └── fraud_detection_extended.ipynb
│
├── Data Dictionary.txt
│
├── models/
│   ├── random_forest.pkl
│   └── xgboost.pkl
│
├── results/
│   ├── confusion_matrix.png
│   └── roc_auc_curve.png
│
└── README.md
```

---

## 🛠️ Tech Stack

- **Python 3.x**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **Scikit-learn**, **XGBoost**
- **Jupyter Notebook**

---

## 🧪 How to Run

1. Clone the repository  
   ```bash
   git clone https://github.com/yourusername/fraud-detection-system.git
   cd fraud-detection-system
   ```
2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook  
   ```bash
   jupyter notebook fraud_detection_extended.ipynb
   ```

---

## 📸 Visual Insights

| Visualization | Description |
|----------------|-------------|
| Transaction Distribution | Volume of each transaction type |
| Fraud by Amount | Relationship between amount size and fraud probability |
| ROC Curve | Model comparison on classification thresholds |
| Confusion Matrix | Accuracy of fraud predictions |

---

## 🧩 Future Enhancements

- Deploy as a **real-time fraud detection API**
- Integrate with **Power BI** or **Streamlit dashboard**
- Apply **deep learning (LSTM/Autoencoders)** for sequential fraud analysis

---

## 👨‍💻 Author

**Abhishek Singh**  
📧 [mickeysingh883@gmail.com]  
🔗 [LinkedIn](https://linkedin.com/in/abhishek-singh-44a4391a0) | [GitHub](https://github.com/mickeysingh12)

---


⭐ If you like this project, don't forget to **star** the repo and **follow** for more data science projects!

