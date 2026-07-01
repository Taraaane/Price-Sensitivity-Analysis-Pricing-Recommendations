# Price Sensitivity Analysis & Pricing Recommendations — Hass Avocado Market

## Overview

This repository contains a data analysis project focused on optimizing pricing strategies for the Hass Avocado market across six U.S. regions. Using **Log-Log Regression** in Python, the project calculates Price Elasticity of Demand to identify optimal price points that balance market demand with profit targets.

## 📊 Key Insight

> Regions with high price sensitivity (e.g., Seattle, elasticity = -0.98) require lower recommended prices to maintain sales volume — confirming the inverse relationship between elasticity and optimal pricing strategy.

## 🚀 Features

- **Price Elasticity Model:** Log-Log Regression per region, estimating how a 1% price change affects sales volume (real weekly retail scan data, 2015–2018).
- **Transparent Margin Assumption:** Since the public dataset contains no cost data, profit calculations use an explicitly adjustable margin parameter (20–40%) — a deliberate methodological choice, not a hidden assumption.
- **Interactive Power BI Dashboard:** Real-time visualization of price sensitivity by region, optimized price recommendations, and a Base Cost slider.
- **Python Pricing Simulator:** Plotly-based HTML tool for scenario analysis.

## 🛠 Technical Stack

- **Analysis & Modeling:** Python (Pandas, NumPy, statsmodels — Log-Log Regression)
- **Data Preparation:** Python (Pandas) — filtering, cleaning, and structuring raw retail scan data
- **Business Intelligence:** Power BI (DAX, Star Schema Modeling, Interactive Dashboards)
- **Interactive Tool:** Plotly (standalone HTML pricing simulator)

## 💼 Business Relevance

This project demonstrates an end-to-end analytics workflow:

1. **Data Engineering:** Cleaning and structuring raw retail scan data with Python pipelines.
2. **Statistical Modeling:** Log-Log Regression to quantify price–demand relationships.
3. **Business Intelligence:** Translating model output into actionable pricing recommendations via Power BI.
4. **Transparent Methodology:** Explicitly handling missing cost data rather than fabricating assumptions.

