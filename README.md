# Telecom Churn: Data Cleansing & Feature Engineering Pipeline

This repository contains the complete **Extraction, Transformation, and Loading (ETL)** pipeline applied to customer churn data from a telecommunications company. 

The primary objective of this project was to transform a raw, nested JSON dataset (`dataset-telecon.json`) into a structured, clean, and numerically encoded dataset (`dados_churn_limpos.csv`), completely optimized for training predictive Machine Learning models.

---

## Pipeline Architecture (ETL)

The development process was divided into 4 consecutive phases inside the Jupyter Notebook:

### 1. Data Ingestion and Normalization (`DATA IMPORTATION`)
* **Structured Reading:** Importing the original source file in JSON format.
* **Data Flattening:** Utilizing Pandas' `pd.json_normalize()` method to unpack the nested dictionary structures (`cliente`, `telefone`, `internet`, `conta`) into individual columns within a traditional tabular format.

### 2. Anomaly Handling and Missing Values (`INITIAL DATA TRANSFORMATION`)
* **Invalid Records Removal:** Identifying and dropping rows missing the target label (empty strings `""` in the Churn variable).
* **Data Type Conversion:** Correcting the `conta.cobranca.Total` column, which contained numeric values stored as strings, and converting them to a proper numerical format (`float64`).
* **Intelligent Imputation of Null Values (`NaN`):**
  * For the `cliente.tempo_servico` column, instead of simply dropping data or filling it with a generic mean, missing values were **mathematically reconstructed**. This was achieved by dividing the total amount charged (`conta.cobranca.Total`) by the monthly charges (`conta.cobranca.mensal`) and rounding up using `np.ceil()`.
  * Rows containing residual missing data in critical billing columns were filtered out to preserve statistical integrity.

### 3. Feature Engineering and Categorical Encoding (`OUTLIERS AND CATEGORICAL VARIABLES`)
* **Outlier Filtering:** Identifying and managing statistical anomalies within financial metrics.
* **Binary Mapping:** Mapping binary categorical columns (`Yes`/`No`, `Male`/`Female`) directly into pure numerical `1` and `0` values.
* **Automated One-Hot Encoding:** Applying `pd.get_dummies()` to convert multi-option categorical variables (such as contract type or payment method) into independent binary dummy columns.
* **Dummy Variable Trap Prevention:** Strategically incorporating the `drop_first=True` parameter to drop the first column of each transformed category. This eliminated **multicollinearity** (perfect linear mathematical redundancy), shielding future linear models (like Logistic Regression) from calculation instabilities.

### 4. Optimized Export
* Generating the final `dados_churn_limpos.csv` file without Pandas' numeric row indices (`index=False`), ensuring a clean, lightweight table ready for modeling or direct connection to Business Intelligence tools (Power BI / Tableau).

---

## Technologies and Libraries Used

* **Python 3**
* **Pandas:** DataFrame manipulation, JSON normalization, and data engineering.
* **NumPy:** Mathematical computing and formula-based logic imputation.
* **JSON:** Parsing and structured reading of native configuration data.

---

## Final Dataset Variables Structure

The processed CSV file features standardized columns divided into four main domains:
1. **Customer Demographics:** Gender, senior citizen indicator (`cliente.idoso`), partners, and dependents.
2. **Contracted Services (Phone and Internet):** Multiple lines, internet connection type (DSL, Fiber optic, or No internet), online security services, backup, tech support, and streaming TV/movies.
3. **Contractual and Financial Metrics:** Tenure (months of service), current monthly charges, and accumulated total charges.
4. **Target Variable:** `Churn` (where `1` indicates the customer canceled the service and `0` indicates they remained with the company).

---

## Recommended Next Steps

With the dataset processed by this pipeline, the project is fully validated to move forward into the next phases of the data science lifecycle:
1. **Classification Model Training:** Implementing algorithms such as `LogisticRegression`, `DecisionTreeClassifier`, or `RandomForestClassifier` to predict the risk of cancellation for new customers.
2. **Sensitivity Analysis (Recall):** Evaluating the algorithm's ability to capture unsatisfied customers *before* they actually abandon the operator (minimizing false negatives).
3. **Correlation Analysis:** Evaluating Pearson's correlation matrices to understand which service attributes have the strongest mathematical relationships with customer churn.