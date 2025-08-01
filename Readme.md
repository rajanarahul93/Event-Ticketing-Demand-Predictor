# Event Ticketing Demand Predictor

Predicting event ticket sales using machine learning is crucial for organizers, platforms, and marketers to optimize pricing, marketing, and resource planning. This project demonstrates an end-to-end workflow for **ticket demand forecasting** using simulated event data, with feature engineering, regression modeling, and business insight visualizations.

---

##  Project Overview

- **Goal:** Predict the number of tickets sold for events based on event features.
- **Approach:** Simulate realistic event data, engineer time- and type-based features, train and evaluate regression models, and visualize results.
- **Models Used:** Linear Regression, Gradient Boosting Regressor (similar to XGBoost).

---

##  How It Works

1. **Data Simulation:** Synthetic event data for 365 days, with random event type, ticket price, and tickets sold.
2. **Feature Engineering:** Create new features—day of week, month, days_until_event. One-hot encode event type.
3. **Model Training:**  
   - Train and evaluate both a Linear Regression and a Gradient Boosting Regressor.
   - Models predict `tickets_sold` using all engineered features.
4. **Visualization:**  
   - Model prediction accuracy (actual vs predicted tickets sold)
   - Feature importance (which attributes influence sales most)

---

##  Results & Visualizations

### Actual vs Predicted Ticket Sales

![Actual vs Predicted Ticket Sales](images/actual_vs_pred_tickets.png)

This scatter plot compares the true number of tickets sold (x-axis) to model predictions (y-axis) for both models. Points close to the diagonal indicate accurate predictions.

---

### Feature Importance

![Feature Importance](images/feature_importance.png)

The barplot shows which features the Gradient Boosting model considers most influential. For this dataset, **days until event** and **ticket price** are the strongest drivers of ticket demand.

---

##  Key Learnings & Business Impact

- **Feature engineering** with time/date and categorical fields helps boost prediction accuracy.
- Even simple models can offer valuable business intelligence on demand drivers.
- This workflow can be adapted for real event data from providers or platforms for actionable forecasting.
