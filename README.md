# E-Commerce Sales Analytics Dashboard

![Project Status](https://img.shields.io/badge/Status-Complete-success)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)

A comprehensive Data Engineering, Analysis and Business Intelligence project analyzing e-commerce sales data from 2020-2025, including data cleaning, statistical analysis, and interactive Power BI dashboards.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Data Description](#data-description)
- [Key Insights](#key-insights)
- [Installation & Usage](#installation--usage)
- [Methodology](#methodology)
- [Results & Visualizations](#results--visualizations)
- [Business Recommendations](#business-recommendations)
- [Future Enhancements](#future-enhancements)
- [Contact](#contact)

---

## Project Overview

This project demonstrates end-to-end Data Engineering, Data Analysis and Business Intelligence capabilities by analyzing **48,289 online sales transactions** across 12 countries and 5 product categories. The analysis identifies key factors influencing sales performance and provides actionable insights for business optimization.

### Objectives

- **Data Quality Improvement:** Clean and standardize raw sales data
- **Exploratory Analysis:** Uncover patterns and relationships in sales data
- **Statistical Validation:** Apply rigorous statistical tests to validate findings
- **Interactive Visualization:** Create Power BI dashboards for stakeholder communication
- **Business Insights:** Deliver actionable recommendations backed by data

---

## Key Features

### Data Cleaning & Preparation
- Resolved **7,463 missing values** using domain-specific imputation
- Fixed **898 inconsistent return status** records
- Removed **1,493 invalid entries** (negative prices)
- Standardized categorical variables and data types

### Statistical Analysis
- **ANOVA tests** for categorical variables
- **T-tests** for binary comparisons
- **Chi-squared tests** for independence
- **Tukey HSD post-hoc tests** for group differences
- **Correlation analysis** for numerical relationships

### Interactive Dashboards
- Power BI dashboard with drill-down capabilities
- KPI tracking and trend analysis
- Geographic and categorical segmentation
- Return rate analysis by warehouse

---

## Technologies Used

| Technology | Purpose |
|-----------|---------|
| **Python 3.8+** | Data analysis and statistical testing |
| **Pandas** | Data manipulation and cleaning |
| **NumPy** | Numerical computations |
| **Matplotlib & Seaborn** | Data visualization |
| **SciPy & Statsmodels** | Statistical analysis |
| **Power BI** | Interactive dashboards |
| **Jupyter Notebook** | Reproducible analysis documentation |

---

## Project Structure

```
BI_project/
│
├── Dataset/
│   ├── online_sales_dataset.csv          # Original raw data
│   ├── cleaned_online_sales_dataset.csv  # Cleaned data
│   └── updated_online_sales_dataset.csv  # Enriched with features
│
├── Data cleaning and EDA/
│   └── data_cleaning_and_eda.ipynb       # Complete analysis notebook
│
├── Power BI/
│   └── BI_project.pbix                    # Power BI dashboard file
│
├── Report/
│   └── BI-Project_report.pdf              # Detailed project report
│
├── Background data/
│   └── Background.Data.Knowledge.Project(1).xlsx  # Background information
│
└── README.md                               # Project documentation
```

---

## Data Description

### Dataset Overview

- **Records:** 48,289 valid transactions (after cleaning)
- **Time Period:** January 2020 - September 2025
- **Geographic Coverage:** 12 countries across Europe, North America, and Australia
- **Product Categories:** 5 categories (Apparel, Electronics, Accessories, Stationery, Furniture)

### Data Dictionary

| Column | Type | Description |
|--------|------|-------------|
| `InvoiceNo` | Integer | Unique transaction identifier |
| `StockCode` | String | Product SKU identifier |
| `Description` | String | Product name/description |
| `Quantity` | Integer | Number of units (negative = returns) |
| `InvoiceDate` | Datetime | Transaction timestamp |
| `UnitPrice` | Float | Price per unit in USD |
| `CustomerID` | String | Customer identifier or 'Guest' |
| `Country` | String | Customer country |
| `Discount` | Float | Discount rate (0-1) |
| `PaymentMethod` | String | Payment type (PayPal, Credit Card, Bank Transfer) |
| `ShippingCost` | Float | Shipping fee in USD |
| `Category` | String | Product category |
| `SalesChannel` | String | Online or In-store |
| `ReturnStatus` | String | Returned or Not Returned |
| `ShipmentProvider` | String | Shipping company (UPS, DHL, FedEx, Royal Mail) |
| `WarehouseLocation` | String | Fulfillment warehouse (London, Paris, Rome, Berlin, Amsterdam) |
| `OrderPriority` | String | Low, Medium, or High |
| `Sales` | Float | Total revenue (Quantity × UnitPrice × (1 - Discount)) |

---

## Key Insights

### Statistical Findings

#### Significant Factors Affecting Sales

1. **Country** (p = 0.021)
   - Geographic location significantly impacts purchasing behavior
   - Netherlands vs United States shows the largest sales difference ($72.95)

2. **Warehouse Location** (p < 0.001)
   - Amsterdam warehouse outperforms others by $25-60 per transaction
   - Strong correlation with operational efficiency

3. **Return Status** (p < 0.001)
   - Returns significantly reduce net sales
   - Warehouse-specific return patterns identified

#### Non-Significant Factors

- Product Category (p = 0.97)
- Order Priority (p = 0.47)
- Payment Method (p = 0.64)
- Shipment Provider (p = 0.81)
- Sales Channel (p = 0.36)

### Correlation Analysis

- **Sales ↔ Quantity:** Strong positive correlation (0.85)
- **Sales ↔ Unit Price:** Strong positive correlation (0.78)
- **Sales ↔ Discount:** Negative correlation (-0.20)

### Customer Insights

- **10% Guest Purchases:** Significant opportunity for customer acquisition
- **Return Rate:** ~12% overall, varies by warehouse (10-15%)
- **Average Transaction Value:** $796.50

---

## Installation & Usage

### Prerequisites

```bash
Python 3.8 or higher
Power BI Desktop (for viewing .pbix files)
```

### Setup

1. **Clone or download this repository**

2. **Install Python dependencies**

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
```

3. **Launch Jupyter Notebook**

```bash
cd "Data cleaning and EDA"
jupyter notebook data_cleaning_and_eda.ipynb
```

4. **Open Power BI Dashboard**

Open `Power BI/BI_project.pbix` in Power BI Desktop to explore interactive visualizations.

---

## Methodology

### 1. Data Collection & Understanding
- Initial data exploration and quality assessment
- Identified missing values, anomalies, and inconsistencies

### 2. Data Cleaning
- **Type Conversion:** InvoiceDate to datetime format
- **Missing Value Treatment:**
  - CustomerID: Labeled as 'Guest' (business context)
  - ShippingCost: Grouped median imputation by Category × Priority × Country
  - WarehouseLocation: Country-specific mode imputation
- **Data Validation:** Fixed 898 incorrect return statuses
- **Outlier Removal:** Removed 1,493 records with negative unit prices

### 3. Feature Engineering
- Created `Sales` metric: Quantity × UnitPrice × (1 - Discount)
- Derived temporal features from InvoiceDate

### 4. Exploratory Data Analysis
- Univariate analysis (distributions)
- Bivariate analysis (relationships)
- Multivariate analysis (correlations)

### 5. Statistical Testing
- **ANOVA:** Test categorical variable effects on sales
- **T-Tests:** Compare binary groups
- **Tukey HSD:** Identify specific group differences
- **Chi-Squared:** Test categorical associations

### 6. Visualization & Reporting
- Created interactive Power BI dashboards
- Documented findings in comprehensive report
- Presented actionable business recommendations

---

## Results & Visualizations

### Power BI Dashboard Highlights

The interactive dashboard includes:

- **Sales Overview:** Total revenue, transaction count, average order value
- **Geographic Analysis:** Sales performance by country with map visualization
- **Product Performance:** Category-wise revenue breakdown
- **Warehouse Efficiency:** Comparative analysis of fulfillment centers
- **Return Analysis:** Return rates and impact on profitability
- **Temporal Trends:** Sales patterns over time (monthly, quarterly, yearly)
- **Customer Segmentation:** Guest vs registered customer behavior

### Sample Visualizations

The notebook includes:
- Sales distribution histogram with box plots
- Correlation heatmap for numerical variables
- Country-wise sales comparison (average & total)
- Discount vs Sales scatter plot with trend line
- Category transaction volume bar charts

---

## Business Recommendations

### 1. Geographic Strategy
**Finding:** Country significantly affects sales performance

**Recommendations:**
- Increase marketing investment in high-performing countries
- Investigate barriers in underperforming markets
- Localize product offerings based on regional preferences

### 2. Warehouse Optimization
**Finding:** Amsterdam warehouse significantly outperforms others

**Recommendations:**
- Conduct operational audit of Amsterdam warehouse
- Replicate best practices across other locations
- Consider expanding capacity in high-efficiency warehouses

### 3. Return Management
**Finding:** Warehouse location strongly associated with return rates

**Recommendations:**
- Implement quality control improvements at high-return warehouses
- Analyze root causes of location-specific return patterns
- Train staff on proper packaging and product handling

### 4. Discount Strategy Review
**Finding:** Negative correlation between discount and sales

**Recommendations:**
- Re-evaluate aggressive discounting strategy
- Implement value-based pricing instead of volume-based discounts
- Test targeted promotions for specific customer segments

### 5. Customer Acquisition
**Finding:** 10% of purchases are from guest users

**Recommendations:**
- Develop guest-to-customer conversion campaigns
- Offer first-time registration incentives
- Implement abandoned cart recovery for guest checkouts

---

## Future Enhancements

### Planned Improvements

- **Predictive Modeling:** Build ML models to forecast sales and identify churn risk
- **Time Series Analysis:** Deep dive into seasonal patterns and trends
- **Customer Segmentation:** RFM analysis and clustering
- **Real-Time Dashboard:** Connect Power BI to live data sources
- **A/B Testing Framework:** Test business interventions systematically
- **Product Recommendation Engine:** Collaborative filtering based on purchase patterns

### Advanced Analytics

- **Market Basket Analysis:** Identify product affinity
- **Cohort Analysis:** Track customer behavior over time
- **Sentiment Analysis:** If customer reviews become available
- **Price Optimization:** Dynamic pricing recommendations

---


### Measurable Impact

- Identified **$72.95 average sales difference** between countries
- Discovered **Amsterdam warehouse 25-60% efficiency advantage**
- Quantified **12% return rate** costing thousands in revenue
- Provided **4 actionable recommendations** backed by statistical evidence

---

## Acknowledgments

- Dataset: Kaggle Online retail sales data (2020-2025)
- Tools: Python, Jupyter, Power BI
- Inspiration: Real-world business intelligence challenges
