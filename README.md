# Customer Churn Prediction & Retention Intelligence Platform

An end-to-end machine learning solution that identifies customers at risk of leaving and helps explain the factors behind churn.
Developed as part of the **Digital Egypt Pioneers Initiative (DEPI)**, AI & Data Science track.

[Project Documentation](docs/Churn_Project_Document.pdf) · [Presentation](docs/Customer_Churn_DEPI_Presentation_Updated.pptx) · [Roadmap](docs/Customer%20Churn%20Roadmap.jpg)

![Project Roadmap](docs/Customer%20Churn%20Roadmap.jpg)

---

## The Problem

A subscription-based company wants to identify customers at high risk of leaving, so its retention team can prioritize proactive interventions. Doing this manually is hard:

- Churning customers are difficult to spot in a large customer base.
- Retention teams have limited capacity and must focus on the customers at highest risk.
- Churn data is often imbalanced, since customers who leave are usually fewer than those who stay.
- Knowing *who* will leave is not enough; the company also needs to understand *why*.

## Objective

Build an end-to-end classification solution that predicts customer churn and provides interpretable insights into the factors associated with it, with documented experiments and a final model presented through a web dashboard.

## The Solution

```mermaid
flowchart LR
    A[Problem Definition] --> B[EDA & Cleaning] --> C[Preprocessing & Feature Engineering] --> D[Model Training] --> E[Evaluation] --> F[Experiment Tracking] --> G[Dashboard & Delivery]
```

| # | Stage | What happens |
|---|---|---|
| 1 | Problem definition | Predict churn risk, explain the factors, deliver a usable solution |
| 2 | EDA & cleaning | Dataset review, missing values and duplicates, EDA report |
| 3 | Preprocessing | Categorical encoding, scaling, customer-behavior features, class imbalance analysis, feature selection and PCA where appropriate |
| 4 | Model training | Logistic Regression, Naive Bayes, KNN, Decision Tree, Random Forest |
| 5 | Evaluation | Precision, Recall, F1-score and Accuracy, plus overfitting and underfitting checks |
| 6 | Experiment tracking | Log every run in MLflow, compare runs, preserve the final model |
| 7 | Dashboard & delivery | Web dashboard with churn-risk predictions, documentation and README |

**Tech stack:** Pandas, Matplotlib, Seaborn, scikit-learn, MLflow.

## Model Results

Five candidate models were trained and compared on the same data:

| Model | Accuracy | Precision | Recall | F1-score | Rank |
|---|---|---|---|---|---|
| **Random Forest** ⭐ Best | **0.94** | 0.90 | **1.00** | **0.95** | **#1** |
| KNN | 0.89 | 0.90 | 0.90 | 0.90 | #2 |
| Naive Bayes | 0.87 | 0.90 | 0.85 | 0.88 | #3 |
| Decision Tree | 0.87 | 0.90 | 0.86 | 0.88 | #3 |
| Logistic Regression | 0.83 | 0.87 | 0.81 | 0.84 | #5 |

**Key takeaways**

- **Random Forest** is the best model on every metric: Accuracy 0.94, F1 0.95, Recall 1.00.
- **KNN** is the runner-up with Accuracy 0.89 and F1 0.90.
- **Logistic Regression** has the lowest scores: Accuracy 0.83, F1 0.84.

## Experiment Tracking with MLflow

Every model, and its tuned version, was logged as a run in the `Customer-Churn-Prediction` experiment, so results can be compared side by side. The final Random Forest pipeline is registered as `CustomerChurnModel`.

**All logged runs**

![MLflow runs](mlflow/models.PNG)

**Registered final model**

![MLflow best model](mlflow/best%20model.PNG)

To browse the experiments locally:

```bash
mlflow ui
```

## Team

Work is divided by specialty, so each member owns a clear part of the pipeline. Data flows from cleaning, to preprocessing and feature engineering, to model training and evaluation, and finally to the dashboard.

| Member | Responsibility |
|---|---|
| **Mariam Farahat** | EDA & Data Cleaning |
| **Ahmed Gamal** | Preprocessing & Feature Engineering |
| **Abd El Rahman Karkar** | Logistic Regression, Decision Tree & Gradient Boosting, MLflow |
| **Hasnaa Mohamed** | KNN, SVM, Random Forest, Model Evaluation & Comparison |
| **Mohamed Othman** | Web Dashboard |

Shared by the whole team: problem definition, project integration, documentation and final delivery.

## Documentation

| File | Description |
|---|---|
| [`Churn_Project_Document.pdf`](docs/Churn_Project_Document.pdf) | Full project documentation: problem statement, objective, workflow, team roles and deliverables |
| [`Customer_Churn_DEPI_Presentation_Updated.pptx`](docs/Customer_Churn_DEPI_Presentation_Updated.pptx) | Project presentation, step by step |
| [`Customer Churn Roadmap.jpg`](docs/Customer%20Churn%20Roadmap.jpg) | One-page roadmap with workflow, model results and outcomes |

## Repository Structure

```text
├── customer-churn-prediction-94-random-forest.ipynb   # Main notebook
├── docs/      # Documentation, presentation, roadmap
├── mlflow/    # MLflow screenshots
├── models/    # Saved trained models and tuned parameters
└── README.md
```

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib mlflow jupyter
jupyter notebook customer-churn-prediction-94-random-forest.ipynb
```

## Project Outcomes

Cleaned dataset · EDA report · Preprocessing workflow · Trained models · Comparison report · Visualizations · MLflow history · Web dashboard · README

## Optional Extension

Deploy the final model as a prediction endpoint through Azure Machine Learning.
