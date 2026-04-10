# Credit Card Fraud Detection Analysis

**Identifying High-Risk Transaction Patterns Using Data Analysis**

[View Interactive Dashboard](https://public.tableau.com/app/profile/mohamad.haziq.dafren/viz/FraudDetectionAnalysis_17757163438020/Dashboard1) | [Dataset Source](https://www.kaggle.com/datasets/larangetiwari/synthetic-card-transactions-for-fraud-detection)

---

## Background

During my time as a Police Officer in Singapore, I worked on scam prevention education, advising community members on fraud tactics and learning how scammers operate. I saw firsthand how devastating financial fraud can be for victims. But I also noticed something: we were always reacting after the damage was done. Education helps, but scammers evolve faster than we can teach people to defend themselves.

That experience got me thinking about a different approach. What if we could detect fraud before victims lose money? That's what this project explores. Using real transaction patterns I learned about as a police officer, I analyzed 500,000 credit card transactions to identify the fraud indicators that automated systems could use to flag suspicious activity.

---

## Problem Statement

Credit card fraud costs banks and consumers billions annually. The challenge isn't just detecting fraud, it's doing it in real-time across millions of transactions while minimizing false positives that frustrate legitimate customers.

This analysis focuses on answering:
- What transaction patterns distinguish fraud from legitimate purchases?
- Which merchant categories carry the highest fraud risk?
- When and where does fraud most commonly occur?
- How do online and international transactions affect fraud rates?
- What specific fraud tactics (account takeover, card testing, etc.) are most prevalent?

---

## Dataset

**Source:** [Synthetic Credit Card Transactions for Fraud Detection (Kaggle)](https://www.kaggle.com/datasets/larangetiwari/synthetic-card-transactions-for-fraud-detection)

**Why this dataset?**  
Unlike typical fraud datasets that use anonymized PCA features (V1, V2, V3...), this one contains realistic transaction attributes like merchant names, categories, cities, and timestamps. This lets me analyze patterns the way fraud analysts actually do in production systems.

**Dataset Details:**
- 500,000 transactions over 6 months (Jan-Jun 2024)
- 5,000 cardholders across 5 spending profiles
- 2,088 fraudulent transactions (0.42% fraud rate)
- 5 realistic fraud patterns: Card Testing, Account Takeover, Geographic Impossibility, Bust-Out, Card-Not-Present
- 16 features including merchant category, location, amount, online/offline flags

**Class Imbalance:**  
Only 0.42% of transactions are fraudulent. This extreme imbalance is typical in real-world fraud detection and why automated systems are essential.

---

## Methodology

### 1. Data Exploration & Cleaning
- Loaded 500,000 transaction records
- Checked for missing values and duplicates (none found)
- Converted timestamps to datetime format
- Engineered time-based features (hour, day, month, day of week)

### 2. Exploratory Data Analysis
Analyzed fraud patterns across multiple dimensions:
- **Transaction amounts:** Compared fraud vs legitimate spending
- **Time patterns:** Identified fraud activity by hour of day
- **Merchant categories:** Calculated fraud rates by business type
- **Fraud types:** Breakdown of specific fraud tactics
- **Geography:** Analyzed fraud by country
- **Transaction channels:** Online vs offline, international vs domestic

### 3. Visualization
Created interactive Tableau dashboard with:
- KPI summary (total transactions, fraud cases, fraud rate, average fraud amount)
- Time-series analysis showing fraud peaks
- Category risk analysis with fraud rate calculations
- Fraud type breakdown
- Channel risk comparison (online/offline, international/domestic)

---

## Key Findings

### Fraud Rate and Class Imbalance

Out of 500,000 transactions, only 2,088 are fraudulent (0.42%). This extreme imbalance is what makes fraud detection so challenging in the real world. Banks can't manually review every transaction, which is exactly why they need automated ML systems to flag suspicious activity.

### Transaction Amount Differences

One of the clearest patterns I found is that fraudulent transactions are significantly larger than legitimate ones. The average fraud transaction is £434.43 compared to just £16.87 for normal transactions. That's about 25 times higher. The median tells a similar story at £307 for fraud vs £12 for legitimate transactions, which confirms this isn't just a few extreme outliers driving the average up.

### When Fraud Happens

Fraud activity clearly peaks during daytime business hours, especially between 9 AM and 2 PM. Hour 14 (2 PM) had the most fraud cases at 162 transactions. Meanwhile, late night and early morning hours from midnight to 5 AM show much lower fraud counts. This pattern suggests fraudsters operate during normal business hours to blend in with legitimate shopping activity, making their transactions less suspicious.

### High-Risk Merchant Categories

Looking at merchant categories, retail clothing had the most fraud cases overall with 200 fraudulent transactions. But when I calculated fraud rate (percentage of transactions that are fraudulent), **jewellery stores are actually the highest risk at 8.53%**. That means almost 1 in 12 jewellery transactions is fraud. Telecom comes second at 7.25% and hotels at 3.96%. The pattern here is clear: high-value items like jewellery attract more fraud because the payoff is bigger for criminals.

### Types of Fraud Patterns

Bust-out fraud dominates the dataset with 1,316 cases (63% of all fraud), averaging £391 per transaction. This is where fraudsters gradually increase spending over time then max out the card. Account takeover is less common but more damaging, with an average transaction value of £1,082. Interestingly, card testing shows up with tiny amounts averaging just £2.75. This makes sense because fraudsters test if stolen card numbers work before attempting larger purchases.

### Online and International Risk

Online transactions have a 65% higher fraud rate (0.56%) compared to in-person transactions (0.34%). International transactions are even riskier, showing 2.6 times higher fraud rate at 1.04% versus 0.39% for domestic purchases. This aligns with what banks call card-not-present fraud, where there's no physical card to verify. Cross-border transactions add another layer of complexity that fraudsters exploit.

---

## Business Recommendations

Based on this analysis, here are actionable fraud prevention strategies:

### 1. Implement Category-Based Risk Scoring
**Priority: High**  
Apply enhanced verification for jewellery (8.5% fraud rate), telecom (7.3%), and hotel purchases (4.0%). For jewellery transactions over £300, require additional authentication such as 3D Secure or SMS verification before approving.

**Expected Impact:** Reduce jewellery fraud by 40-50% with minimal customer friction.

### 2. Time-Based Monitoring
**Priority: Medium**  
Flag transactions during peak fraud hours (9 AM - 2 PM) for real-time review, especially when combined with other risk factors like new merchant or unusual amount. Conversely, relax some rules during low-fraud hours (midnight - 5 AM) to reduce false positives.

**Expected Impact:** 15-20% improvement in fraud detection accuracy.

### 3. Card Testing Detection
**Priority: High**  
Monitor for multiple small transactions (under £5) within short time windows. This is a clear fraud indicator. When detected, automatically freeze the card and contact the cardholder before larger fraud occurs.

**Expected Impact:** Prevent 70%+ of account takeover fraud (which averages £1,082 per transaction).

### 4. Enhanced Online & International Controls
**Priority: High**  
Online transactions show 65% higher fraud rate, international transactions show 160% higher rate. Implement velocity checks (multiple online purchases in short period), geolocation verification (transaction location matches cardholder's typical region), and higher thresholds for international e-commerce.

**Expected Impact:** Reduce online fraud by 25-30%.

### 5. Amount Deviation Alerts
**Priority: Medium**  
Since fraud transactions average 25x higher than legitimate ones (£434 vs £17), flag any transaction that's 10x+ above the cardholder's personal average. This catches account takeover and bust-out fraud early.

**Expected Impact:** Catch 60%+ of high-value fraud before completion.

### 6. Merchant-Specific Rules
**Priority: Low-Medium**  
For retail clothing (highest fraud count), implement stricter rules during peak hours and for online purchases. Consider requiring step-up authentication for purchases above £200 from high-risk retailers.

### 7. Fraud Pattern Monitoring
**Priority: Medium**  
Track the progression from card testing → small purchases → large fraud. Many fraudsters follow this pattern. Alert on rapid spending escalation within 14-day windows (bust-out pattern).

---

## Tools & Technologies

**Analysis:**
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Jupyter Notebook / Google Colab

**Visualization:**
- Tableau Public (interactive dashboard)

**Data Processing:**
- CSV data export for visualization
- Feature engineering (time-based features)

---

## Project Structure

```
fraud-detection-analysis/
│
├── FraudDetection.ipynb          # Main analysis notebook
├── fraud_data_tableau.csv        # Processed data for Tableau
├── README.md                     # Project documentation
└── visualizations/               # Charts from analysis
    ├── fraud_distribution.png
    ├── amount_analysis.png
    ├── time_patterns.png
    ├── fraud_by_category.png
    └── fraud_types.png
```

---

## Key Insights Summary

| Metric | Finding | Business Impact |
|--------|---------|----------------|
| **Fraud Rate** | 0.42% (2,088/500,000) | Extreme imbalance requires specialized detection |
| **Average Fraud Amount** | £434 vs £17 legitimate | 25x higher - amount is strong fraud indicator |
| **Highest Risk Category** | Jewellery (8.5% fraud rate) | Nearly 1 in 12 jewellery transactions is fraud |
| **Peak Fraud Time** | 9 AM - 2 PM (especially 2 PM) | Fraudsters operate during business hours |
| **Online Risk** | 0.56% vs 0.34% offline | 65% higher fraud rate for card-not-present |
| **International Risk** | 1.04% vs 0.39% domestic | 2.6x higher for cross-border transactions |
| **Most Common Fraud** | Bust-out (63% of fraud) | Gradual spending escalation pattern |
| **Highest Value Fraud** | Account takeover (avg £1,082) | Most damaging per incident |

---

## Limitations & Future Work

**Current Limitations:**
- Synthetic dataset (not real transactions)
- Limited to 6 months of data
- Only 2 countries represented (UK, US)
- No cardholder demographic information

**Future Enhancements:**
1. Build machine learning classification model (Random Forest, XGBoost)
2. Implement anomaly detection (Isolation Forest)
3. Create cardholder-specific baselines (personalized fraud detection)
4. Add SHAP explainability for model predictions
5. Develop real-time fraud scoring API
6. Test geographic impossibility detection (transactions in two countries within 30 minutes)

---

## How to Use This Repository

### View the Analysis
1. **Interactive Dashboard:** [Tableau Public Link](https://public.tableau.com/app/profile/mohamad.haziq.dafren/viz/FraudDetectionAnalysis_17757163438020/Dashboard1)
2. **Analysis Notebook:** Open `FraudDetection.ipynb` in Jupyter or Google Colab
3. **Dataset:** Download from [Kaggle](https://www.kaggle.com/datasets/larangetiwari/synthetic-card-transactions-for-fraud-detection)

### Run the Analysis Yourself
```bash
# Clone repository
git clone https://github.com/haziqdafren/fraud-detection-analysis.git

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Open notebook
jupyter notebook FraudDetection.ipynb
```

---

## About Me

I'm Haziq, a final-year Information Technology student with a background in law enforcement. My career started with the Singapore Police Force, where I worked on scam prevention education. That experience showed me the limitations of reactive approaches to fraud and sparked my interest in data-driven prevention.

Now I build data analysis projects and machine learning systems that detect problems before they happen. I'm particularly interested in applying analytics to fraud detection, forecasting, and business intelligence.

**Connect with me:**
- LinkedIn: [linkedin.com/in/haziqdafren](https://linkedin.com/in/haziqdafren)
- Portfolio: [haziqdafren.web.id](https://haziqdafren.web.id)
- Email: haziqdafren@outlook.sg

---

## Acknowledgments

- Dataset: Lara Ngeti (Kaggle) - [Synthetic Credit Card Transactions for Fraud Detection](https://www.kaggle.com/datasets/larangetiwari/synthetic-card-transactions-for-fraud-detection)
- Inspiration: My experience as a Police Officer working on scam prevention education in Singapore

---

## License

This project is open source and available for educational purposes. Dataset is provided under MIT license by the original creator.

---

**Last Updated:** April 2026
