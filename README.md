# Last-Mile-Delivery-Analytics

# 🚀 Quick-Commerce Delivery Optimization & Risk Analysis

### 📊 Project Overview
This project focuses on the **Last-Mile Logistics** sector (specifically 15-minute grocery delivery). The objective was to architect a data solution that transforms raw, semi-structured operational logs into actionable business intelligence to reduce **Delivery Latency** and identify **Rider Performance Risks**.

**Business Impact:**
* **Latency Reduction:** identified bottleneck zones affecting delivery SLAs.
* **Risk Modeling:** Built a predictive model using **XGBoost** that correlates negative rider behavior (keywords) with customer churn probability.
* **Data Architecture:** Designed a scalable **Star Schema** to move from transactional (OLTP) JSON logs to analytical (OLAP) reporting.

---

### 🛠️ Technical Stack
* **Data Engineering (SQL):** Google BigQuery dialect, `UNNEST` for JSON parsing, Window Functions (`RANK`, `LEAD`) for sessionizing rider shifts.
* **Data Science (Python):** Pandas for manipulation, Scikit-Learn & XGBoost for classification modeling.
* **Visualization:** Cohort Analysis (Retention Heatmaps) and Feature Importance plotting.

---

### 🏗️ Data Architecture (Star Schema)
To enable real-time reporting on millions of orders, I denormalized the raw data into an optimized Star Schema:

* **Fact Table:** `fct_orders` (Granular transaction data, timestamps, total value).
* **Dimension Tables:** `dim_riders`, `dim_zones`, `dim_products`.
* **Bridge Table:** `brg_order_items` (Handling Many-to-Many relationships between Orders and SKUs to track historical pricing).

> *[Insert Image of your Schema Diagram Here - e.g., 'schema_design.png']*

---

### 🔍 Key Analysis & Insights

#### 1. Predictive Risk Modeling (XGBoost)
I utilized Gradient Boosting to determine which operational factors lead to low customer ratings (1-star).
* **Finding:** The presence of specific negative keywords in rider feedback (e.g., "rude", "late") was the #1 predictor of churn, outweighing delivery time by a factor of 1.5x.
* **Actionable Insight:** Recommended an automated flag system to retrain riders immediately upon detection of these keywords.

> *[Insert Image of Feature Importance Graph Here - e.g., 'feature_importance.png']*

#### 2. Order Latency & Efficiency
* Calculated "True Latency" by isolating the `pickup_to_dropoff` duration, removing system-acceptance noise.
* Identified that **Zone B** had a 20% higher average latency during peak hours (7 PM - 9 PM) despite similar order volume to Zone A, indicating a routing inefficiency.

---

### 📂 Repository Structure

```text
├── 01_Data_Engineering_SQL
│   ├── 01_raw_data_cleaning.sql    # Unnesting JSON & Type Casting
│   ├── 02_schema_transformation.sql # Creating Fact/Dim tables
│   └── 03_latency_analysis.sql     # Window functions for time-diff calcs
│
├── 02_Predictive_Modeling_Python
│   ├── churn_prediction_model.ipynb # Full XGBoost pipeline
│   ├── requirements.txt
│   └── analysis_output.csv
│
└── 03_Business_Intelligence_Viz
    ├── cohort_retention_heatmap.png
    └── executive_summary.pdf
