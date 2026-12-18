# 📈 Time Series Project: Sales Forecasting using XGBoost

## Overview
This project focuses on **Sales Forecasting** using historical sales data. The goal is to build a robust regression model capable of predicting future sales values. The project demonstrates time-series feature engineering and predictive modeling on structured sales data.

## Key Outcomes and Techniques
1.  **Time Series Feature Engineering (Crucial Step):** Created essential temporal features (Year, Month, Day of Week, etc.) and implemented powerful **Lag Features** (sales from previous periods) to capture trends and seasonality.
2.  **Advanced Regression:** Utilized the high-performance **XGBoost Regressor**, which is an industry-standard model for structured data forecasting.
3.  **Time-Aware Validation:** The data was split based on a time cutoff, training on past data and testing on recent data, simulating a real forecasting scenario.
4.  **Feature Importance Analysis:** Analyzed the feature importance to identify key drivers of sales, providing actionable business intelligence.

## Performance Results

| Metric | Result |
| :--- | :--- |
| **Model Type** | XGBoost Regressor |
| **Evaluation Metric** | Root Mean Squared Error (RMSE), computed in the notebook on the time-based holdout |
| **Key Insight** | Lag features were confirmed as the most critical predictors of future sales. |

## Files in Repository
* `Sales_Forecasting_XGBoost.ipynb`: The main code file containing the full workflow.
* `README.md`: This documentation file.
* `requirements.txt`: List of all required Python packages.

## How to Run
```bash
git clone https://github.com/mhmd-ebrahim-1/Time-Series-Forecasting-Projects.git
cd Time-Series-Forecasting-Projects
pip install -r requirements.txt
jupyter notebook Sales_Forecasting_XGBoost.ipynb
```

## License
MIT — see [LICENSE](LICENSE).
