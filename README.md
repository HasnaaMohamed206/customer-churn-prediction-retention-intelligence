# Customer Churn Prediction & Retention Intelligence Platform

An end-to-end machine learning project that predicts which subscription customers are likely to leave, and explores why.
Developed as part of the **Digital Egypt Pioneers Initiative (DEPI)**, AI & Data Science track.

[Documentation](docs/Churn_Project_Document.pdf) · [Presentation](docs/Customer_Churn_DEPI_Presentation_Updated.pptx) · [Roadmap](docs/Customer_Churn_DEPI_Roadmap_Slide.pdf)

---

## The Problem

A subscription-based company wants to identify customers at high risk of leaving, so its retention team can act early. This is hard to do manually:

- Churning customers are difficult to spot in a large customer base.
- Retention teams have limited capacity and must focus on the highest risk.
- Churn data is often imbalanced.
- Knowing *who* will leave is not enough; the company also needs to know *why*.

## The Solution

A classification pipeline that covers data cleaning, feature engineering, model comparison and experiment tracking, with a web dashboard planned to present results and predictions.

```mermaid
flowchart LR
    A[EDA & Cleaning] --> B[Feature Engineering] --> C[Model Training] --> D[Evaluation] --> E[MLflow Tracking] --> F[Web Dashboard]
```

## What We Did

### 1. EDA & Data Cleaning
- Data: 440,832 training records and 64,374 test records.
- Removed one empty row; found no duplicates and no IQR outliers.
- Training churn rate is 56.71%, test churn rate is 47.37%.

| Finding (training data) | Evidence |
|---|---|
| Monthly contracts are the highest risk | 100% churn, vs. about 46% for annual and quarterly |
| Support calls matter | Correlation +0.57; 100% churn above 5 calls |
| Late payment matters | 100% churn above 20 days of delay |
| Higher spend goes with lower churn | Correlation −0.43 |

> These are associations, not causes. Groups with 100% churn are unusual and may reflect how the dataset was generated.

### 2. Preprocessing & Feature Engineering
- Built one reusable, leak-free scikit-learn pipeline ([`preprocessing.py`](notebooks/preprocessing.py)).
- Added 8 behavioral features, such as spend per month, support calls per month and a monthly-contract flag.
- Handled imputation, scaling and encoding per model type, with optional feature selection and PCA.

### 3. Modeling
Trained and tuned Logistic Regression, Decision Tree, Gradient Boosting, KNN and SVM.

### 4. Experiment Tracking
Logged the five models with MLflow.

![MLflow screenshot 1](mlflow/1.PNG)
![MLflow screenshot 2](mlflow/2.PNG)

## Results (provided test set)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **KNN** | **0.575** | **0.527** | 0.989 | **0.688** | **0.715** |
| Logistic Regression | 0.569 | 0.524 | 0.993 | 0.686 | 0.678 |
| SVM | 0.518 | 0.495 | 0.996 | 0.662 | 0.607 |
| Decision Tree | 0.504 | 0.489 | 0.998 | 0.656 | 0.529 |
| Gradient Boosting | 0.503 | 0.488 | **0.999** | 0.656 | 0.670 |

KNN scored highest on accuracy, F1 and ROC-AUC among the five models.

### Limitations
- Performance on the training data is far higher (accuracy 0.90–0.999) than on the test set, so the models do not generalize well yet.
- High recall with precision near 0.5 means most customers are flagged as churners.
- The train and test sets differ in distribution.
- Without the behavioral features, Logistic Regression reached a higher test ROC-AUC (0.767 vs. 0.678).

## Team

| Member | Contribution |
|---|---|
| **Mariam Farahat** | EDA & data cleaning |
| **Ahmed Gamal** | Preprocessing & feature engineering |
| **Abd El Rahman Karkar** | Logistic Regression, Decision Tree, Gradient Boosting, MLflow |
| **Hasnaa Mohamed** | KNN, SVM, model evaluation & comparison |
| **Mohamed Othman** | Web dashboard |

## Repository Structure

```text
├── docs/         # Documentation, presentation, roadmap
├── mlflow/       # MLflow database and screenshots
├── models/       # Saved models
├── notebooks/    # EDA, feature engineering, modeling, tracking
└── README.md
```

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn==1.6.1 joblib mlflow jupyter
```

1. Place the data files in `notebooks/data/`:
   - `customer_churn_dataset-training-master.csv` and `customer_churn_dataset-testing-master.csv`
   - `train_cleaned.csv` and `test_cleaned.csv` (cleaned versions)
2. Run the notebooks in this order: `preprocessing` → `Feature_engineering` → `Modeling` → `Modeling2` → `mlflow`.
3. To browse the experiments: `mlflow ui --backend-store-uri sqlite:///mlflow/mlflow.db`

## Next Steps
- Improve generalization and choose the final model.
- Add the web dashboard to the repository.
- Optional: deploy the model as an Azure Machine Learning endpoint.
