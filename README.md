# Perplexity AI – End-to-End Power BI Analytics Project


## Project Overview

This project is a **100% Data Analyst–focused BI implementation** designed to analyze **account behavior, transaction patterns, and customer insights** using a modern analytics stack. The solution simulates how a business team leverages **AI‑assisted exploratory analysis (Perplexity AI)** combined with **Azure SQL Database and Power BI** to answer real‑world business questions.

Perplexity AI was used during the **analysis and KPI ideation phase** to:

* Identify relevant financial and customer performance metrics
* Validate analytical questions commonly asked by business stakeholders
* Improve insight framing and storytelling

> ⚠️ Note: Perplexity AI is **not a data source**. It acts as an **analytical accelerator** for KPI selection, hypothesis generation, and insight interpretation.

---

## Business Problem Statement

Organizations managing customer accounts and transactions often struggle with:

* Lack of clarity on **account health and inactivity trends**
* Poor visibility into **transaction behavior over time**
* Difficulty linking **customer demographics** with financial performance
* Overloaded dashboards with metrics that lack business relevance

The business needed a **clean, insight‑driven BI solution** that:

* Tracks account balances and transaction flows
* Highlights customer segments contributing to positive and negative balances
* Identifies seasonality and risk patterns
* Provides leadership‑ready insights instead of raw metrics

---

## Why This Architecture Was Chosen

**Azure SQL Database → Power BI Dataset → Power BI Dashboards**

| Layer              | Reason                                                                  |
| ------------------ | ----------------------------------------------------------------------- |
| Azure SQL Database | Acts as a structured, scalable single source of truth                   |
| Power BI           | Enables semantic modeling, DAX‑based KPIs, and interactive dashboards   |
| Perplexity AI      | Assists with KPI relevance, analytical questioning, and insight framing |

This mirrors how **modern data analysts** work in real projects—combining domain understanding, AI‑assisted analysis, and BI tools.

---

## Data Preparation & Modeling

* Data stored in **Azure SQL Database** with normalized tables for:

  * Customers
  * Accounts
  * Transactions
* Relationships defined using **star‑schema principles**
* Date intelligence handled through a **dedicated calendar table**
* Data cleaning and shaping performed in **Power Query**

---

## KPI Design Strategy (Business‑First Approach)

KPIs were finalized based on:

* Business relevance validated via Perplexity AI
* Financial analytics best practices
* Stakeholder‑oriented questioning ("What changed? Why does it matter?")

KPIs are grouped into three dashboards:

1. Account & Transaction Performance
2. Customer Insights
3. Trend & Risk Indicators

---

## Dashboard 1 – Account & Transaction Performance

### KPI: Inactive Accounts by Year and Month

**Business Justification:**
Inactive accounts indicate disengaged customers, dormant balances, or potential churn risk. Monitoring inactivity helps business teams take proactive retention or reactivation actions.

**DAX Used:**

```DAX
Inactive_Accounts = 
CALCULATE(
    DISTINCTCOUNT(BankingBI[Account_AccountID]),
    FILTER(
        VALUES(BankingBI[Account_AccountID]),
        CALCULATE(MAX(BankingBI[TransactionDate])) < TODAY() - 120
    )
)
```

**Insight Generated:**
A visible increase in inactive accounts over time highlights periods of reduced customer engagement and potential revenue leakage.

---

### KPI: Total Balance by Account Type

**Business Justification:**
Different account types contribute differently to overall liquidity and risk exposure. This KPI helps evaluate which account types are financially healthy.

**DAX Used:**

```DAX
Total_Balance = SUM(BankingBI[Balance])
```

**Insight Generated:**
Savings accounts show relatively stable balances, while current accounts exhibit higher volatility and negative exposure, indicating higher operational risk.

---

### KPI: Total Transaction Amount by Customer

**Business Justification:**
Identifies customers who drive the highest transaction volumes and highlights those contributing to significant outflows.

**DAX Used:**

```DAX
Total_Transaction_Amount = SUM(BankingBI[Amount])
```

**Insight Generated:**
A small set of customers disproportionately contribute to negative transaction values, signaling areas for closer monitoring.

---

### KPI: Monthly Transaction Amount Trend

**Business Justification:**
Understanding transaction volume trends over time helps identify seasonality, peaks, and drops that impact cash flow planning.

**DAX Used:**

```DAX
Monthly_Transaction_Amount = SUM(BankingBI[Amount])
```

**Insight Generated:**
Distinct monthly peaks and troughs indicate cyclical transaction behavior useful for forecasting and operational planning.

---

### KPI: Transaction Count by Type (Debit vs Credit)

**Business Justification:**
Helps understand the balance between money inflow and outflow, providing visibility into transaction behavior.

**DAX Used:**

```DAX
Count_of_Transaction = COUNT(BankingBI[TransactionID])
```

**Insight Generated:**
A balanced debit-credit distribution indicates stable transactional activity without abnormal cash drain.

---

### Dashboard 1 – Account & Transaction Performance Visual

<img width="1166" height="657" alt="image" src="https://github.com/user-attachments/assets/db6d03ae-969d-4477-a04e-bf47af3d1bd0" />

---

## Dashboard 2 – Customer Insights

### KPI: Customer Count by Gender

**Business Justification:**
Supports demographic segmentation and helps assess data completeness for customer profiling.

**DAX Used:**

```DAX
Count_by_Gender = DISTINCTCOUNT(BankingBI[CustomerID])
```

**Insight Generated:**
A significant number of blank gender values highlights data quality improvement opportunities.

---

### KPI: Customer Distribution by Age Group

**Business Justification:**
Age-based segmentation helps understand customer behavior patterns and product suitability.

**DAX Used (Calculated Column):**

```DAX
Customer_Age_Group = 
SWITCH(
    TRUE(),
    BankingBI[Customer_Age] <= 25, "<25",
    BankingBI[Customer_Age] <= 35, "26-35",
    BankingBI[Customer_Age] <= 50, "36-50",
    "51+"
)
```

**Insight Generated:**
The customer base is evenly distributed across age groups, reducing dependency on a single demographic segment.

---

### KPI: Account Count by Account Type

**Business Justification:**
Shows adoption trends of different banking products.

**DAX Used:**

```DAX
Account_Count_by_Type = DISTINCTCOUNT(BankingBI[Account_AccountID])
```

**Insight Generated:**
Balanced distribution between savings and current accounts indicates healthy product diversification.

---

### KPI: Total Balance by Customer Name

**Business Justification:**
Identifies high-risk and high-value customers based on balance contribution.

**DAX Used:**

```DAX
Total_Balance = SUM(BankingBI[Balance])
```

**Insight Generated:**
Customers with consistently negative balances can be flagged for risk mitigation or corrective actions.

---

## Dashboard 3 – Monthly Balance Trends

### KPI: Monthly Transaction Balance Trend

**Business Justification:**
Tracks financial health and balance movement over time.

**DAX Used:**

```DAX
Monthly_Transaction_Balance = SUM(BankingBI[Balance])
```

**Insight Generated:**
Recurring negative balance trends in specific months reveal predictable stress periods that require proactive planning.

---

## Dashboard 2 – Customer Insights visual

<img width="1162" height="652" alt="image" src="https://github.com/user-attachments/assets/fcae5df6-2644-4436-bacd-74f9e61a0bd3" />

---

## AI‑Assisted Analysis (Perplexity AI)

Perplexity AI was used to:

* Validate KPI relevance against real‑world financial analytics use cases
* Improve insight narratives
* Identify missing analytical angles

This enhances **analytical maturity** without replacing core BI skills.

---

## Key Takeaways

* Strong **business‑driven KPI selection**
* Clean, interview‑ready dashboard design
* Demonstrates real‑world **data analyst workflow**
* Effective use of AI for analytical thinking—not automation

---

## Disclaimer

This project is a **learning and portfolio‑focused simulation** designed to demonstrate end‑to‑end data analysis, KPI reasoning, and insight communication using modern BI tools.
