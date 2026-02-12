# Urban Event Catering Food Waste Reduction

This project focuses on **reducing food waste in urban event catering** by predicting optimal food quantities, analyzing behavioral patterns, and simulating real-time monitoring strategies using machine learning.

---

## Project Overview

1. **Data Preprocessing**
   - Filters data for **urban locations**.
   - Calculates **Optimal Quantity** = Quantity Prepared − Wasted Amount.
   - Encodes categorical features and scales numerical variables.

2. **Demand Forecasting**
   - Uses **XGBoost** to predict optimal food quantity.
   - Performance metrics: MAE, RMSE, R².
   - **SHAP** explains feature importance (e.g., Number of Guests, Event Type).

3. **Behavioral Insights**
   - Applies **K-Means clustering** to identify patterns in food wastage by event type and preparation method.
   - Visualizes clusters to guide operational interventions.

4. **Monitoring Simulation**
   - Examines the impact of **storage conditions** on food waste.
   - Generates actionable insights for perishable items (e.g., refrigeration priority).

5. **Actionable Recommendations**
   - Predicted optimal quantities can reduce average waste per event.
   - Target high-impact features and high-waste clusters for interventions.
   - Supports decision-making for portion control and storage management.

---

## Files in This Repository

- `food_waste_analysis.py` — main script for preprocessing, modeling, clustering, and visualization  
- `.gitignore` — excludes datasets and intermediate model files  
- Output plots saved during execution (optional)  

**Note:** The CSV dataset (`food_wastage_data.csv`) is not included due to size and privacy.  

---

## Requirements

- Python 3.x
- Libraries:

```bash
pandas
numpy
scikit-learn
xgboost
shap
matplotlib
seaborn
