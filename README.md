# telecom_churn_data
The Telecom Customer Churn dataset contains customer demographics, services, billing, and churn status. It helps analyze factors driving churn and build predictive models. Useful for EDA, feature engineering, and machine learning, it supports retention strategies and business insights in telecom analytics.

| Column Name        | Description                                                             |
| ------------------ | ----------------------------------------------------------------------- |
| `customerID`       | Unique customer identifier                                              |
| `gender`           | Gender of the customer (Male/Female)                                    |
| `SeniorCitizen`    | Indicates if the customer is a senior citizen (1 = Yes, 0 = No)         |
| `Partner`          | Whether the customer has a partner (Yes/No)                             |
| `Dependents`       | Whether the customer has dependents (Yes/No)                            |
| `tenure`           | Number of months the customer has stayed with the company               |
| `PhoneService`     | Whether the customer has phone service (Yes/No)                         |
| `MultipleLines`    | Whether the customer has multiple lines                                 |
| `InternetService`  | Type of internet service (DSL, Fiber optic, No)                         |
| `OnlineSecurity`   | Whether the customer has online security add-on                         |
| `OnlineBackup`     | Whether the customer has online backup add-on                           |
| `DeviceProtection` | Whether the customer has device protection add-on                       |
| `TechSupport`      | Whether the customer has tech support add-on                            |
| `StreamingTV`      | Whether the customer has streaming TV                                   |
| `StreamingMovies`  | Whether the customer has streaming movies                               |
| `Contract`         | Type of customer contract (Month-to-month, One year, Two year)          |
| `PaperlessBilling` | Whether billing is paperless (Yes/No)                                   |
| `PaymentMethod`    | Payment method used (Credit card, Electronic check, Mailed check, etc.) |
| `MonthlyCharges`   | Monthly billing amount                                                  |
| `TotalCharges`     | Total amount charged                                                    |
| `Churn`            | Target variable: whether the customer churned (Yes/No)                  |
#### From an analytical perspective, this dataset allows for:

* Exploratory Data Analysis (EDA): Understanding data distribution, correlations, and churn patterns.

* Preprocessing & Feature Engineering: Handling missing values, encoding categorical variables, and deriving new features such as average charges per tenure.

* Predictive Modeling: Applying algorithms like Logistic Regression, Random Forest, XGBoost, or Neural Networks to predict churn.

* Business Insights: Identifying key drivers of churn such as short tenure, high charges, or specific contract types.
