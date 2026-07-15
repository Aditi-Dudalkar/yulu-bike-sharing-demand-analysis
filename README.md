# Yulu Bike Sharing Demand Analysis

## Overview

This project analyzes the factors influencing the demand for Yulu's shared electric cycles using Exploratory Data Analysis (EDA) and Statistical Hypothesis Testing. The objective is to identify the key variables affecting bike rental demand and provide actionable business recommendations based on data-driven insights.

---

## Problem Statement

Yulu, India's leading micro-mobility service provider, has experienced a decline in revenue and aims to understand the factors affecting the demand for its shared electric cycles.

This analysis focuses on answering the following business questions:

- Does working day status affect bike rental demand?
- Does bike rental demand vary across different seasons?
- Does bike rental demand vary across different weather conditions?
- Is weather associated with season?

---

## Dataset

- **Rows:** 10,886
- **Columns:** 12

### Features

- Datetime
- Season
- Holiday
- Working Day
- Weather
- Temperature
- Apparent Temperature
- Humidity
- Windspeed
- Casual Users
- Registered Users
- Total Bike Rentals (Target Variable)

---

## Project Workflow

1. Data Cleaning & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Univariate Analysis
4. Bivariate Analysis
5. Correlation Analysis
6. Statistical Hypothesis Testing
   - Independent Two-Sample t-test
   - One-Way ANOVA
   - Chi-Square Test of Independence
7. Business Insights
8. Business Recommendations

---

## Key Findings

- Working day status does not significantly affect bike rental demand.
- Bike rental demand varies significantly across different seasons.
- Weather conditions have a significant impact on bike rental demand.
- Weather and season are statistically associated.
- Temperature is positively correlated with bike rentals, while humidity shows a moderate negative correlation.

---

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

---

## Repository Structure

```
├── Yulu_Case_Study_Aditi_Dudalkar.ipynb
├── Yulu_Case_Study_Aditi_Dudalkar.pdf
└── README.md
```

---

## Results

The analysis concludes that **seasonality and weather conditions are the primary drivers of bike rental demand**, whereas working day status does not significantly influence rentals. These insights can help optimize fleet allocation, operational planning, and seasonal business strategies.

---

## Author

**Aditi Dudalkar**
