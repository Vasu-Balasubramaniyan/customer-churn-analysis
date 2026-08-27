# Customer Churn Analysis — Telco Dataset

## 📊 Project Overview
An end-to-end data analysis and machine learning project examining why 
customers cancel their telecom service. Used Python (Pandas, Seaborn, 
Scikit-learn) to clean data, explore churn patterns, and build a predictive 
model that identifies at-risk customers before they leave.

## 🎯 Business Problem
The company wants to understand which customers are most likely to churn 
and why, so it can proactively target retention efforts (discounts, 
outreach, service improvements) instead of losing customers with no warning.

## 🛠️ Tools Used
- **Python** (Pandas, NumPy) — data cleaning and manipulation
- **Matplotlib & Seaborn** — exploratory data visualization
- **Scikit-learn** — logistic regression predictive model
- **Google Colab** — development environment
- **Dataset:** Telco Customer Churn (7,043 customers, 21 features)

## 🧹 Data Cleaning Process
- Converted `TotalCharges` from text to numeric — 11 rows failed conversion, 
  all belonging to customers with `tenure = 0` (brand new customers with no 
  billing history yet)
- Filled these 11 missing values with 0, since they legitimately had no 
  charges yet, rather than dropping them or using an average
- Confirmed zero missing values across all columns after cleaning
- Encoded all categorical (text) columns into numeric format using one-hot 
  encoding for modeling

## 🔍 Key Insights

**1. Contract type is the strongest driver of churn**
| Contract Type | Churn Rate |
|---|---|
| Month-to-month | 42.7% |
| One year | 11.3% |
| Two year | 2.8% |

Month-to-month customers churn **15x more** than two-year contract customers.

**2. Payment method strongly correlates with churn**
| Payment Method | Churn Rate |
|---|---|
| Electronic check | 45.3% |
| Mailed check | 19.1% |
| Bank transfer (automatic) | 16.7% |
| Credit card (automatic) | 15.2% |

**3. Churn risk is highest in a customer's first few months**
New customers (low tenure) churn at a much higher rate than long-tenured 
customers, with risk dropping steadily the longer someone stays.

**4. Churned customers pay higher average monthly charges**
Median monthly charge for churned customers (~$80) is notably higher than 
for retained customers (~$65), suggesting price sensitivity plays a role.

**5. Fiber optic internet customers churn more**
Confirmed by both EDA and the predictive model — likely linked to higher 
cost or service satisfaction issues, worth further investigation.

## 🤖 Predictive Model
Built a Logistic Regression model to predict churn:
- **Accuracy:** 82.2%
- **Recall (Churn class):** 60% — the model correctly identifies 6 out of 
  10 customers who will actually churn
- **Precision (Churn class):** 69%

**Top features increasing churn risk:** Fiber optic internet, Electronic 
check payment, Paperless billing
**Top features reducing churn risk:** Two-year contract, One-year contract, 
Online Security, Tech Support

**Note:** Tenure showed a strong relationship with churn during exploratory 
analysis, but had a smaller model coefficient due to unstandardized feature 
scales — a good candidate for feature scaling in a future iteration.

## 💡 Recommendations
- Incentivize month-to-month customers to switch to annual contracts 
  (e.g., discounted pricing for longer commitments)
- Investigate service quality/pricing concerns for Fiber optic customers
- Encourage automatic payment methods (bank transfer/credit card) over 
  electronic check, possibly through small incentives
- Proactively reach out to customers within their first 2-3 months, since 
  this is the highest-risk window for churn
- Promote add-on services like Online Security and Tech Support, which 
  correlate with higher retention

## 📈 Visuals

**Churn Count by Contract Type**
![Churn Count by Contract Type](screenshots/churn_count_by_contract_type.png)

**Churn by Contract Type (%)**
![Contract Churn](screenshots/contract_churn.png)

**Churn by Payment Method**
![Payment Method Churn](screenshots/payment_method_churn.png)

**Customer Tenure Distribution by Churn**
![Tenure Distribution](screenshots/tenure_distributhin_by_churn.png)

**Monthly Charges by Churn Status**
![Monthly Charges](screenshots/monthly_charges_by_churn.png)

**Top 10 Features Driving Churn**
![Feature Importance](screenshots/feature_importance.png)

**Model Accuracy Report**
![Model Accuracy](screenshots/model_accuracy_report.png)

## 📁 Project Structure

    Customer-Churn-Analysis/
    ├── data/                 # Raw dataset
    ├── notebooks/            # Jupyter/Colab notebook (analysis + model)
    ├── screenshots/          # Charts and output visuals
    └── README.md

## 🚀 How to Reproduce
1. Download the dataset from Kaggle ("Telco Customer Churn" by blastchar)
2. Open `notebooks/churn_analysis.ipynb` in Google Colab or Jupyter
3. Run all cells in order — data cleaning, EDA, and model training are 
   fully documented with comments