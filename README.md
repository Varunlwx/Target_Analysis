# 🎯 Target Retail Customer Retention & Churn Analytics

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://docs.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power_Query-ETL_%26_Data_Prep-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://powerbi.microsoft.com/)
[![Analytics](https://img.shields.io/badge/Domain-Customer_Retention_%26_CLV-8E44AD?style=for-the-badge)](#)

An end-to-end **Business Intelligence & Customer Analytics** solution developed in **Power BI** for **Target Corporation**. This project analyzes retail customer churn, repeat purchasing behavior, promotion performance, channel profitability, and Customer Lifetime Value (CLV) to deliver actionable retention strategies for leadership.

---

## 📌 Executive Summary

Customer churn poses a significant revenue risk in the retail industry. This interactive dashboard equips executive decision-makers with data-driven insights into customer churn patterns across store types, regions, demographic segments, and loyalty tiers.

### 📊 Key Performance Indicators (KPIs)
* **Total Customers Analyzed:** `200`
* **Overall Customer Churn Rate:** `26.0%` (52 churned customers)
* **Overall Retention Rate:** `74.0%` (148 retained customers)
* **Repeat Customers:** `191` (95.5% repeat purchase engagement)
* **Average Customer Lifetime Value (CLV):** `$494.8` per customer/year
* **Promotion Redemption Rate:** `53.0%`

---

## 🖼️ Dashboard Showcase & View Breakdowns

The Power BI report contains **4 distinct analytical pages**, designed for strategic, operational, and tactical decision-making:

### 1. Executive Summary & Retention Dashboard
Provides a macro-level overview of overall retention KPIs, funnel breakdown, and multidimensional churn distributions.

![Summary Dashboard](assets/01_summary_dashboard.png)

* **Key Highlights:**
  * **Funnel Conversion:** `200 Total Customers` → `191 Repeat Customers` → `52 Churned Customers`.
  * **Geographic Churn:** **East** (`36.7%`) and **Central** (`31.8%`) experience the highest churn, whereas **West** (`9.1%`) leads retention.
  * **Income Segmentation:** High-income customers exhibit the highest churn rate (`35.0%`), compared to Medium (`24.0%`) and Low (`23.2%`).
  * **Channel Breakdown:** Superstores face higher churn (`29.0%`) compared to Online channels (`25.9%`).

---

### 2. Loyalty & Promotion Impact Analytics
Evaluates loyalty tier engagement, promotion usage effectiveness, and reward point redemption behaviors.

![Loyalty & Promotion](assets/02_loyalty_and_promotion.png)

* **Key Highlights:**
  * **Promotion Paradox:** Average purchase amount **without promotion (`$411.49`)** is higher than **with promotion (`$397.70`)**, indicating that generic discounts reduce basket size.
  * **Loyalty Tier Risk:** The **Elite Tier** shows the highest churn (`32.3%`) despite being high-value, whereas **Plus Tier** has strong retention.
  * **Redemption Gap:** Basic tier members accumulate high points (`181K`), but redeem only `94K`, presenting an opportunity for targeted re-engagement.

---

### 3. Store & Channel Performance Insights
Correlates store types, opening years, and omnichannel sales modes with overall customer retention.

![Channel Insights](assets/03_channel_insights.png)

* **Key Highlights:**
  * **Store Type Dynamics:** Superstores generate the highest average spend (`$423`), but suffer highest churn (`29%`).
  * **Online Efficiency:** Online stores maintain lower churn (`25.9%`) with consistent repeat purchase volume.
  * **Store Vintage Effect:** Newer stores show higher retention trends compared to older retail outlets.

---

### 4. Customer Lifetime Value (CLV) & Behavioral Segmentation
Segments customers into behavioral tiers and evaluates lifetime revenue potential.

![Customer Segmentation](assets/04_customer_segmentation.png)

* **Key Highlights:**
  * **CLV Distribution:** High CLV segment averages `$860.8` vs Low CLV segment at `$307.6`.
  * **Purchase Frequency:** Mid-Tier repeat buyers (4–8 purchases) represent `140 customers`, forming the primary target for tier upgrades.
  * **High-Value Churn Risk:** High-tier loyalty customers carry disproportionate churn risk, requiring VIP retention campaigns.

---

## 🛠️ Data Engineering & Quality Fixes (Power Query ETL)

During raw dataset ingestion, critical data anomalies were identified and remediated in **Power Query Editor**:

### 1. Inconsistent Churn Flag Logic
* **Issue:** Several customer records showed `Churn Flag = 0` (Active) while possessing explicit churn reasons (`Competitor`, `Inactivity`), or `Churn Flag = 1` marked as `Active`.
* **Resolution:** Implemented a standardized conditional column in Power Query:
  ```m
  if [Churn_Reason] = "Active" then 0 else 1
  ```

### 2. Logical Validation in Loyalty Program
* **Issue:** Multiple rows showed `Points Redeemed > Points Earned`, violating business validation logic.
* **Resolution:** Re-computed valid point caps via custom Power Query steps, converted data types from `Text` to `Whole Number`, and cleansed redundant columns.

---

## 📐 Data Modeling & Architecture

A clean relational model was established between Fact and Dimension entities with enforced referential integrity and bidirectional cross-filtering where necessary.

```
                   +---------------------------+
                   |    Customer Demographics  |
                   +---------------------------+
                     /           |           \
           (1:1)    /            | (1:M)      \ (1:1)
                   /             |             \
  +--------------------+   +--------------+   +-----------------+
  | Churn Labelled     |   | Customer     |   | Loyalty Program |
  | Customers          |   | Transactions |   |                 |
  +--------------------+   +--------------+   +-----------------+
                                 | (M:1)
                           +--------------+
                           | Store        |
                           | Locations    |
                           +--------------+
```

---

## 🧮 DAX Measures Dictionary

All measures were organized inside a dedicated `All Measure` table for clean repository governance:

| Measure Name | DAX Formula | Business Context |
| :--- | :--- | :--- |
| **Total Customers** | `DISTINCTCOUNT(Customer_Demographics[Customer_ID])` | Count of unique active database customers |
| **Total Churned Customers** | `CALCULATE(COUNT(Churn_Labelled_Customers[Churn_Flag]), Churn_Labelled_Customers[Churn_Flag] = 1)` | Count of lost customers |
| **Customer Churn Rate (%)** | `([Total Churned Customers] / [Total Customers]) * 100` | Percentage of lost customers |
| **Total Retention Customers** | `CALCULATE(COUNT(Churn_Labelled_Customers[Churn_Flag]), Churn_Labelled_Customers[Churn_Flag] = 0)` | Count of retained active customers |
| **Customer Retention Rate (%)** | `DIVIDE([Total Retention Customers], [Total Customers])` | Proportion of retained active users |
| **Total Repeat Customers** | `CALCULATE(DISTINCTCOUNT(Customer_Transactions[Customer_ID]), FILTER(VALUES(Customer_Transactions[Customer_ID]), CALCULATE(COUNT(Customer_Transactions[Transaction_ID])) > 1))` | Customers with >1 purchases |
| **Customer Lifetime Value (CLV)**| `Customer_Demographics[Total_Amount_Spent] / Customer_Demographics[Membership_Duration_Years]` | Annualized spending per customer |
| **% Transactions w/ Promo** | `DIVIDE([Total_transaction_With_Promotion_Applied], COUNT(Customer_Transactions[Transaction_ID]), 0)` | Promo dependency ratio |

---

## 💡 Strategic Business Recommendations for Target Leadership

1. **Protect High-Value & Elite Loyalty Customers:**
   * High-income and Elite-tier customers generate high revenue (`$860.8` Avg CLV) but experience high churn (`32.3%`). Establish a VIP retention concierge, exclusive early-access deals, and premium customer support.
2. **Optimize Promotional Campaigns:**
   * Non-discounted transactions average higher basket values (`$411.49`) than discounted ones (`$397.70`). Shift from broad blanket discounts to personalized, spend-threshold-based rewards.
3. **Mid-Tier Customer Migration (4–8 Purchases):**
   * Convert the large Mid-Tier customer base (`140 customers`) into High-Tier buyers using targeted milestone incentives (e.g., "5th order bonus points").
4. **Regional Retention Strategy:**
   * Replicate West region best practices (`9.1%` churn) in high-churn territories (East: `36.7%`, Central: `31.8%`).
5. **Boost Reward Point Redemption:**
   * Basic & Elite tier members accumulate unredeemed points. Implement automated balance reminder notifications and limited-time redemption events.

---

## 📂 Repository Structure

```
Target_Analysis/
│-- assets/
│   ├── 01_summary_dashboard.png       # Executive Summary Dashboard view
│   ├── 02_loyalty_and_promotion.png    # Loyalty & Promotion Analytics view
│   ├── 03_channel_insights.png         # Channel & Store Performance view
│   └── 04_customer_segmentation.png    # CLV & Customer Segmentation view
│-- Target_Internshala.pbix             # Complete Interactive Power BI File
│-- Target_Analytics_Approch.pdf        # Detailed Project Approach & Strategy Document
│-- .gitignore                          # Git Exclusion Rules
└── README.md                           # Repository Documentation
```

---

## 🚀 How to Open & Inspect the Project

1. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)**.
2. Clone this repository:
   ```bash
   git clone https://github.com/Varunlwx/Target_Analysis.git
   ```
3. Open `Target_Internshala.pbix` in Power BI Desktop to interact with dashboard slicers, cross-filtering, and DAX measures.

---

## 👨‍💻 Author

**Varun Kumar R**  
*Data Analyst / Data Scientist*  
* 🐙 **GitHub:** [@Varunlwx](https://github.com/Varunlwx)
* 💼 **LinkedIn:** [Varun Kumar R](https://linkedin.com)
