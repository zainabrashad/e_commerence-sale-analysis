# Sales Revenue Analysis   
A complete exploratory, statistical, and machine learning–based analysis of retail sales performance using a dataset of 5,000 orders.  
This project identifies the key drivers of revenue, evaluates discount effectiveness, analyzes regional satisfaction, and builds a highly accurate revenue prediction model.



## Introduction  
The retail dataset includes product categories, customer ratings, discounts, delivery performance, regional demographics, and revenue.  
The goal is to identify patterns that explain why certain products or regions perform better and how pricing and operational strategies impact revenue.

The main goal is to identify patterns and relationships that explain why certain products or regions perform better 


A machine learning model is also developed to improve forecasting and strategic planning.



##  Research Questions  
1. Which product categories contribute the most to overall revenue?  
2. Which regions demonstrate the highest customer satisfaction?  
3. What discount range generates the highest revenue?  
4. How does delivery speed vary across regions?  
5. Which factors most strongly influence order revenue?  




##  Dataset  
- 5,000 retail orders  
- Variables: quantity, unit_price, discount, delivery_days, customer_rating, product_category, region, revenue  
- External dataset added: population, avg_income, GDP, retail_sales  




## Tools & Technologies  
- Python: Pandas, NumPy, Matplotlib, Seaborn  
- SciPy: ANOVA, T-tests  
- Scikit-learn: Linear Regression  
- SQLite: SQL queries  
- Jupyter Notebook  




##  Methodology  

### **1. Data Cleaning**
- No missing values  
- Converted dates  year, month, day  
- Removed duplicates  


### **2. External Data Merge**
Merged retail dataset with regional demographics (population, income, GDP).  


### **3. Exploratory Data Analysis**
- Boxplots for outliers  
- Histograms for distribution  
- Revenue skewness → log transformation  
- Category revenue pie chart  
- Regional satisfaction bar chart  


### **4. Statistical Testing**
- ANOVA: Category revenue differences (p = 0.42986  not significant)  
- ANOVA: Discount ranges (p < 0.001  significant)  
- T-test: 0–10% vs 30–50% discount (p < 0.001 significant)  


### **5. Machine Learning**
Linear Regression model  
- Features: quantity, unit_price, discount, delivery_days, customer_rating  
- R² = **0.8946**  
- RMSE = **0.1073**  




##  Key Findings  

###  1. Electronics & Clothing Dominate Revenue  
- Electronics: **35.8%**  
- Clothing: **30.0%**  
- Together: **65.8%** of total revenue  


### 🎯 2. Small Discounts Win — Big Discounts Lose  
- ANOVA p < 0.001  
- T-test p < 0.001  
- 0–10% discounts generate significantly higher revenue  
0-10% discounts generate significantly higher revenue than 30-50% discounts.  


###  3. Customer Satisfaction Is Uniform  
- All regions average **~3.0/5**  
- West region earns highest revenue  


###  4. Delivery Speed Is Consistent  
- Median delivery time: **6 days**  
- Reducing to **4–5 days** can improve satisfaction  


###  5. Strongest Revenue Predictors  
Correlation matrix shows:  
- **Unit Price (r = 0.68)**  
- **Quantity (r = 0.62)**  
Weak predictors:  
- Discount (r = –0.14)  
- Delivery Days (r = 0.01)  
- Customer Rating (r = 0.01)  




## Recommendations  
Ranked by statistical confidence:

###  1. Limit Discounts to 0–10%  
Statistically proven (p < 0.001).  


###  2. Prioritize Electronics & Clothing  
Strong revenue drivers (directional insight).  


###  3. Implement Loyalty Programs  
Customer satisfaction is stable across regions.  


###  4. Improve Delivery Speed  
Aim for 4–5 days.  


###  5. Integrate the ML Model  
Supports forecasting, pricing, inventory planning.  




## 📁 Project Structure  
