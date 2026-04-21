# Explainable Behavioural Consistency–Driven Customer Lifetime Value Prediction



## Project Overview
This project focuses on predicting **Customer Lifetime Value (CLV)** using transactional retail data, enhanced with **behavioural consistency features** and **Explainable AI (XAI)** techniques.

Traditional CLV models rely mainly on **RFM (Recency, Frequency, Monetary)** metrics.  
This project extends that by incorporating **temporal behavioural patterns**, enabling more accurate and interpretable predictions.



##  Objectives
- Predict Customer Lifetime Value using Machine Learning
- Capture **behavioural consistency patterns**
- Improve interpretability using **SHAP**
- Identify:
  - High-value customers
  - At-risk customers



## Key Novelty
- Behavioural consistency–driven CLV modeling
- Feature engineering from **pure transactional data**
- Integration of **RFM + behavioural dynamics**
- Use of **Explainable AI (SHAP)** for insights
- Behaviour-based customer segmentation



##  Dataset
- **Dataset:** Online Retail Dataset
- Features include:
  - InvoiceNo
  - StockCode
  - Description
  - Quantity
  - InvoiceDate
  - UnitPrice
  - CustomerID
  - Country



## Workflow

### Data Preprocessing
- Remove missing Customer IDs
- Filter invalid transactions (Quantity > 0, UnitPrice > 0)
- Convert InvoiceDate to datetime
- Create TotalAmount = Quantity × UnitPrice



###  Feature Engineering

####  RFM Features
- **Recency** → Days since last purchase  
- **Frequency** → Number of transactions  
- **Monetary** → Total spending  

####  Behavioural Features (Core Contribution)
- **Regularity** → Std deviation of inter-purchase gaps  
- **MeanGap** → Average time between purchases  
- **SpendStd** → Spending variability  
- **FreqRate** → Purchase frequency per unit time  



### Model Building
- Train-test split (80-20)
- Models used:
  - Random Forest Regressor
  - XGBoost Regressor (primary model)



###  Model Evaluation
Metrics used:
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score
- MAPE (Mean Absolute Percentage Error)



###  Explainability (XAI)
- SHAP (SHapley Additive exPlanations)
- Feature importance interpretation
- Understanding impact of behavioural features on CLV



###  Insights & Analysis
- Relationship between consistency and CLV
- Identification of:
  - High-value customers
  - Risk customers (irregular + inactive)



## Visualizations
- Feature correlation heatmap
- CLV distribution
- Regularity vs CLV scatter plot
- Consistent vs Irregular customer comparison
- Feature importance plots
- SHAP summary plots



##  Results
- Behavioural consistency features significantly improve CLV prediction
- Consistent customers show higher lifetime value
- Irregular customers are more likely to be low-value or churn-prone
- SHAP confirms the importance of behavioural features



##  Output
- Trained CLV prediction model
- Final feature dataset
- SHAP-based feature importance
- Customer segmentation insights



##  Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib, Seaborn



##  Conclusion
This project demonstrates that **behavioural consistency** is a strong indicator of customer value.  
By combining **machine learning + explainability**, the model provides both accurate predictions and actionable business insights.



## Future Work
- Predict **future CLV instead of historical CLV**
- Incorporate marketing and interaction data
- Deploy as a real-time recommendation system
- Use deep learning models for further improvement

