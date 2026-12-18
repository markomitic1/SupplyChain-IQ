# SupplyChain IQ

### Supply Chain Analytics & Delivery Delay Prediction

SupplyChain IQ is an academic analytics project combining
machine learning and business intelligence to analyze
supply chain performance and predict delivery delays.

Developed as a three-member team project at the Faculty
of Organizational Sciences, University of Belgrade.

## Project Overview

Delivery delays represent a significant operational challenge
in supply chain management.

This project investigates whether order-level characteristics
can be used to identify orders at increased risk of delay
and support data-driven logistics decisions.

The project combines:

- Descriptive analytics using Power BI
- Predictive analytics using Python
- Cross-platform model comparison using KNIME

## Dataset

The project uses the DataCo Smart Supply Chain dataset,
covering historical orders from January 2015 to January 2018.

| Dataset Characteristic | Value |
|---|---:|
| Original order items | 180,519 |
| Original unique orders | 65,752 |
| Orders after preprocessing | 62,897 |
| Input features | 18 |
| Training orders | 50,317 |
| Test orders | 12,580 |

The prediction task is binary classification:

- 0: No delivery delay
- 1: Delivery delay

Source: [DataCo Smart Supply Chain Dataset](https://doi.org/10.17632/8gx2fvg2k6.5)

Constante, F., Silva, F., & Pereira, A. (2019).
DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS.
Mendeley Data, Version 5.

The original dataset is not included in this repository
due to privacy considerations.

## Methodology

1. Exploratory Data Analysis
2. Data Cleaning and Leakage Prevention
3. Order-Level Aggregation
4. Feature Engineering
5. Stratified Train/Test Split
6. Feature Encoding and Scaling
7. Model Training with 5-Fold Cross-Validation
8. Hyperparameter Optimization using RandomizedSearchCV
9. Exploratory Classification Threshold Optimization
10. Held-Out Test Set Evaluation
11. Permutation Feature Importance
12. Model Serialization and Results Export

Preprocessing was integrated into scikit-learn pipelines
to prevent preprocessing-related data leakage during
cross-validation.

## Machine Learning Results

The following configurations were evaluated on a held-out
test set containing 12,580 orders.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Baseline | 57.31% | 57.31% | 100.00% | 72.87% | 50.00% |
| Logistic Regression | 70.97% | 88.08% | 57.07% | 69.26% | 74.26% |
| Decision Tree | 63.95% | 68.41% | 68.95% | 68.67% | 63.09% |
| Random Forest | 70.02% | 80.30% | 63.20% | 70.73% | 76.69% |
| XGBoost | 71.87% | 88.80% | 58.27% | 70.36% | **77.25%** |
| Optimized Random Forest | **72.05%** | **89.52%** | 58.03% | 70.41% | 76.52% |
| Optimized XGBoost | 71.92% | 88.83% | 58.34% | 70.42% | 77.04% |
| KNIME Random Forest | 70.46% | 82.78% | 61.19% | 70.37% | 76.68% |

### Key Findings

- XGBoost achieved the highest test ROC-AUC of 77.25%.
- Optimized Random Forest achieved the highest accuracy
  (72.05%) and precision (89.52%).
- Hyperparameter optimization produced marginal
  cross-validation improvements that were not consistently
  confirmed on the held-out test set.
- The baseline achieved a high F1 score by predicting every
  order as delayed, but demonstrated no discriminative ability.
- Python and KNIME models were evaluated on identical
  test orders with matching ground-truth labels.

No individual model performed best across all metrics.

## Model Interpretability

Permutation Importance was applied to the optimized XGBoost
model using ROC-AUC as the evaluation metric.

| Feature | Mean Decrease in ROC-AUC |
|---|---:|
| Shipping Mode | 0.0992 |
| Scheduled Shipping Days | 0.0500 |
| Order Hour | 0.0488 |

Logistics and temporal features demonstrated substantially
greater predictive importance than financial features
in the evaluated model.

Feature importance reflects model behavior and does not
establish causal relationships.

## Business Intelligence

The machine learning results were integrated into a
five-page interactive Power BI report.

The report combines historical business performance
with model evaluation, confusion matrices, feature
importance, and cross-platform comparisons.

### 1. Executive Overview

A consolidated overview of revenue, profit, order volume,
customer activity and delivery performance across markets.

![Executive Overview](docs/images/01-executive-overview.png)

### 2. Delivery Performance

Analysis of delivery delays, shipping modes, actual versus
scheduled shipping times, and quarterly delivery performance.

![Delivery Performance](docs/images/02-delivery-performance.png)

### 3. Market & Regional Analysis

Comparison of revenue, profitability, order volume and
delivery performance across markets, countries and regions.

![Market and Regional Analysis](docs/images/03-market-regional-analysis.png)

### 4. Product & Customer Analytics

Analysis of product profitability, department performance,
customer segments and sales distribution.

![Product and Customer Analytics](docs/images/04-product-customer-analytics.png)

### 5. Predictive Analytics

An interactive dashboard for evaluating and comparing
Python and KNIME machine learning models.

The dashboard includes:

- Model performance metrics
- Interactive model and metric selection
- Cross-platform model comparison
- Confusion matrices
- Predicted probability distributions
- Permutation Feature Importance

![Predictive Analytics](docs/images/05-predictive-analytics.png)

The Power BI dashboards are presented through screenshots.
The original PBIX file is not currently distributed publicly
due to data privacy considerations.

## Technologies

### Machine Learning and Data Analysis

- Python 3.12
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Jupyter Notebook
- Joblib

### Business Intelligence

- Power BI
- Power Query
- DAX

### Cross-Platform Analytics

- KNIME

## Repository Structure

```text
SupplyChain-IQ/
├── docs/
│   └── images/
│       ├── 01-executive-overview.png
│       ├── 02-delivery-performance.png
│       ├── 03-market-regional-analysis.png
│       ├── 04-product-customer-analytics.png
│       └── 05-predictive-analytics.png
├── python/
│   ├── delivery_prediction.ipynb
│   └── outputs/
│       ├── python_model_metrics.csv
│       ├── python_feature_importance.csv
│       └── knime_model_metrics.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/markomitic1/SupplyChain-IQ.git
cd SupplyChain-IQ
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

Download the original dataset from the provided source
and place `DataCoSupplyChainDataset.csv` in:

```text
data/raw/
```

Open `python/delivery_prediction.ipynb` in Jupyter Notebook
or Visual Studio Code using the virtual environment as
the kernel.

Run the notebook with `python/` as its working directory.

Section 9.4 requires the separately generated
`knime_predictions.csv` file in `python/outputs/`.
Skip this comparison cell if the file is unavailable.

The notebook contains saved experimental results and
visualizations, which can be reviewed without retraining
the models.

Raw data, order-level predictions, processed datasets
and serialized models are not distributed publicly.

## Limitations & Future Work

- Evaluation is based on a stratified random split.
- Temporal generalization remains unverified.
- Classification threshold optimization was exploratory
  and was not applied to the final test predictions.
- Predicted probabilities have not been calibrated.
- The models have not been deployed in a production environment.
- Differences between Python and KNIME implementations
  prevent conclusions about general platform superiority.

Potential future improvements include:

- Temporal validation
- Probability calibration
- Cost-sensitive model evaluation
- Automated prediction workflows

## Team Contributions

This project was developed collaboratively by a
three-member team.

My individual contributions included:

- Leading project coordination and task allocation
- Defining the analytical methodology
- Data preprocessing and Power BI data modeling
- DAX measures and Executive Overview dashboard
- End-to-end Python machine learning workflow
- Feature engineering and leakage prevention
- Cross-validation and hyperparameter optimization
- Classification threshold analysis
- Model evaluation and interpretability
- Model serialization and integration-ready CSV exports

Other team members contributed to Power BI report development,
predictive analytics visualization and KNIME model development.

## Academic Context

**Faculty:** Faculty of Organizational Sciences  
**University:** University of Belgrade  
**Course:** Supply Chain Analytics  
**Year:** 2026