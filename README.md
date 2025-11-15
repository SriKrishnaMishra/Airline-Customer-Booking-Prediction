# Airline-Customer-Booking-Prediction
# ✈️ Airline Customer Booking Prediction  
Predict whether a customer will complete an airline booking using Machine Learning.

---

## 📌 Project Overview
The goal of this project is to build a predictive model that determines whether a customer will make a booking based on their search and interaction data.

This model helps airlines improve:
- Revenue forecasting  
- Marketing strategies  
- Targeted promotions  
- User experience personalization  

The project follows a complete end-to-end ML pipeline from **EDA → modeling → evaluation → business insights**.

---

## 📂 Dataset Summary
The dataset contains customer aviation search behaviour along with booking status (target variable).

### **Key Columns**
- *search_date*  
- *route*  
- *price*  
- *flight_class*  
- *num_passengers*  
- *booking_window*  
- *channel*  
- **booking_status (target)** → 1 = booked, 0 = not booked  

Total Rows: **(add your number)**  
Total Columns: **(add your number)**  

---

## 🔍 Exploratory Data Analysis (EDA)

### ✔ Key Findings:
- Customers with **lower price tickets** were more likely to book  
- **Urgent booking windows** (0–3 days) have higher conversion  
- **Certain routes** show significantly higher booking rates  
- Mobile app users show slightly higher booking completion  

### ✔ Data Issues Identified:
- Missing values in price, route  
- Mixed data types  
- Slight imbalance in the target variable  

---

## 🧼 Data Cleaning
Steps performed:

- Filled missing numeric values using **median**
- Filled missing categorical values using **mode**
- Converted dates into proper `datetime` format
- Removed invalid or negative values  
- Checked for outliers

---

## ✨ Feature Engineering
New features created to improve model performance:

| Feature | Description |
|--------|-------------|
| `price_per_passenger` | price ÷ number of passengers |
| `booking_urgency` | urgent / medium / early |
| `booking_month` | extracted from date |
| `day_of_week` | extracted from date |

These features improved the model by capturing customer behaviour more effectively.

---

## 🧠 Model Training
Algorithms evaluated:
- Logistic Regression  
- Random Forest Classifier ✔ (chosen)  
- XGBoost (optional testing)

### Why RandomForest?
- High accuracy  
- Handles categorical + numerical data well  
- Provides **feature importance**  
- Robust to noise and outliers  

---

## 📊 Model Evaluation

After training the RandomForest model, the following metrics were obtained:

| Metric | Score |
|--------|-------|
| **Accuracy** | `0.8516%` |
| **Precision** | `0.515625%` |
| **Recall** | `0.1323529411764706%` |
| **F1 Score** | `0.21063829787234042%` |
| **ROC-AUC** | `0.7909183819127582%` |
| **Cross-Validation (k=5)** | `XX%` |

> ✍️ *Replace XX% with your real values.*

---

## 🧾 Confusion Matrix
- **True Positives**: Correctly predicted bookings  
- **True Negatives**: Correctly predicted non-bookings  
- **False Positives**: Overpredicted bookings  
- **False Negatives**: Missed actual bookings  

(Figure included in notebook)

---

## 📈 Feature Importance

Top 5 most influential features:

1. **Price**
2. **Booking Window**
3. **Route**
4. **Channel**
5. **Flight Class**

These provide actionable business insights.

---

## 🔍 SHAP Explainability (Advanced)
SHAP plots were generated to interpret model predictions at a granular level.

Key findings:

- Higher prices decrease booking probability  
- Shorter booking windows increase probability  
- Certain routes highly influence booking behaviour  

This section adds transparency and trust to the model.

---

## 📑 Business Insights

### ✔ Operational Benefits
- Identify customers most likely to book → increase marketing ROI  
- Optimize dynamic pricing strategies  
- Improve customer segmentation  
- Predict revenue more accurately  

### ✔ Recommended Actions
- Offer personalised discounts for low-probability customers  
- Highlight “limited seats left” for urgent window users  
- Promote top performing routes with special deals  
- Use model output for retargeting ads  

---

## 🛠️ How to Run the Project

### Install Dependencies
```bash
pip install -r requirements.txt
