# 📊 Hospital Operations Analysis

An end-to-end analytics project on a **synthetic** hospital dataset: data preparation, exploratory analysis, scikit-learn models for readmission, cost and satisfaction, and a 5-page Power BI report.

---
## ⚠️ Read this first: synthetic data

The data is a synthetic Kaggle dataset with no real patients. Its patterns are close to deterministic: cost, for example, is fixed for each condition and procedure. That is why several models score 1.0. **These scores say nothing about accuracy on real hospital data**, where readmission models commonly land around 0.70-0.85 AUC.

The project demonstrates the workflow: preparing data, building baselines, comparing models, interpreting them and reporting the results.

---

## 🎯 At a glance

| Area | What was done |
|------|---------------|
| **Data** | 984 encounters, 10 original columns |
| **Feature engineering** | Age groups, cost buckets, length-of-stay categories (for analysis); one-hot encoding and scaling (for modeling) |
| **Models** | 9 scikit-learn models: 3 algorithms for each of 3 targets |
| **Interpretation** | Random forest feature importance and logistic regression coefficients |
| **Reporting** | 5-page Power BI report |

## 🎯 Business questions

- Which conditions and procedures have the highest cost?
- Which patients are most likely to be readmitted?
- How do age, condition and procedure relate to patient satisfaction?

## 📊 Data

- **Source:** synthetic hospital dataset downloaded from Kaggle. The CSV is not committed to this repo.
- **Grain:** one record per hospital encounter
- **Columns:** patient ID, age, gender, condition, procedure, cost, length of stay, readmission, outcome, satisfaction
- **Ranges:** age 25-78 (mean 54), cost $100-$25,000 (mean $8,367), length of stay 1-76 days (mean 38), satisfaction 2-5 (mean 3.6)
- **Quality:** no missing values in the original columns

## 🔍 Approach

### 1. Data preparation ([notebook](notebooks/hospital_operations_optimization.ipynb))
- Inspected structure, types and missing values
- Standardized column names to lowercase
- Created age groups (10-year bands, 20-29 to 70-79) and cost buckets (Low under $2,000, Medium $2,000-$9,999, High $10,000 and up)
- Known gap: the High bucket's upper edge excludes $25,000, so those records have no cost bucket. The models don't use this column.

### 2. Exploratory analysis ([notebook](notebooks/eda.ipynb))
- Created length-of-stay categories (Short under 10 days, Standard 10-39, Extended 40+)
- Compared cost, length of stay, readmission, outcome and satisfaction by condition, and cost and length of stay by procedure
- Reviewed correlations between age, cost, length of stay and satisfaction

### 3. Modeling ([notebook](notebooks/modeling.ipynb))
- **Inputs:** age, gender, condition, procedure and length of stay, plus cost for the readmission model only. Cost is left out of the cost model to avoid leakage.
- **Encoding:** one-hot encoding with `drop_first=True`, giving 32 columns for readmission and 31 for cost and satisfaction
- **Scaling:** `StandardScaler` on age and length of stay for the cost and satisfaction models, fitted on training data only
- **Split:** 80/20 with a fixed random state (197 test patients)
- **Settings:** the random forest and gradient boosting models use scikit-learn defaults. Logistic regression uses balanced class weights. No tuning or cross-validation was done.

## 🤖 Model results (test set)

### Readmission (classification)

| Model | AUC | Precision | Recall | F1 | Accuracy |
|-------|-----|-----------|--------|----|----------|
| Logistic Regression (baseline) | 0.959 | 0.720 | 1.0 | 0.837 | 0.883 |
| Random Forest | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| Gradient Boosting | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

The logistic regression baseline found every readmitted patient, but about 28% of the patients it flagged were not readmitted.

**Top features (random forest):** age (0.361), cost (0.147), heart disease (0.100), heart attack (0.063), gender: male (0.058)

### Cost (regression)

| Model | RMSE | MAE | R² |
|-------|------|-----|----|
| Linear Regression | ~$0 | ~$0 | 1.0 |
| Random Forest | $0 | $0 | 1.0 |
| Gradient Boosting | $302 | $261 | 0.999 |

Cost is fixed for each condition and procedure in this data, so the models simply recover those values.

### Satisfaction (regression)

| Model | RMSE | MAE | R² |
|-------|------|-----|----|
| Linear Regression | 0.165 | 0.093 | 0.966 |
| Random Forest | 0 | 0 | 1.0 |
| Gradient Boosting | 0.046 | 0.036 | 0.997 |

**Top features (random forest):** age (0.680), stroke (0.037), CT scan and medication (0.030)

> RMSE here is the square root of the value in the notebook, which prints mean squared error under the label "RMSE". The Power BI report shows the notebook's value.

The predictions exported to Power BI come from the baseline models (logistic and linear regression) and cover the 197 test patients.

## 📈 Key insights from the synthetic data

- **Cost:** cancer ($25,000), prostate cancer ($20,000), heart attack ($18,000) and heart disease ($15,000) have the highest average cost.
- **Readmission:** heart attack and heart disease patients are readmitted almost every time. Appendicitis, cancer, fractured arm and stroke are at about 50%, and most other conditions are at or near zero.
- **Risk segment:** 73 of the 197 test patients (37%) have a predicted readmission probability of 70% or more.
- **Satisfaction:** scores fall as age rises, and age is by far the strongest predictor.
- **Length of stay:** averages are similar across conditions (about 34-43 days) and only weakly related to cost.

## 📊 Power BI Dashboard Overview

The interactive Power BI dashboard is designed for hospital leadership, operations teams, and analysts.  
It supports both high-level monitoring and detailed patient-level exploration.

### Executive Summary Page

- High-risk readmission percentage
- Average predicted cost
- Average predicted satisfaction
- Key insight highlights for leadership review
  
<img width="1331" height="768" alt="Executive_Page_Dashboard" src="https://github.com/user-attachments/assets/18e2f83a-115b-4b56-9aed-f9d88259dab5" />  

  
Power BI dashboard providing an executive-level view of cost trends, length of stay, and readmission risk,  
and patient satisfaction to support operational decision-making.

### Readmission Analysis
- Readmission probability by condition and procedure
- Feature importance for readmission prediction
- Distribution of patient risk profiles

<img width="1326" height="767" alt="Readmissions_Page_Dashboard" src="https://github.com/user-attachments/assets/4142211c-f764-4ea2-8f02-315b0d4577f7" />  


**Readmission Risk Segmentation**
  
Patient segmentation by readmission risk category, showing a high concentration of risk among  
cardiac-related cases and supporting targeted intervention strategies.

---

### Cost Drivers Analysis

- Predicted cost by condition and procedure
- Cost by length of stay
- Identification of the highest-cost condition and procedure combinations

<img width="1329" height="765" alt="Cost_Drivers_Page_Dashboard" src="https://github.com/user-attachments/assets/8e3d47fb-894a-487a-980c-9d1398639882" />  

**Cost Drivers by Condition**  

Total hospital cost by condition. Cancer, prostate cancer, heart attack and heart disease have the highest average cost.

---

### Patient Satisfaction Insights

- Predicted satisfaction by age group
- Satisfaction trends by condition and procedure
- Feature importance explaining satisfaction drivers
  
<img width="1323" height="762" alt="Satisfaction_Page_Dashboard" src="https://github.com/user-attachments/assets/f9535929-868d-4fa6-ab81-17c13fa03770" />  

**Patient Satisfaction by Demographics**  

Comparison of patient satisfaction scores by age group and condition, showing lower scores for older patients.


---

### Patient Drill-Down

- Patient-level table showing:
   - Patient-level view including age, condition, procedure, LOS
   - Predicted readmission risk, cost, and satisfaction
   - Interactive filters for targeted exploration
   

<img width="1325" height="760" alt="Patient_Drill_Down_Page_Dashboard" src="https://github.com/user-attachments/assets/51a136c3-4dd6-40a4-a348-08ecfdeb5980" />


---

## 🧰 Tech Stack
|Component|Tool|
|---------|---------|
|Data processing| Python (Pandas, NumPy)|
|Modeling| Scikit-learn|
|Visualizations| Matplotlib, Seaborn|
|BI tool| Power BI|
|Notebook| Jupyter Notebook|
|Version control| Git & GitHub|

## ⚙️ Running the notebooks

The notebooks include their saved outputs, so you can read the results without running anything.

To re-run them, download the source CSV, save it as `data/raw/hospital data analysis.csv`, create a `data/processed` folder, and install the packages:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl jupyter
```

Run them in order: `hospital_operations_optimization.ipynb`, `eda.ipynb`, `modeling.ipynb`. The later notebooks read `data/processed/hospital_cleaned.csv`; the first notebook saves its output as `phase1_cleaned.csv`, so rename or copy it before continuing.

To view the report, open `reports/Phase4-Clinical Outcomes & Cost Prediction Dashboard.pbix` in Power BI Desktop, or see the [PDF version](visuals/).

**Need help?** Open an issue on GitHub or contact me at [gpalo23@icloud.com]

## 📁 Repository Structure
```
hospital_operations_analysis/
│
├── data/
│   └── outputs/
│       └── model_outputs.xlsx          # Model predictions exported for Power BI
│
├── notebooks/
│   ├── hospital_operations_optimization.ipynb  # Phase 1: Data cleaning & optimization
│   ├── eda.ipynb                               # Phase 2: Exploratory data analysis
│   └── modeling.ipynb                          # Phase 3: ML model development
│
├── reports/
│   └── Phase4-Clinical Outcomes & Cost Prediction Dashboard.pbix  # Power BI file
│
├── results/
│   ├── calculated_kpis.md              # Verified KPI reference
│   └── model_performance.json          # Model metrics
│
├── visuals/
│   ├── Executive_Page_Dashboard.PNG
│   ├── Readmissions_Page_Dashboard.PNG
│   ├── Cost_Drivers_Page_Dashboard.PNG
│   ├── Satisfaction_Page_Dashboard.PNG
│   ├── Patient_Drill_Down_Page_Dashboard.PNG
│   └── Phase4-Clinical Outcomes & Cost Prediction Dashboard.pdf
│
└── README.md
```

### Quick Links to Key Files
- [📊 Power BI Dashboard](reports/) - Download and open in Power BI Desktop
- [📓 Phase 1 Notebook - Data Cleaning](notebooks/hospital_operations_optimization.ipynb)
- [📓 Phase 2 Notebook - EDA](notebooks/eda.ipynb)
- [📓 Phase 3 Notebook - Modeling](notebooks/modeling.ipynb)


## 🔭 Next steps (not done yet)

- Add realistic variation to the cost values
- Tune the models and add cross-validation
- Add patient-level explanations such as SHAP
- Compare against XGBoost or LightGBM

## 💼 Business Impact (Scenario Model)

> **Read this first:** this project uses a **synthetic dataset**. Nothing below was realized at a hospital, and the inputs below are illustrative assumptions, **not figures from the dataset**. For example, the scenario uses a 4.2-day average stay, while the synthetic data averages about 38 days. The section only shows how an analysis like this could be turned into dollars.

### Headline scenario: ~$1.2M projected annual value
| Initiative | Assumptions | Projected value |
|---|---|---|
| Readmission reduction | Care coordination for the 250 highest-risk patients prevents ~75 readmissions (a 30% reduction within that cohort) × $7,500 per readmission = $562,500, plus $125,000 assumed CMS penalty avoidance | $687,500 |
| Length-of-stay optimization | Average LOS 4.2 → 3.8 days; assumes ~130 bed-days made available per year × $4,000 revenue per bed-day | $520,000 |
| **Headline total** | | **~$1.2M** ($1,207,500) |

### Additional scenarios (not in the headline)
| Initiative | Assumptions | Projected value |
|---|---|---|
| Targeted cost management | 8-12% cost reduction on an assumed $4.2M of spending via care pathways and bundled payments | $336,000-$504,000 ($400,000 conservative) |
| Resource and staffing optimization | Illustrative labor-cost assumption | $150,000 |

Including these two brings the four-initiative total to ~$1.76M. They are excluded from the headline because they depend on the least-verifiable inputs.

[Home](https://github.com/gpalomar12/Data-Projects-Portfolio/blob/main/README.md)
